# SDLC AI

A starting point for building software with AI agents through small, reviewed documents instead of one big prompt. It follows Anthropic's [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook).

Inside you'll find templates for the documents that guide the agent (`intent.md`, `spec.md`, `plan.md`) and a few skills that support the process.

## Why this approach

With the right guidance, AI writes better code, faster. The developer's job today is to give it that guidance, so that it produces quality software that meets the specifications you define.

This process helps you split your software, or a single problem, into small phases that you control. You know exactly what the AI is going to do before it does it, and you get the result you wanted without losing quality.

**Try it on your next project.** Clone the repo and write your first intent:

```sh
git clone https://github.com/MicheleDellaquila/sdlc-ai.git my-project
```

## Workflow

```mermaid
stateDiagram
   
    state "intent.md" as intent
    state "spec.md" as spec
    state "plan.md" as plan

    state Design {
        [*] --> intent: /grill-me
        intent --> intent: review
        intent --> spec
        spec --> spec: review
    }

    Design --> Development: new chat

    state Development {
        [*] --> plan
        plan --> plan: review
        plan --> testing
        testing --> deploy
        deploy --> [*]
    }
```

Use `/retro` to analyse your sessions and spend less time reviewing documents. For each new idea, ticket or incident, create a subfolder in `intents/` that holds its intent, spec and plan:

```
intents/
└── user-login/
    ├── intent.md
    ├── spec.md
    └── plan.md
```



## Credits

The skills (`grill-me`, `retro`, and `writing-for-agents`) come from [Matt Pocock](https://www.aihero.dev/skills).

## License

[MIT](LICENSE)
