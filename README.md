# Lantern Rot

A maze game where your lantern is dying and the walls will not sit still.

- Seeded 22×14 maze; the lantern's light radius shrinks as it burns down (~3 minutes per level).
- Every 8 steps one interior wall rotates (highlighted red) — always checked so the door stays reachable.
- Collect 3 embers to feed the lantern and unlock the green OUT door.
- The map only fills where your light has actually been; explored corridors stay dimly visible.
- Timed and step-counted runs, level progression, death when the light dies.
- Controls: WASD / arrow keys, or click a neighbouring cell. R restarts, N advances after a win.

Play: open `game/index.html` in a desktop browser (static files, no network).
Entry program: `node main.ts` copies `game/` and `screenshots/` to the output directory
(`MAKEFUN_OUTPUT_DIR`, default `/output`) and writes `dossier.json` via the vendored
`vendor/makefun-game.ts` from the make.fun competition kit, copied unchanged.

Screenshots show seeded game states (`?shot=start|play|end` in `game/index.html`):
the opening, a mid-run explored map with a shrinking lantern, and the win screen.

MIT licensed. Original game, art and names.
