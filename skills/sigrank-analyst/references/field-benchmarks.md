# Field benchmarks and historical exploration — contract 1.2.0

## Start with the operating ratio

The operating ratio R/I : 1 : O/I makes reuse and generation legible. Keep W separate through Construction W/R. Explore the whole field and identify supported contrasts, using returned canonical archetypes for live rows. A ratio of arithmetic-mean counts is not a mean or median of per-operator ratios.

## One matching live population

All live reads now default to Total / claimed operators / all-time. Pass view=total and window=all explicitly for a normal board overview. A platform filter retains claimed operators unless view=platforms explicitly requests the broader public population. The tools identify dataset=live; unclaimed does not establish seed origin. Keep scope identical across focal profiles and statistics.

## Means, typical use and ranges

Use get_field_stats to answer average-user token-count questions. token_distributions contains input, output, cache_read, cache_write and total (the sum of all four, only with complete pillars). Each distribution returns n, missing_count, zero_count, mean, min, p25, median, p75, p95 and max. distributions contains the same statistics for derived metrics. They cover the complete selected population, not a top-100 subset. Name the metric-specific denominator. Missing values are not zero; present mean and median together when skew makes that useful. These are counts per selected snapshot, not daily usage without real duration data. snapshot_coverage gives observation-date range and whether actual periods align.

## Highest, lowest and the entire board

get_leaderboard accepts sort_by: yield, leverage, velocity, snr, construction, dev10x, scale_v, input, output, cache_write, cache_read or total, plus order=asc/desc. Sorting happens before pagination; nulls remain last in either direction. rank is published placement; position is position in the requested metric sort. Non-compounding Yield, Leverage and 10xDEV are null under the same eligibility rule the board uses, while observed token counts remain available. Do not invent an out-of-order ranking from those undefined values.

For all operators, request limit=100 and follow next_cursor until null if total_eligible is larger. Cursors bind to scope, order and unchanged field content; if rejected, restart instead of splicing snapshots. Report partial coverage if the user asks to stop. For a highest/lowest question, use the requested sort metric rather than selecting extremes from Yield's first page. Do not describe a small input denominator as proof of better work.

## Platform comparisons

Use get_platform_stats rather than downloading and averaging leaderboard pages. It returns per-platform distributions, population_size, snapshot dates, common_period and periods_aligned. Top-level record_count counts operator-platform records; unique_operator_count and overlapping_operators disclose overlap. Never add group populations and call that unique people. Use each metric's n, not an unweighted average of group means. Compare common_period and the overall periods_aligned flag before describing equal-duration differences. A median of cumulative snapshots is not a standardized daily platform benchmark or causal platform effect. Explain small sample sizes proportionately.

## Frozen July archive

Use get_historical_board(dataset=july_2026) for the frozen July 31, 2026 proof-of-concept field. It reads no live database. Results identify source composition (1,626 seeded, 16 recorded real), archive date and version, full-selected-field distributions, and at most 100 rows per page. Filters: platform or up to ten codenames obtained from archive rows. Sort/order/cursor behave as above; rank is the archived placement and position is requested ordering. Original class labels and recorded values are preserved. Construction is W/R where those archived pillars permit it; do not replace the archived class with a modern Build Archetype.

Use returned rows for bounded charts, retaining dataset, date, scope, units and missingness. For whole-field distributions, prefer the returned complete-field summary rather than charting only the first page as the whole population. Request two codenames together for a same-archive comparison. One frozen snapshot is not an individual trajectory. The article and archive counts may differ because they are separately dated datasets. See the July guide for original articles.

## Server rollout check

This package requires Analyst contract 1.2.0 and seven tools. If the host still lists only five, report the deployment mismatch and keep using only available tools. Do not invent a successful archive/statistics query or substitute live records. The old shared main MCP remains a separate integration.
