# Emberfall Duels

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/jaysssslu/makefun-emberfall-duels/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/jaysssslu/makefun-emberfall-duels/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

[![make.fun](https://img.shields.io/badge/make.fun-bounty-gold)](https://make.fun/bounty/best-card-game-20261218-0000)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Offline](https://img.shields.io/badge/plays-offline-blue)](game/index.html)

A tiny, original card duel that runs offline in a desktop browser.
Entry for the make.fun bounty **Make the best card game**
(https://make.fun/bounty/best-card-game-20261218-0000).

![Title screen](screenshots/1-title.jpg)
![Mid-duel](screenshots/2-battle.jpg)

## How to play (10 seconds)

- You and the Ember Warden start at **24 HP**. First to 0 falls.
- Each round you get **3 energy**; cards cost 0–3. Click a card (or press 1–5), then **END TURN** (Space).
- His **next move is always shown** — shield before the big swing, or race him.
- 10 card types: Ember Jab, Twin Fangs, Glass Pierce (ignores shield), Fall Nova,
  Aegis Bloom, Bulwark, Warm Mend, Cinder Drain, Kindle (+4 to next attack), Spark Surge.
- A duel lasts about 4 rounds.

## Run it

Open `game/index.html` in Chrome — no build step, no network, no dependencies.
Sound is synthesized with WebAudio; press ♪ to mute.

## Layout

- `game/index.html` — the whole game (HTML/CSS/JS, original art via CSS gradients)
- `screenshots/` — 4 real renders: title, battle, clash, victory
- `main.ts` — copies `game/` + `screenshots/` to the output dir and writes `dossier.json`
  via `vendor/makefun-game.ts`
- `vendor/makefun-game.ts` — the make.fun kit library, copied unchanged

## License

MIT — see [LICENSE](LICENSE).
