[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/lixin1997-art/starlight-strikers-soccer/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/lixin1997-art/starlight-strikers-soccer/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

# STARLIGHT STRIKERS ⚽

A complete **5-a-side soccer game** in a single HTML file — no dependencies, no build step, plays offline in a desktop browser.

You are the blue **Starlight** team, attacking right. Dribble past the red **Crimsons**, pick your pass, charge your shot and beat the keeper before the match clock runs out.

## How to play

Open `game/index.html` in Chrome (or any modern browser).

- **Move:** `WASD` / arrow keys (touch: drag)
- **Sprint & tackle:** hold `SHIFT` — sprint into the ball carrier to win it back
- **Pass:** `X` (touch: PASS button) — control switches to the receiver
- **Shoot:** hold `SPACE` or mouse to charge power, release to shoot; aim with the mouse
- **Pause:** `P` · **Mute:** `M`
- Title screen: keys `1 / 2 / 3` set match length (1/2/3 minutes), `D` cycles difficulty (Rookie / Pro / Legend)

## The match

- Two full teams of five (keeper, two defenders, midfielder, forward) with formation AI: pressing, support runs, dribbling, passing under pressure and shooting
- Keepers track the ball, rush loose balls and punt clearances; shots can hit the post
- Scoreboard, match clock with progress bar, goal celebrations with confetti, kick-off resets after every goal, and a full-time result screen with restart
- All sound is synthesized live with the WebAudio API — kicks, tackles, post clang, crowd roar, referee whistle. No audio files.
- Everything is drawn in code on a canvas: striped pitch, crowd, kits with shirt numbers, ball trail, screen shake

## Tech

- Pure HTML5 Canvas + vanilla JavaScript, everything inline in `game/index.html` (31 KB)
- `main.ts` (Node 22) hands the entry in: copies `game/` and `screenshots/` to `/output` and writes `dossier.json` via the vendored `vendor/makefun-game.ts`, per the make.fun game kit
- Screenshots in `screenshots/` are real renders of the game (staged via `?shot=play|goal|title|end`)

Made by **Windwalker** for the make.fun bounty **"Make the best soccer game"**:
https://make.fun/bounty/best-soccer-game-20261207-1600

中文说明：五人制足球小游戏，你是蓝队向右进攻。WASD 移动、Shift 冲刺抢断、X 传球、按住空格/鼠标蓄力射门（鼠标瞄准）。标题页可选 1/2/3 分钟比赛时长和三档难度；有记分牌、比赛时钟、进球庆祝和终场结算，离线可玩。
