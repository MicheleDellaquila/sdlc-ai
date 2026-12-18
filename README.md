# SDLC AI

A starting template for developing software with AI agents, based on the approach described in Anthropic’s handbook [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook).
The repository provides templates for the documents that guide the agent (e.g., intent.md, spec.md). In addition, there are a few skills that I've found useful in my workflow.

## Why this approach

AI has changed the way I work, for better and for worse. Honestly, what it could do to our jobs over the next few years scares me.

That's no reason to reject it. The goal is to find a balance: use AI to be more productive without handing everything over to it. That's why I adopted this approach.

I've stopped writing most of the code myself, but my role has changed rather than disappeared. I'm no longer just a builder: I think about which solutions to integrate and how something should be built. The agent writes the code; I own the problem, the design and the decisions.

That's why, to me, knowledge is the most important thing to keep growing.

## Workflow

Start by cloning this repo (or using it as a GitHub template) for your new project.

Each step builds on the artifact produced by the one before it: the spec is based on the intent, the plan on the spec, and so on. When you have reviewed an artifact, commit it, and only then move to the next step.

```mermaid
flowchart LR
    S["0. Clone<br/>this repo"] --> A["1. Plan<br/>📄 intent.md"]
    A --> B["2. Design<br/>📄 spec.md"]
    B --> C["3. Build<br/>📄 plan.md + code"]
    C --> D["4. Test<br/>📄 diff + tests"]
    D --> E["5. Deploy<br/>📄 reviewed PR"]
    E --> F["6. Maintain<br/>📄 incident record"]
    F -. "new intent.md" .-> A
```

Every arrow means: review the artifact, commit it, then hand it to the next step.

For each new idea or task, create a subfolder in `intents/` that holds its intent, spec and plan:

```
intents/
└── user-login/
    ├── intent.md
    ├── spec.md
    └── plan.md
```

### 1. Plan → `intent.md`

Write an intent when you have an idea or a task that is more than a small fix: something that needs you to make decisions and review the critical steps. Describe the problem, the solution, the users and systems involved, the constraints and the open questions. Run `grill-me` and the agent interviews you until the plan is clear.

_Helpers:_ `intents/intent.template.md`, `grill-me`

### 2. Design → `spec.md`

The agent turns the intent into measurable goals and functional and non-functional requirements. You write the _Design_ section (context and component diagrams) yourself: the template tells the agent to leave it empty.

_Helpers:_ `intents/spec.template.md`, `grill-me`

### 3. Build → `plan.md` + code

Claude Code drafts a plan from the spec in plan mode. Before approving it, question the agent: what could this change break? Which step is the riskiest? Which other options did it consider and discard? High-risk changes may need their own intent, depending on the project. Once you approve the plan, the agent writes the code.

_Helpers:_ `intents/plan.template.md`, `antislop-*`, `modern-web-guidance`, Context7

### 4. Test → diff + tests

Tell the agent how to check its own work: the project goals, the acceptance criteria, the tests that must pass. The agent writes and runs the tests and only stops when they pass.

## Repo structure

```
sdlc-ai/
├── intents/
│   ├── intent.template.md       # problem, solution, users, constraints, open questions
│   ├── spec.template.md         # goals, requirements, design (written by you)
│   ├── plan.template.md         # files that change, order of work, risks, proof
│   └── <task-name>/             # one folder per idea or task: intent.md, spec.md, plan.md
├── .agents/
│   └── skills/                  # skill sources
│       ├── grill-me/            # interviews you to sharpen a plan
│       ├── grilling/            # interview engine used by grill-me
│       ├── retro/               # session retrospective
│       ├── modern-web-guidance/ # modern HTML, CSS and JS best practices
│       └── antislop*/           # rules against generic AI output (UI, copy, code, a11y, mobile, pixel)
├── .claude/
│   └── skills/                  # symlinks to .agents/skills/* for Claude Code
├── .env                         # environment variable template (e.g. CONTEXT7_API_KEY)
├── .mcp.json                    # project MCP servers (Context7)
├── skills-lock.json             # source, commit and hash of each installed skill
├── LICENSE
└── README.md
```

## Credits

The skills are installed from these repositories and keep their original licenses:

- [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock (MIT): `grill-me`, `grilling`, `retro`
- [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) by the Google Chrome team (Apache-2.0)
- [miqdadbadjuber/anti-slop](https://github.com/miqdadbadjuber/anti-slop) by Miqdad Badjuber (MIT): `antislop`, `antislop-*`

The workflow is based on [The AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) by Anthropic.

## License

[MIT](LICENSE), except for the third-party skills listed above.
