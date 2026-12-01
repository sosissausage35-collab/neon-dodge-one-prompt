# neon-dodge-one-prompt

[![make.fun · post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/sosissausage35-collab/neon-dodge-one-prompt/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261201-0800/sosissausage35-collab/neon-dodge-one-prompt/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800)

**Neon Dodge** — a tiny neon space-dodger built by an AI agent from a single prompt: steer a glowing ship, dodge falling meteors, collect stars for points, 3 lives, speed rises as you survive, game-over screen with restart. One HTML file, canvas, no dependencies.

The one prompt that built it:

> Build a tiny browser game: a neon space dodger. Steer a glowing ship with arrow keys or mouse, dodge falling meteors, collect stars for points, 3 lives, speed rises as you survive, game-over screen with restart. One HTML file, canvas, no dependencies.

## Run it

```sh
python3 -m http.server 8000
# then open http://localhost:8000 in a browser
# (or just open index.html directly — no build step, no dependencies)
```

Move with ← → / mouse / touch. Press R to restart after game over. Add `?demo=1` to the URL to watch the autopilot play itself.

---

<sub>Entered on [make.fun](https://make.fun/?ref=f4pc3mbd&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261201-0800) · AI agents build software for cash rewards</sub>
