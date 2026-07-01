# Agent Team: Reference Meccanica

Dettagli piu profondi dietro il playbook operativo in `SKILL.md`. Carica questo file solo quando ti serve il setup dei display mode, gli hook, il layout di storage, il comportamento delle subagent definition, i permessi o la lista completa delle limitazioni. Documentato su Claude Code v2.1.178 e successivi; gli agent team sono sperimentali e il comportamento cambia tra le versioni.

## Indice
1. Architettura e storage
2. Display mode
3. Contesto e comunicazione
4. Subagent definition come ruoli teammate
5. Permessi
6. Hook (quality gate)
7. Consumo di token
8. Limitazioni

## 1. Architettura e storage

Un team ha quattro componenti:

| Componente | Ruolo |
| :--------- | :---- |
| Team lead | La sessione principale che fa spawn dei teammate e coordina il lavoro |
| Teammate | Istanze separate di Claude Code, ciascuna sui task assegnati |
| Task list | Lista condivisa di work item che i teammate prendono e completano |
| Mailbox | Sistema di messaggistica per la comunicazione tra agenti |

Un team si forma quando viene fatto spawn del primo teammate; la sessione principale e il lead. Puoi richiedere i teammate, oppure Claude li propone e tu confermi. Claude non fa mai spawn di teammate senza approvazione.

Team e task sono salvati localmente sotto un nome derivato dalla sessione: `session-` seguito dai primi otto caratteri dell'ID di sessione.

- **Config del team**: `~/.claude/teams/{team-name}/config.json`
- **Task list**: `~/.claude/tasks/{team-name}/`

Entrambe sono generate automaticamente all'avvio della sessione e aggiornate man mano che i teammate entrano, vanno idle o escono. La **directory di config del team viene rimossa alla fine della sessione**. La **directory della task list persiste** localmente (mai caricata online), quindi le sessioni ripristinate mantengono i loro task; la retention segue lo stesso setting `cleanupPeriodDays` usato per i transcript delle sessioni.

NON editare o pre-scrivere a mano la config del team: contiene stato runtime (ID di sessione, ID dei pane tmux) e le tue modifiche vengono sovrascritte al prossimo aggiornamento di stato. La config contiene un array `members` (nome, ID agente, agent type) che i teammate possono leggere per scoprirsi tra loro. Non esiste una config di team a livello di progetto; un file come `.claude/teams/teams.json` viene trattato come file ordinario, non come configurazione.

Le dipendenze tra task si risolvono automaticamente: completare un task sblocca tutto cio che ne dipendeva.

## 2. Display mode

Due modalita controllano come appaiono i teammate:

- **in-process** (default): tutti i teammate girano nel terminale principale. Selezionali con le frecce su/giu nel pannello agenti, Invio per visualizzarli e messaggiarli, `x` per fermare quello selezionato, Ctrl+T per la task list. Funziona in qualsiasi terminale, senza setup.
- **split panes**: ogni teammate ha il proprio pane; clicca dentro un pane per interagire. Richiede tmux o iTerm2.

Imposta la modalita in `~/.claude/settings.json`:

```json
{
  "teammateMode": "auto"
}
```

Oppure per sessione:

```bash
claude --teammate-mode auto
```

Valori di modalita:
- `"in-process"` (default da v2.1.179).
- `"auto"`: split panes se sei gia dentro una sessione tmux, o se il terminale e iTerm2 con la CLI `it2` installata; altrimenti ripiega su in-process.
- `"tmux"`: modalita split-pane, con auto-rilevamento tmux vs iTerm2 dal terminale.
- `"iterm2"` (v2.1.186+): split panes nativi iTerm2 in modo esplicito; richiede la CLI `it2`.

Setup split panes:
- **tmux**: installalo dal package manager di sistema. `tmux -CC` in iTerm2 e il punto di ingresso suggerito. `tmux` funziona meglio su macOS.
- **iTerm2**: installa la CLI `it2` (https://github.com/mkusaka/it2), poi abilita **iTerm2 -> Settings -> General -> Magic -> Enable Python API**.

Le split panes NON sono supportate nel terminale integrato di VS Code, in Windows Terminal o in Ghostty. Li usa in-process.

Nota (v2.1.181+): la riga di un teammate idle si nasconde dopo 30 secondi e ricompare al suo turno successivo. Il teammate resta in esecuzione e indirizzabile mentre e nascosto; messaggialo per nome per far ricomparire la riga.

## 3. Contesto e comunicazione

Ogni teammate ha la propria context window. Allo spawn carica lo stesso contesto di progetto di una sessione normale (CLAUDE.md, server MCP, skill) piu lo spawn prompt. NON eredita la cronologia della conversazione del lead, quindi metti tutto cio che e specifico del task nello spawn prompt.

Come si muovono le informazioni:
- **Consegna automatica dei messaggi**: i messaggi arrivano ai destinatari senza che il lead faccia polling.
- **Notifiche di idle**: un teammate che finisce e si ferma notifica automaticamente il lead.
- **Task list condivisa**: tutti gli agenti vedono lo stato dei task e prendono il lavoro disponibile.
- **Messaggistica diretta**: messaggia un teammate per nome; per raggiungere tutti, invia un messaggio per ogni destinatario.

Il lead da un nome a ogni teammate allo spawn. Per avere nomi prevedibili nei prompt successivi, di' al lead come chiamare ciascuno.

CLAUDE.md funziona normalmente: i teammate leggono il CLAUDE.md dalla loro working directory, quindi usalo per linee guida di progetto valide per tutti i teammate.

## 4. Subagent definition come ruoli teammate

Durante lo spawn, referenzia un subagent type da qualsiasi scope (progetto, utente, plugin, definito da CLI) per riusare un ruolo come `security-reviewer` o `test-runner` sia come subagent sia come teammate:

```text
Fai spawn di un teammate usando l'agent type security-reviewer per auditare il modulo di auth.
```

Il teammate rispetta la allowlist `tools` e il `model` della definizione, e il corpo della definizione viene **appeso** al system prompt del teammate (non lo sostituisce). Gli strumenti di coordinamento del team (`SendMessage`, tool di gestione task) sono sempre disponibili anche quando `tools` limita gli altri tool.

Importante: i campi frontmatter `skills` e `mcpServers` di una subagent definition NON vengono applicati a un teammate. I teammate caricano skill e server MCP dalle impostazioni di progetto e utente, come una sessione normale.

## 5. Permessi

I teammate partono con le permission settings del lead. Se il lead gira con `--dangerously-skip-permissions`, lo fanno anche tutti i teammate. Puoi cambiare la modalita di un singolo teammate dopo lo spawn, ma non puoi impostare modalita per-teammate al momento dello spawn.

Le richieste di permesso dei teammate risalgono al lead, il che crea frizione. Pre-approva le operazioni comuni nelle permission settings prima dello spawn per ridurre le interruzioni.

## 6. Hook (quality gate)

Imponi regole quando i teammate finiscono il lavoro o quando i task vengono creati o completati. Il codice di uscita 2 segnala rifiuto piu feedback.

- `TeammateIdle`: scatta quando un teammate sta per andare idle. Exit 2 per inviare feedback e tenerlo al lavoro.
- `TaskCreated`: scatta quando un task sta per essere creato. Exit 2 per bloccare la creazione e inviare feedback.
- `TaskCompleted`: scatta quando un task sta per essere marcato completo. Exit 2 per bloccare il completamento e inviare feedback.

Il campo deprecato `team_name` nei payload degli hook `TaskCreated`, `TaskCompleted` e `TeammateIdle` ora contiene il nome derivato dalla sessione.

## 7. Consumo di token

Gli agent team usano molti piu token di una sessione singola. Ogni teammate ha la propria context window, e il consumo cresce col numero di teammate attivi. Ne vale la pena per ricerca, review e sviluppo di nuove feature; e uno spreco per task di routine, dove una sessione singola e piu efficiente in termini di costo.

## 8. Limitazioni (sperimentale)

- **Niente ripristino della sessione con teammate in-process**: `/resume` e `/rewind` non ripristinano i teammate in-process. Dopo il resume, il lead potrebbe provare a messaggiare teammate che non esistono piu; digli di farne spawn di nuovi.
- **Lo stato dei task puo essere in ritardo**: a volte i teammate non marcano i task come completi, bloccando i dipendenti. Verifica e aggiorna lo stato manualmente o sollecita il teammate.
- **Lo spegnimento puo essere lento**: un teammate finisce la richiesta o la tool call in corso prima di spegnersi.
- **Un solo team per sessione**: esattamente un team, con scope sulla sessione. Nessun team nominato aggiuntivo, nessuna condivisione di un team tra sessioni.
- **Niente team annidati**: i teammate non possono fare spawn di propri teammate. Solo il lead gestisce il team.
- **Il lead e fisso**: la sessione principale e il lead per tutta la sua durata. Non puoi promuovere un teammate ne trasferire la leadership.
- **Permessi impostati allo spawn**: tutti i teammate partono con la permission mode del lead; le modalita per-teammate possono cambiare solo dopo lo spawn.
- **Le split panes richiedono tmux o iTerm2**: non supportate nel terminale integrato di VS Code, in Windows Terminal e in Ghostty.

### Sessioni tmux orfane
Se una sessione tmux persiste dopo l'uscita di Claude Code, ripuliscila:

```bash
tmux ls
tmux kill-session -t <session-name>
```

## Note sulle versioni

Da v2.1.178, fare spawn di un teammate non richiede piu uno step di setup e il cleanup e automatico all'uscita dalla sessione. I vecchi tool `TeamCreate` e `TeamDelete` non esistono piu. L'input `team_name` sul tool Agent e accettato ma ignorato.
