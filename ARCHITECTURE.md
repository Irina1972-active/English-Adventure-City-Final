# Project Architecture

```text
index.html
├── showcase cards
├── rules modal
├── language selector
└── links to games
    ├── games/math-escape-lab.html
    ├── games/art-museum-mystery.html
    └── games/eco-explorer.html
```

## State storage

Browser `localStorage` stores completed difficulty levels.

Examples:

```text
math_junior_complete
art_explorer_complete
eco_expert_complete
```

## Locking logic

```text
Junior = always open
Explorer = open only if Junior is complete
Expert = open only if Explorer is complete
```

Each game also maintains an internal stage index. The next stage is rendered only after the current task is solved correctly.
