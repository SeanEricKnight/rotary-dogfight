# AGENTS.md — Rotary Dogfight

> **Keep token use to a minimum.** Read only what the task needs (search before opening big files), keep outputs short, no recaps or narration. Never trade away correctness, safety or required checks to save tokens.

Public repo. Turn-based WWI dogfighting game, Chrome-first browser build with a platform-independent rules engine (`flight-core.cjs`); an iPhone app is a future option. `main` deploys to GitHub Pages (`.github/workflows/pages.yml`). Formerly "Canvas Aces"; use "Rotary Dogfight" / `rotary-dogfight`. Shared by Claude, ChatGPT/Codex and other assistants Sean authorizes.

## Start
1. [STATE.md](STATE.md) (version, open questions, who has what), then `git log --oneline -10`. Claim the work in STATE.md before editing.
2. As needed: [README.md](README.md) (how to play, tests), [PROTOCOL.md](PROTOCOL.md) (engine and recording rules), [PLAYTEST_GUIDE.md](PLAYTEST_GUIDE.md), [IDEAS.md](IDEAS.md).
3. Design work: Sean's game-design rules live in the private `SeanEricKnight/shared-mind` repo (route in its AGENTS.md).

## Every change
1. `git pull --rebase` first.
2. Rules live in `flight-core.cjs`; after editing it run `npm run sync:core` (embeds it in both HTML entry points).
3. Bump `package.json` version (and the rule version in PROTOCOL.md if rules changed); keep old saves loadable.
4. `node tools/checksums.cjs --write` (`npm run checksums` only verifies), then `npm test` (no install needed; verifies the whole checksum manifest). Simulated results are regression checks, not evidence about human players.
5. Update STATE.md and README; commit signed as yourself (`[Claude]`, `[ChatGPT]`, `[Gemini]`, `[Sean]`; dated `YYYY-MM-DD [Name]` in STATE/CHANGELOG lines); push.

## Boundaries
Public repo: no personal details and nothing from Sean's private repos beyond pointers. Keep the Ace of Aces tribute/non-affiliation wording.
