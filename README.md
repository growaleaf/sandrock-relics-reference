# My Time at Sandrock: Relic Restoration & Museum Reference

Static page. A filterable, sortable, searchable table of all 57 relics: pieces to restore, museum data disc cost, museum reputation, sell price (Gols), furniture bonus, exhibit size, where to find pieces, unlocking quest, and museum donation status. A second "Best value" view ranks relics by reputation earned per data disc spent, and sell price per piece needed, computed only where both fields are numeric.

## Data

Parsed from `../source_bloxodes.html` (bloxodes.com, "All 57 Relics and How to Get Them in My Time at Sandrock", https://bloxodes.com/wiki/my-time-at-sandrock/relics, fetched 2026-12-05; page itself says "Updated on November 12, 2026") via `../parse.py` into `../parsed.json`, then embedded in `data.js` by `../build_data_js.py`.

57 relics total: 11 Small Exhibits (Shelves), 38 Medium Exhibits (Tables), 7 Large Exhibits (Platforms), 1 Mission Relic. Zero parse anomalies (no stray HTML entities, no "Read more" truncation markers). One source gap preserved as-is rather than guessed: the Mission Relic (Astronomical Telescope, #57) has no museum reputation, sell price, or exhibit size listed in the source — stored as `null`, shown as "not listed" in the table.

## Files

- `index.html` — the page (two views: All relics, Best value)
- `data.js` — the 57 relics' data (also usable from Node via `module.exports`)
- `test.js` — known-answer tests, run with `node test.js`

## Caveat

Single source. Verify in game.
