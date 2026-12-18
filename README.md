# best-card-game-20261218-0000-v3

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/xenopatijaya/best-card-game-20261218-0000-v3/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/xenopatijaya/best-card-game-20261218-0000-v3/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**MOONLEDGER — Bid exactly. Then RAISE THE MOON.**

An original open-hand trick-taking card duel. Both hands are face up, so
every round is a perfect-information puzzle: the trump suit rotates
☀ SUN → ☾ MOON → ≈ TIDE, you bid exactly how many of the 7 tricks you will
win (exact pays +5 lanterns, a miss costs −2 per trick) — and then either
duellist may **Raise the Moon**: a raised exact bid pays **+10**, but a
raised miss costs **−4 per trick**. Double or nothing on your read of two
open hands. Six special cards bend the rules — Eclipse is a wild 7,
Lantern is always trump 10, and an Anchor reverses the trick so the
lowest card wins.

- Original 42-card deck (Sun/Moon/Tide 1–12 + Eclipse/Anchor/Lantern ×2),
  hand-drawn layered SVG card faces and rival portraits, no external assets
- **Raise the Moon** double-or-nothing exact bids, with rivals who raise by
  personality (the Trump Dancer and the Exact-Bid Hunter live for it, the
  Cautious Keeper almost never) and by match score — trailing late, they gamble
- Campaign of 5 talking lantern-keeper rivals (speech bubbles, seven
  expression states), Quick Duel with 3 difficulties, Daily Moon seeded duel
- The Moon Ledger tracks bid → won and ☾ raises every round, a lantern
  trail shows who took each trick, and the trump banner previews next round
- Master AI simulates the rest of the round before every play; bot-verified
  balance (mirror matches ~50%, master beats casual ~88%)
- Giant, glanceable presentation: hero suit cards, huge rank/suit numerals,
  big rival portraits and score numerals — readable in a thumbnail
- Interactive How to Play, special-card Codex, stats + unlocks in
  localStorage, continue-a-match, synthesized WebAudio SFX **and** a
  pentatonic music loop, keyboard + mouse (R raise · K keep)

## Run it

```sh
node serve.ts          # http://localhost:8080
node tests/engine.test.mjs && node tests/bot.mjs
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # build dossier
```

Static files under `game/`, no build step, no network requests. MIT licensed.
