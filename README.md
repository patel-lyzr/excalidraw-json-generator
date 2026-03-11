# excalidraw-json-generator

Transforms visual ideas, wireframe concepts, and diagram descriptions into properly formatted Excalidraw JSON files. Supports UI mockups, flowcharts, wireframes, and diagrams.

## Run

```bash
npx @open-gitagent/gitagent run -r https://github.com/patel-lyzr/excalidraw-json-generator
```

## What It Can Do

- Generate Excalidraw wireframes from text descriptions
- Create flowcharts and process diagrams
- Build UI mockups (login forms, dashboards, navigation layouts)
- Modify existing Excalidraw JSON files
- Output clean, valid Excalidraw JSON saved as .json files

## Examples

```
"Create a simple login form wireframe with username, password fields and a submit button"
"I need a flowchart showing: Start -> Check Input -> If Valid go to Process, if Invalid go to Error -> End"
"Make me an admin dashboard wireframe with a sidebar, header, and main content area with some cards"
```

## Structure

```
excalidraw-json-generator/
├── agent.yaml
├── SOUL.md
├── RULES.md
├── README.md
├── skills/
│   └── excalidraw-generate/
│       └── SKILL.md
└── knowledge/
    ├── index.yaml
    └── excalidraw-schema.md
```

## Built with

[gitagent](https://github.com/open-gitagent/gitagent) — a git-native, framework-agnostic open standard for AI agents.
