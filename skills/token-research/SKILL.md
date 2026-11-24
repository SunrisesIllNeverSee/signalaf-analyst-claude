---
name: token-research
description: Analyze token counts, distributions, percentiles and raw aggregate data; connect SignalAF operating patterns to findings in papers and original articles with explicit evidence and population boundaries.
---

# Token research and field analysis

Use for token-count statistics, raw aggregate analysis, percentiles, platform patterns, or a research question about what token-flow evidence supports. Ordinary board browsing and individual published profiles remain with the analyst skill; a user's own measurement and hypothetical placement belong to [personal placement](../personal-placement/SKILL.md).

## Establish the evidence

Identify whether the input is a live public board, the frozen July field, a user-provided aggregate table, or a paper. State the population, metric, units, snapshot date, actual period coverage and missingness needed to interpret the question. Keep observations, reproducible calculations and research hypotheses distinct. For a supplied table, inspect only the data the user chose to provide; do not upload it to an MCP tool or request prompts, transcripts, secrets or identity files.

Read [field benchmarks](../sigrank-analyst/references/field-benchmarks.md) for exact tool inputs, denominators and pagination. Use available host tools only. If a newly added tool is still awaiting publication, state that availability problem and do not silently replace its dataset.

## Statistics that answer the question

- Use get_field_stats for full-field counts and derived-metric distributions, rather than averages of leaderboard pages. Distinguish arithmetic mean, median, quartiles and p95. Show valid n and missing n; zeros are observed values. Mean counts are not mean ratios. Explain skew through evidence rather than calling the mean a typical user.
- Use get_leaderboard with the requested sort_by and order for global extremes; follow all required cursors for row-level analysis. Published rank and requested position have different meanings. Never derive a global minimum from a Yield-sorted first page.
- Use get_platform_stats for operator-platform comparisons and disclose overlap, sample sizes and actual-period alignment. Aggregate snapshot counts are not per-day usage or a causal platform comparison.
- Use get_historical_board for the explicit frozen July cohort. Its 1,626 seeded and 16 recorded-real profiles explain its proof-of-concept role; they are not 1,642 current users. Keep original article cohorts separately dated.
- Returned p25/p50/p75/p95 are metric thresholds, not an individual's exact percentile. An exact empirical standing requires the complete eligible numeric population, explicit tie convention, missingness and a compatible period. For a supplied or personal unverified record, label it a hypothetical sample comparison, not a published board percentile. Do not interpolate a precise percentile from quartiles alone.

For reproducible table analysis in a host with calculation tools, validate finite nonnegative counts and calculate over a complete selected population. Missing values stay null. A four-pillar total requires I/O/W/R. Do not invent unsupported session, model, time-series or task-quality fields.

## Explain the operating structure

Read R/I : 1 : O/I as reuse : fresh input : generated output. Explain W separately through Construction W/R. Use canonical returned metrics and archetypes; do not classify historical rows with new rules. Show how denominator size and period length can change an apparent outlier. Identify supported patterns across the field, then explain why the specific counts support each finding. Avoid turning token volume or Yield into proof of intelligence, work quality or causal productivity.

## Papers and original articles

Read [methodology and articles](../sigrank-analyst/references/methodology-and-articles.md) for SignalAF sources. Open the actual requested paper/article when browsing is available; verify title, authors, date, source and the passage supporting a claim. Prefer the original paper, publisher or author-hosted manuscript. A citation in a search snippet is not enough. If retrieval is unavailable, say what was not checked and ask for the relevant excerpt rather than inventing findings.

For each research connection, separate the paper's actual result, its study population/method, and the proposed connection to the selected SignalAF data. Explain measurement differences: model benchmarks, token accounting, cache costs and human operating structure are different constructs. Cite the primary source beside the supported claim. Do not call an article peer reviewed, or treat a seeded cohort as empirical validation, without evidence. Contradictory findings and unknown applicability belong in the analysis when material.

## Deliver a useful finding

Lead with the strongest supported finding, the counts/ratio/statistic that explains it, and its named comparison population. Show a compact table or chart when it clarifies the distribution. Finish with a concrete next analysis that would test a live hypothesis, not a generic list of possibilities. Preserve source links and enough calculation detail to reproduce consequential claims.
