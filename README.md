# Lantern Bay Kart Cup

A complete original top-down 2D canvas kart racer built as a single self-contained offline HTML file (`game/index.html`, no external URLs, no CDN, no images or fonts from the network). Race 5 AI rivals around a colorful coastal circuit drawn as a closed centerline loop with asphalt, red/white curbs, checkered start/finish line, grass, beach, sea with waves, grandstand, lanterns, tire stacks, and trees. 3 laps per race; drift with Shift/Space to build a mini-turbo; collect BOOST/SHIELD/OIL item boxes; full HUD, minimap, podium results, pause/mute, and deterministic screenshot scenes via URL params.

## How to play

Open `game/index.html` directly in a desktop Chrome/Edge browser (fully offline), or serve locally:

```
node serve.ts
# then open http://localhost:8080
```

Controls:
- Arrows / WASD — accelerate, brake/reverse, steer
- Shift / Space — drift while steering at speed; release after ~0.7s for a mini-turbo boost
- E / F / Ctrl — use held item
- P / Esc — pause during race (Resume / Restart)
- M — mute audio
- Enter — start race / restart after finish
- Mouse — click START RACE, RACE AGAIN, Pause/Mute buttons during race

Items (from floating `?` item boxes on the track):
- BOOST — speed burst with flame particles
- SHIELD — translucent bubble blocking oil for a few seconds
- OIL — drop a slick behind your kart; rivals hitting it spin out unless shielded

Race 3 laps vs 5 AI rivals: Mina, Toro, Piko, Sana, Rex. Finish 1st–3rd to reach the podium.

## Features

- Single offline HTML file: canvas + inline CSS/JS, no network assets
- Deterministic seeded RNG from `?seed=` URL param
- Screenshot scenes: `?shot=start|play|end&seed=1`
- Kart physics with grip, friction, off-track slowdown, kart-vs-kart collision
- Lap counting, progress ranking, position tower
- HUD: lap counter, position tower, timer, lap/best lap, speed, item slot, minimap
- WebAudio synthesized sounds only (engine hum by speed, countdown, GO, item chime, boost, spin, lap jingle, finish fanfare); audio starts only after first user gesture
- Drift/mini-turbo with tire smoke and boost flames

## Screenshot scenes

- `?shot=start&seed=1` — title banner, START button, all 6 karts on starting grid
- `?shot=play&seed=1` — mid-race scene: karts spread on track, player lap 2 mid-pack, item boxes, oil slick, shield, full HUD
- `?shot=end&seed=1` — podium, results table, confetti, RACE AGAIN button

## Badges

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) [![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/lukeyyyy1990-max/lantern-bay-kart-cup/rank.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600) [![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/lukeyyyy1990-max/lantern-bay-kart-cup/reward.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)
