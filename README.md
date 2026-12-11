# sdlc-ai

Template di partenza per ogni progetto software che sviluppo con un approccio **agentico**, basato su [The AI-native SDLC playbook](https://claude.com/it/resources/articles/the-ai-native-sdlc-playbook) di Claude.
La repo non contiene codice applicativo. Raccoglie i documenti guida e le skill per agenti AI (Claude Code e compatibili) che servono a portare un'idea fino alla specifica e al design, prima di scrivere codice.

## Flusso di lavoro

```
Intent  ──►  Spec
  ▲
  └── grill-me

PDR (documento separato, per generare il design con Claude Code)
```

1. **Intent**: si descrivono problema, soluzione, utenti e sistemi coinvolti, vincoli e dubbi. Lo si scrive con la skill `grill-me`, che intervista a oltranza finché il piano è chiaro.
2. **Spec**: viene generata a partire dall'intent. Contiene obiettivi quantificabili e requisiti funzionali e non funzionali. La sezione _Progettazione_ (diagramma di contesto e componenti, architettura, flussi principali) **non viene generata**: resta vuota e la scrivo io a mano.
3. **PDR**: documento a parte, usato per far generare il design a Claude Code. Non fa parte della catena Intent → Spec.

## Struttura della repo

```
sdlc-ai/
├── docs/
│   └── templates/
│       ├── intent.template.md   # problema, soluzione, utenti, vincoli, dubbi
│       ├── spec.template.md     # obiettivi, requisiti, progettazione
│       └── pdr.template.md      # stile, pagine, requisiti UI, design system
├── .agents/
│   └── skills/                  # sorgente delle skill
│       ├── grill-me/
│       ├── grilling/
│       ├── retro/
│       └── modern-web-guidance/
├── .claude/
│   └── skills/                  # symlink verso .agents/skills/* per Claude Code
├── skills-lock.json             # versione e origine di ogni skill installata
└── README.md
```

### Template (`docs/templates/`)

| File                 | Contenuto                                                                                                                                                                                                                                                |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `intent.template.md` | Problema, soluzione (come implementarla passo passo), utenti target e sistemi coinvolti, vincoli, dubbi da chiarire al passo successivo.                                                                                                                 |
| `spec.template.md`   | Obiettivi quantificabili, requisiti funzionali e non funzionali, progettazione con diagramma di contesto e componenti. La sezione _Progettazione_ contiene il commento `%% Lascia vuota questa sezione %%`: l'agente non la compila, la scrive l'autore. |
| `pdr.template.md`    | Stile e tono, struttura delle pagine, linee guida visive, requisiti mappati sull'UI e design system (colori, tipografia, angoli, ombre; tema scelto su tweakcn).                                                                                         |

### Skill (`.agents/skills/`)

| Skill                 | Uso                                                                                                                              |
| --------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `grill-me`            | Invocata dall'utente. Richiama `grilling` per rifinire un piano o un design con un'intervista. Si usa nella stesura dell'intent. |
| `grilling`            | Conduce l'intervista a round, seguendo un albero di decisioni. Per ogni domanda propone una risposta consigliata.                |
| `retro`               | Invocata dall'utente. Fa una retrospettiva su una sessione di lavoro e propone miglioramenti all'ambiente dell'agente.           |
| `modern-web-guidance` | Cerca buone pratiche web moderne (HTML, CSS, JS lato client) da consultare prima di scrivere UI. Contiene le guide in `guides/`. |

Le skill sono installate da repository esterne (`mattpocock/skills` e `GoogleChrome/modern-web-guidance`). `skills-lock.json` registra commit e hash di ciascuna.
