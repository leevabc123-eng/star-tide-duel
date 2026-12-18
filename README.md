# star-tide-duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/leevabc123-eng/star-tide-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/leevabc123-eng/star-tide-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Star Tide Duel （星汐牌局）** — an original simultaneous-reveal card duel against an AI Tide Watcher, now in an upgraded v2: three modes (Classic 12 rounds, an 8-stage Campaign from Pond Sprite to Tide Sovereign, and Endless score chase), three special cards (Crown 10, Tide Herald always empowered, Seer peeks at the AI hand), animated aurora/starfield table, rarity frames, score popups, synthesized sound effects with mute, saved high scores and campaign progress, and a 5-step tutorial. Four suits (Flame, Tide, Forest, Star), a rotating tide that empowers one suit each round (+3), counter bonuses (+2), streak scoring, and a previewed next tide that makes timing and hand management matter more than raw card strength. Single static file, no network, no assets — all card art is CSS/SVG, all sound is synthesized with WebAudio. Chinese/English bilingual UI, mouse or keys 1–5 + Enter.

## How to play

Open `game/index.html` in any modern desktop browser — it plays fully offline. Pick one of your 5 cards, press **Play**, and both sides reveal at once. Power = value + tide bonus (+3 if your suit matches this round's tide) + counter bonus (+2, Flame > Forest > Tide > Flame; Star gets no bonuses but runs higher values). The round winner scores the power difference (minimum 1); winning with the tide suit adds +2; from a 3-win streak each win adds +1; draws give both sides 1 point. Highest score after 12 rounds wins. The next tide is always previewed, so saving the right suit for its tide is the core skill. A built-in hint engine and a heuristic AI (which never peeks at your hand) keep every round a real read.

Demo modes for screenshots: `game/index.html?seed=8&auto=table`, `?seed=8&auto=win`, `?seed=97&auto=loss` play real rounds through the same UI with a seeded shuffle.

## Layout

- `game/index.html` — the whole game: pure logic layer (deck, power, settle, AI, hint) separated from the UI, exported for Node testing
- `screenshots/` — title screen, mid-match table, win screen, loss screen (real renders of the game's own code)
- `main.ts` — hand-in program (Node 22, standard library only): stages `game/` + `screenshots/` into the output directory and writes `dossier.json` with `buildDossier` from `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — the make.fun kit's dossier library, copied unchanged

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Then open `game/index.html` in desktop Chrome to play.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
