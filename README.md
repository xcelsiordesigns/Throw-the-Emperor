# Throw the Emperor

A game project. Repo layout, agents, and workflow are set up — see below.

## Repository Layout

```
.github/
  agents/          # Agent role definitions (design, code, art, QA, release)
  workflows/       # CI/CD pipelines
  ISSUE_TEMPLATE/  # Issue templates (bug, feature, art asset)
  PULL_REQUEST_TEMPLATE.md
AGENTS.md          # Repo-wide instructions for AI coding agents
docs/
  design/          # Game design documents
  WORKFLOW.md      # Branching, review, and release process
game/              # Game project source (engine TBD)
```

## Agent Roster

| Agent | Role | Definition |
|---|---|---|
| Game Designer | Mechanics, levels, balance, GDD | `.github/agents/game-designer.agent.md` |
| Gameplay Engineer | Core gameplay code, physics/input | `.github/agents/gameplay-engineer.agent.md` |
| Tools & Pipeline | Build, tooling, CI, asset pipeline | `.github/agents/tools-pipeline.agent.md` |
| Art & Audio | Sprites, animation, sound direction | `.github/agents/art-audio.agent.md` |
| QA & Polish | Testing, bug triage, game feel | `.github/agents/qa-polish.agent.md` |

## Getting Started

1. Read `AGENTS.md` and `docs/WORKFLOW.md`.
2. Pick an open issue labeled `good-first-task`.
3. Branch from `main`, open a PR, wait for CI + review.
