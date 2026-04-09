# controlled-ai-execution-skill

Reusable Agent Skill package for running complex AI work on a single controlled mainline.

Included skill:

- `controlled-ai-execution`

## Install

Install the skill package from GitHub:

```bash
npx skills add fitoe/controlled-ai-execution-skill
```

Install just this skill from the repo:

```bash
npx skills add fitoe/controlled-ai-execution-skill --skill controlled-ai-execution
```

## What It Does

`controlled-ai-execution` is a workflow skill for:

- keeping one main goal active at a time
- shrinking work into bounded tasks
- separating implementer, spec review, and code quality review
- enforcing verification before advancing
- protecting the mainline from uncontrolled AI scope expansion

## Repository Layout

```text
controlled-ai-execution-skill/
├── README.md
└── controlled-ai-execution/
    ├── SKILL.md
    └── agents/openai.yaml
```
