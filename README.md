# agent-teams

Skill operativa per **Claude Code** che spiega come creare e orchestrare gli **agent team** in modo ottimale: quando usarli, come dimensionarli, come scrivere spawn prompt efficaci e come evitare i tranelli piu comuni.

Un agent team fa collaborare piu istanze di Claude Code: una fa da **team lead** (coordina e sintetizza), le altre sono **teammate** con context window indipendenti che prendono i task da una lista condivisa e si messaggiano tra loro. A differenza dei subagent, i teammate comunicano direttamente e si auto-coordinano.

## A cosa serve

La skill dà a Claude Code quattro cose che il modello base tende a sbagliare o ignorare:

- **Gate decisionale**: quando usare un team e, soprattutto, quando NON usarlo (task sequenziali, edit sullo stesso file, lavoro banale).
- **Gotcha dello spawn prompt**: i teammate non ereditano la cronologia del lead, quindi ogni contesto va messo nel prompt.
- **Euristiche di sizing**: 3-5 teammate, 5-6 task ciascuno.
- **Correzioni comportamentali**: non fare il lavoro al posto dei teammate, non cantare vittoria prima che i task siano davvero completi.

## Requisiti

Gli agent team sono **sperimentali e disabilitati di default**. Servono:

- Claude Code **v2.1.178** o successivo.
- La variabile `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`, in ambiente o in `settings.json`:

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

## Installazione

**Opzione A, pacchetto (piu rapida)**
Scarica `agent-teams.skill` e installalo dal tuo client Claude (pulsante Save skill), oppure scompattalo nella cartella delle skill.

**Opzione B, manuale**
Copia la cartella nella directory skill del tuo progetto o profilo, mantenendo la struttura:

```
agent-teams/
├── SKILL.md
└── references/
    └── mechanics.md
```

## Struttura del repo

| File | Contenuto |
| :--- | :-------- |
| `SKILL.md` | Playbook operativo in 6 step (gate, prerequisiti, design, spawn, coordinamento, shutdown) |
| `references/mechanics.md` | Dettagli meccanici: display mode, hook, storage, permessi, limitazioni |
| `agent-teams.skill` | Pacchetto pronto da installare |

## Stato e affidabilita

La skill è costruita sulla documentazione ufficiale di Claude Code (agent teams, v2.1.178+) ed è **validata sulla carta, non ancora testata sul campo** su task reali. Gli agent team sono una feature sperimentale che cambia tra le versioni: alcuni dettagli potrebbero diventare obsoleti. Usala come base solida e verifica sul tuo setup.

Fonte: documentazione ufficiale Claude Code, sezione Agent Teams (https://code.claude.com/docs/en/agent-teams).

## Licenza

Rilasciata sotto licenza MIT. Vedi il file `LICENSE`.
