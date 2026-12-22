# Kartika GP 3D — Nusantara Kart Championship

[![make.fun · best-kart-racer-game-20261222-1600](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)](https://make.fun/bounty/best-kart-racer-game-20261222-1600?utm_source=github&utm_medium=readme&utm_campaign=best-kart-racer-game-20261222-1600)

Eight karts, three laps, three arenas, five weathers. Kartika GP 3D is an
original 3D kart racer with a chase camera: pick your arena — Sirkuit Senja
(lake, town and ferris wheel), Arena Pantai Tropis (beach, sea, lighthouse
and sailboats) or Arena Gunung Salju (snowy hairpins, igloos, snowmen and a
ski lift) — and your weather: Cerah, Senja, Hujan, Malam or Berkabut. Rain
and snow make the road slippery, night and fog light up the kart headlights
and track lamps. Drift through the bends to charge a mini-turbo, grab
floating item boxes for chili boosts, banana peels, coconut shells, shield
bubbles and starfruit, hit the golden boost pads, and cross the checkered
finish line first against seven AI rivals.

Title, arena/weather picker, garage/collection, how-to-play, settings and pause menus, a live
minimap, lap counter, position badge and a full podium results table are
included. All art and sound are generated in code; the only library is the vendored
three.min.js beside the game, so it runs fully offline from static files
with no build step.

## Play

```sh
node serve.ts        # then open http://localhost:8080
```

WASD / arrow keys drive, SHIFT drifts, SPACE uses an item, P pauses,
R resets to the track, M mutes. Add `?shot=options|rain|night|podium` (or `grid|race|drift`) for the
staged scenes used in `screenshots/`.

## Hand in

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` with the vendored make.fun library.
