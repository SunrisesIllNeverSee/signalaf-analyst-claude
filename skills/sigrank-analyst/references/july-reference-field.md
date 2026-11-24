# July 2026 reference field

## What the field is and why it matters

The [historical SignalAF board](https://signalaf.com/board/history) preserves a frozen all-time snapshot generated on **July 31, 2026 at 12:09:09.303 UTC**. The archive manifest records **1,642 profiles: 1,626 seeded public profiles and 16 recorded as real**. These labels describe the recorded source; they do not establish independent verification or current participation.

The roughly 1,600-profile field matters as a **proof-of-concept comparison cohort**. It lets a reader explore how token-flow structures differ across a substantial fixed field, inspect example rankings and compare profiles under a dated implementation. Describe that concrete purpose before its limitations. The count is not a count of paying customers, active users, individually verified humans or a representative sample proving the benchmark's validity.

The live production leaderboard is a separate product population of current public operator records, with its own window and view. The frozen July reference field, the live board, the Four Degrees of Leverage reference (signalaf.com/wiki/four-degrees) and historical field-analysis articles are distinct sources. Do not combine their populations, medians, ranks or classification versions.

## What this plugin can do today

Use `get_historical_board(dataset="july_2026")` for the frozen July 31 field. It supplies bounded archived rows, full-selected-field token/metric distributions, source composition, date and version. Use limit/cursor for paging, sort_by/order for metric exploration, and returned codenames for specific profiles. See [field benchmarks](field-benchmarks.md) for the exact workflow. The live tools remain live; window=all never selects this archive.

Browse the historical website only for its rendered controls or details not returned by the tool. Cite the actual retrieved source and never present a live response as historical evidence.

## Comparisons and charts

- For an archive-to-archive comparison, retain the snapshot date, archive rank, selected filters and the metrics actually available. Filtered table position is not necessarily the original archive rank.
- Show observed input/output/cache-write/cache-read counts and published metrics where available. Missing values stay unknown; do not fill gaps with zero or reverse-engineer precise counts from rounded ratios.
- Explain how reuse, generation, construction and the fresh-input denominator differ. Use the applicable dated metric/classification definitions; do not silently reclassify old rows under new archetype rules.
- A live-versus-July comparison is contextual unless measurement coverage, window boundaries, cohort and definitions are aligned. It does not establish causal improvement or a person's rank across both fields.
- One frozen all-time snapshot cannot support a historical trajectory, month-by-month trend or movement claim. Do not confuse this archive with the separate retired SIGNA-RATE profile-history endpoint.
- Only make a chart from observed numeric rows the host actually retrieved, with source/date/population labels and explicit missingness. The website's chart is not automatically available as tool output.
- Pasted token counts can support a clearly labeled hypothetical comparison under the manual-preview guide. This plugin does not upload them or publish a new rank.

## Original articles and the archived board

Use the archive alongside [Volume Isn't Yield](https://signalaf.com/blog/volume-isnt-yield), [The Tool Is the Person](https://signalaf.com/blog/the-tool-is-the-person), [Tokenmaxxing, Measured](https://signalaf.com/blog/why-yield-beats-tokenmaxxing), and [Interactive Dashboards](https://signalaf.com/blog/sigrank-dashboards). Lead with the operating patterns a reader can explore, and link back to the [frozen board](https://signalaf.com/board/history).

Each article retains its own date and population. Volume Isn't Yield analyzes 1,628 records from July 13; the July 31 archive has 1,642 profiles. Treat the articles as related research, not an exact replay of the archive or today's live field. The newer website cross-links are separately prepared and must not be described as deployed until verified.

## Provenance

The app's `data/history/manifest.json` names source commit `4c610df9a78a6c396e0404d6e776919ac11c40c5`, source path `public/data/board-all_time.json`, and SHA-256 `004a91aa30713d384310dbafb64745d375114d727dd7370aa2a3b2396a437ce0`. The dedicated loader is `lib/history/board-2026-07-31.ts`; the packaged guide is documentation, not an implementation of that loader in the remote tools.
