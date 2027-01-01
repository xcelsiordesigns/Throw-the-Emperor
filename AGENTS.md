# AGENTS.md — Repo-wide instructions for AI coding agents

You are working on **Throw the Emperor**, a game project.

## Before you change anything
1. Read `docs/WORKFLOW.md` for branching and review rules.
2. Check `docs/design/` for the current Game Design Document (GDD) and any spec
   relevant to your task. Design decisions live there, not in code comments.
3. Never commit directly to `main`. Always branch (`feat/`, `fix/`, `chore/`,
   `art/`, `qa/` prefixes) and open a pull request.

## Role routing
Pick the agent role that matches your task and follow its definition in
`.github/agents/`:
- Gameplay/mechanics → `gameplay-engineer.agent.md`
- Mechanics/balance/level design → `game-designer.agent.md`
- Build, CI, tooling → `tools-pipeline.agent.md`
- Assets, audio → `art-audio.agent.md`
- Bugs, testing, polish → `qa-polish.agent.md`

## Hard rules
- **No large binaries in git-lfs-less commits.** Asset files go through the
  asset pipeline (see `docs/WORKFLOW.md`); source art lives in `game/assets_src/`.
- Keep the build green. CI in `.github/workflows/` must pass before merge.
- Small, focused PRs (< ~400 changed lines where practical).
- Update `docs/design/` whenever you change gameplay-facing behavior.
- Never invent engine APIs: the project engine is set in `game/` — verify before
  writing engine-specific code.
