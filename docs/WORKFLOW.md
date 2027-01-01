# Workflow

## Branching
- `main` is always buildable; protected — no direct pushes.
- Short-lived branches, prefixed: `feat/`, `fix/`, `art/`, `qa/`, `chore/`.
  Example: `feat/emperor-throw-physics`.
- Merge via pull request only, with CI green.

## The loop
1. **Design** — Game Designer writes/updates the spec in `docs/design/` with
   acceptance criteria.
2. **Build** — the matching agent implements on a branch; PR references the
   issue + GDD section.
3. **Verify** — CI runs; QA agent checks acceptance criteria; review approves.
4. **Merge & playtest** — merge to `main`; note results in
   `docs/design/playtests/`.

## Release process
- Tag releases as `vX.Y.Z` on `main` once CI is green and a playtest passes.
- Release notes summarize player-facing changes and link issues.
- (Automated build/release pipeline to be added by Tools & Pipeline agent once
  the engine is chosen.)

## Asset rules
- Source art/audio: `game/assets_src/` (editable originals).
- Game assets: `game/assets/` (exported, never hand-edited).
- Large binaries require a storage decision (Git LFS vs external) — record it
  here before committing anything over ~5 MB.

## Decisions log
| Date | Decision | By |
|---|---|---|
| 2027-01-01 | Repo scaffolded: agents, workflow, CI placeholder | Setup |
| TBD | Game engine/language choice | — |
| TBD | Large-binary storage (Git LFS?) | — |
