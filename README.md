# lowtide-atlas

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/wer930821/lowtide-atlas/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/wer930821/lowtide-atlas/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**LOWTIDE ATLAS — the road is a river twice a day: walk it at ebb, sail it
at flood · 7 tides × 6 biomes × 12 harbors × 9 cargoes × 5 weathers**

An open-world tide-courier game in a single offline HTML file. A seeded
archipelago of 12 harbor villages is joined by causeways whose decks sit in
the intertidal band: dry roads at ebb, rivers at flood. You are the courier.
Read the tide table, take contracts from the board, and decide for every leg
whether to walk it, wade it (soaking the cargo), or wait and sail the same
road. Villagers gather clams at ebb, boat home at flood and light lamps at
night; caravans get stranded by the rising water and pay rescuers; storm
surges flood the roads early.

## Systems

| System | Depth |
| --- | --- |
| Tides | 7 named stages, live tide-table curve, causeway flood line, next-tide countdown |
| World | seeded fBm archipelago, domain-warped coasts, 6 biomes, 12 harbors, 8 landmarks |
| Travel | walk / wade / sail auto-switching, 3 boat tiers, shallows drag, click-to-route |
| Route planner | legs coloured by forecast tide: walk (gold), sail (blue), soak (red) |
| Contracts | 9 cargoes with soak risk, deadlines, pay by distance, S/A/B/C grading |
| Ecology | 72 villagers on readable tide schedules, 7 caravans, gulls, crabs, fireflies |
| Weather | 5 weathers incl. storm surge that raises the flood |
| Progression | reputation, 9 stacking upgrades (pick 1 of 3), 12 feats, fog-of-war atlas |
| Presentation | day/night cycle, lighthouse beam, rain, procedural WebAudio, particles |

7 × 6 × 12 × 9 × 5 = **22,680 crossings** — every number above is a real
table in the source, not marketing.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# then open game/index.html in a desktop browser
```

Controls: WASD/arrows walk & sail · click set route · E contract board ·
1–3 pick card · M atlas · H help · P pause · wheel zoom.
Demo scenes for screenshots: `game/index.html?demo=1&scene=1..4`.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
