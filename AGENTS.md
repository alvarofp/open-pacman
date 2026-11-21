# AGENTS.md

## Project shape

- Static vanilla JS/HTML/CSS Pac-Man MVP. Entry point is `src/index.html`; there is no `package.json`, build, test, lint, or typecheck config. Verification is manual: open the page in a browser and check the DevTools console.
- Scripts are classic (not ES modules) and load in dependency order in `src/index.html`: `maze.js` → `game.js` → `render.js` → `main.js`. Modules communicate through `window` globals (`MAZE`, `DIRS`, `createGame`, `update`, `draw`). Preserve the order/global style unless converting all files together.
- `src/js/maze.js` owns maze geometry: 31×28 `MAZE_STR` parses into a pristine numeric `MAZE`. Tile codes: `1` wall, `2` dot, `3` pen door, `0` empty. `createGame()` copies `MAZE` into `game.grid`; `render.js` draws from `game.grid`, not `MAZE`, or eaten dots come back.
- Gameplay constants are load-bearing: `TUNNEL_ROW = 14` is the only wrap row; door tile `3` blocks Pac-Man but not ghosts; turns and dot pickup happen only at cell alignment with speeds `0.125`/`0.1` cells per frame. Don't change speeds casually.

## Spec-driven workflow

- This repo exists to practice spec-driven development. For feature work, read `.agents/skills/spec/SKILL.md` (clarify, then write a spec only) and `.agents/skills/spec-impl/SKILL.md` (implementation) before coding. Both are marked `disable-model-invocation: true`, so they are not auto-triggered; read the files directly or ask the user to invoke `/spec` / `/spec-impl` where those commands exist.
- Specs go in `specs/NN-slug.md`, numbered sequentially from `01-`, using `.agents/skills/spec/template.md`. `/spec-impl` refuses any status that does not mean `Approved`; the human, not the agent, changes `Draft` to `Approved`.
- `specs/.spec-config.yml` is seeded with defaults when `/spec` first runs: `AutoCreateBranch: true` creates/switches to `spec-NN-slug` (existing branch means resume after confirming the step); `AutoCommitSteps: false` means never commit unless explicitly asked. When enabled, each step is committed as `spec-NN-step-MM` with only that step's files staged; never push or bypass hooks with `--no-verify`.
- `.agents/skills/*` are recorded in `skills-lock.json` with a source commit and hash. Editing them by hand leaves the lock stale.
- The skills' session-context snippets use Bash (`date +%F`, `ls specs/`). In this Windows shell use `Get-Date -Format yyyy-MM-dd` and `Get-ChildItem specs` equivalents; never invent the spec date.

## Conventions and environment

- README, code comments, and UI strings are Spanish. Keep specs, in-code prose, and UI text in Spanish unless the user asks otherwise.
- No git remote, hooks, or CI config exist. Don't assume PR checks, branch protection, or a deploy pipeline.
