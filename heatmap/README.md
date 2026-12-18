# View Point : Heat Map — data

Machine-written data for the dashboard at
<https://neomindconsortium.xyz/HeatMapV08/>.

| File | What it is |
|---|---|
| `latest.json` | What the dashboard reads. Replaced by the daily job. |
| `YYYY-MM-DD.json` | That day's copy, kept so history is real rather than modeled. |

The page reads `latest.json` over HTTPS at load. If this file is missing,
slow or malformed the dashboard falls back to the snapshot built into its
own HTML and says so in its banner — it does not break.

The schema, and the rules about what may and may not be written here, are in
the project document `heatmap/data-contract.md`. The two that matter most:

- An indicator that could not be fetched gets `"series": []` so the page
  shows **not available**. Never write a generated number in its place.
- A value carried forward from an earlier day keeps its real `as_of` date,
  so it reads as old rather than fresh.

Scale throughout: **complexity, 1–100, low is good.** Sentiment keeps its own
−5 to +5 scale and is derived by the page.
