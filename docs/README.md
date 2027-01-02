# View Point : Heat Map — page

`index.html` is the Heat Map page. It reads its numbers from
`../heatmap/latest.json`, published daily by the scheduled refresh, via
the raw.githubusercontent.com URL set in `DATA_URL` near line 2635.

## Fixed 2 January 2027

1. `DATA_URL` was the relative path `data/latest.json`. The deployed page had
   been reading a frozen copy on the web host dated 18 December 2026 and
   reporting it as LIVE, because the fetch genuinely succeeded. Now points at
   the published feed.
2. `DATA_TIMEOUT` 4000 -> 15000 ms. The feed is ~466 KB and growing.
3. `PAGE_BUILD` / `VERSION_UPDATED` added, kept separate from the feed's
   `meta.build`, which `applyLive()` overwrites.
4. Banner split into three fields; `AS OF` now prints real Dhaka time rather
   than UTC labelled BST.
5. `composite()` returns the WORST of the nine lenses, not their mean. The mean
   let eight lenses at the no-event floor of 18 dilute one at 100, so red was
   unreachable and 26 districts showed green with a lens at maximum.

See `heatmap/data-contract.md` in the attached Project for the full record.

## Deploying

Upload `index.html` to the `HeatMapV08` folder on the web host, then hard
refresh. Delete the stale `data/` folder there: while it exists, any revert of
index.html lands back on it and reports LIVE.
