# AI session record

Built 2026-12-08 (evening, Asia/Shanghai) in a single AI coding-agent session for the make.fun bounty "Make the best soccer game" (https://make.fun/bounty/best-soccer-game-20261207-1600, deadline 2026-12-08 16:00 UTC).

- Verified the bounty, deadline, rewards and deliverables on the official make.fun bounty page.
- Wrote the complete game from scratch as one self-contained file: `game/index.html` (Canvas rendering, formation/pressing AI for both 5-a-side teams, dribbling, passing, charged shooting with mouse aim, tackling, goalkeeper AI, posts, scoreboard, match clock, goal celebrations, full-time screen, synthesized WebAudio sound, keyboard/mouse/touch input).
- Copied `vendor/makefun-game.ts` unchanged from the make.fun game kit and used the kit's `main.ts` hand-in program; verified locally with `MAKEFUN_OUTPUT_DIR=/tmp/soccer-out node main.ts` (dossier.json built, ~1.05 MB, under the 1.5 MiB cap).
- Headless self-test: simulated full matches in Node (match ends on the clock, goals register, no JS errors) and tuned difficulty balance from the results.
- Screenshots are real headless-Chrome renders of the game's own code, staged via `?shot=play|goal|title|end`.
