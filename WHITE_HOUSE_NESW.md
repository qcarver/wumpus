# White House NESW — Wumpus look-and-feel branch

A deliberately small visual experiment for **Lantern House**: write as we play.

This branch starts with the existing `as_html/index.html` Wumpus game and changes only its presentation and facing affordances.

## What changed

- Orthogonal **North / East / South / West** board instead of isometric/diagonal Zaxxon projection.
- Original white-house-inspired SVG ground tile and miniature cottage at the entrance. No CraftPix assets bundled.
- Original **4×4 NESW hero sprite sheet** (`as_html/assets/hero-nesw.svg`): rows N,E,S,W; columns four walking frames. Idle and shooting reuse atlas frames.
- One-click **N E S W compass facing**, without walking. Keyboard **1, 2, 3, 4** faces N,E,S,W respectively.
- Legacy rotate-left/right/forward, bow, arrow, map, pits, Wumpus, gold, generation, score and hazards are retained.

## Run

Open `as_html/index.html` locally in Firefox or serve this directory as a static website.

## Known limitations

This is a **visual prototype**, not a Zork port. The simple original SVG character is a placeholder for a later professionally illustrated sprite sheet, and the white house is an original thematic drawing, not a licensed CraftPix pack. The preexisting Wumpus character/asset files remain unchanged; review their provenance before redistributing commercially.

No browser-based smoke test was run in this change. Check cardinal movement, blocked cells, pit deaths, Wumpus arrow hit, picking up gold and climbing out on a static deployment.
