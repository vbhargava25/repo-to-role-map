# repo-to-role-map

An agent skill that reads a codebase and writes onboarding guides for different roles, all sharing one concept map.

| File in `docs/onboarding/` | For | Covers |
|---|---|---|
| `README.md` | Everyone | What the product does, and the names used on screen, in the API, in code and in the database |
| `engineer.md` | Engineers | Data flow, state ownership, side effects |
| `tech-lead.md` | Tech leads | Architecture decisions, weak spots, security gaps, release and rollback |
| `project-manager.md` | Project managers | Dependencies, unfinished work, delivery risks, questions for the team |
| `qa.md` | QA testers | User journeys, permissions, risky cases, missing tests |
| `product.md` | Product managers and designers | What can be changed and how, missing screen states |

Each guide has a short summary and a first task. Important statements are marked as seen in code, guessed or unknown.

## Install

```bash
npx skills add vbhargava25/repo-to-role-map
```

Or copy `skills/repo-to-role-map/` into `.claude/skills/` (one project) or `~/.claude/skills/` (all projects).

## Use

Open your project and ask: "Create onboarding guides for this repo."

## Status

First version. Not yet tested on a real project.
