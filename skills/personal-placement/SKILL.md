---
name: personal-placement
description: Help a user obtain their own aggregate AI token telemetry, interpret their operating ratio and compare it with a matching SignalAF field to explain a private hypothetical board position without automatically publishing.
---

# Your telemetry and possible board placement

Use when someone asks to measure or inspect their own token use, understand their operating pattern, or find where they would fit on SignalAF. The result is a private analysis unless they separately request publication through the measurement system. Do not claim this skill adds a collector or an authenticated personal-usage API to Claude.

## Choose an actual source

First determine platform, desired period and whether an existing public profile or measured export is available. If the user has a public SignalAF codename or profile URL, fetch it with get_operator if that answers the request. This Claude package has no local identity resolver.

In Claude chat, Cowork and Claude Code, explain that the plugin cannot directly inspect a device, other conversations, Claude memory or account-wide usage. Guide the user to their provider's usage export or existing Tokenpull aggregate output. Request only the relevant aggregate counts and coverage metadata; do not request full session logs, prompts, transcripts, private account details or identity files. A screenshot/export must be inspected for unrelated private fields before using it.

In Claude Code, the plugin does not run a collector or read local logs, identity files or keys. If the user already runs Tokenpull or another documented local tool, they can run it themselves and paste the aggregate counts. Do not guess an executable, search a home directory, add software, enroll, sign, upload, or publish as an incidental step. The isolated Analyst MCP is never a telemetry-upload destination.

## Validate before comparing

Follow [manual preview](../sigrank-analyst/references/manual-preview.md) for I/O/W/R semantics and formulas. Establish fresh input I, generated output O, cache-write W and cache-read R, along with provider, date bounds, completeness and measurement origin. Resolve cached-inclusive input and cumulative usage semantics before summing; do not subtract or map fields by guesswork. Keep missing pillars null, distinct from recorded zero. Reject negative/nonfinite counts. Record user-supplied counts as unverified; retain any real collector provenance without inventing verification.

For positive I, Leverage=R/I, Velocity=O/I and Yield=R*O/I^2 when required pillars exist. Construction=W/R requires positive R and observed W. Show the operating ratio R/I : 1 : O/I, then explain what W adds separately. Do not invent a class/archetype from partial data or calculate a metric across an invalid denominator. Prefer existing deterministic calculations and canonical returned classifiers; do not silently change eligibility rules.

## Compare with the matching field

Read [field benchmarks](../sigrank-analyst/references/field-benchmarks.md). Fetch a live field with the user's requested period/platform and explicit view; the ordinary default is all-time claimed Total. Get matching field statistics and all leaderboard pages required for a placement statement. Check actual period bounds and date coverage, not only a window label. If durations differ, explain a structural snapshot contrast rather than claiming equal-duration usage performance.

Show the user's raw counts, supported metrics and operating ratio beside matching medians, ranges and a small number of informative peer examples. Explain the specific drivers of where they fit: reuse, generation, cache construction, scale and denominator sensitivity. Distinguish each metric's sample size and scope. Do not sell a high Yield as proof of better work.

A published rank exists only for a returned published profile. For a new private preview, give a hypothetical insertion only when the full matching eligible ordering, missing-value treatment and canonical eligibility are established. State the as-of dataset, sample size and tie convention (competition rank: 1 + number strictly above, equal values share placement). Numeric insertion alone does not establish eligibility. If any missing/withheld Yield could affect ordering, the field changed while paging, or canonical eligibility is unknown, withhold a full-board position and show the supported side-by-side comparison instead. Do not call quartile interpolation an exact percentile. An empirical sample percentile must disclose its formula/ties and remains hypothetical for a private record.

The July reference field is an optional separately labeled proof-of-concept comparison through get_historical_board. Never combine it with live operators or present it as current production placement.

## Close the loop

Return: source and period; observed/missing pillars; operating ratio and supported metrics; matching-field comparison; hypothetical placement if justified; and how/why the counts produce the pattern. A user can stop here without enrollment. If they ask to publish, explain the separate measured submission workflow and required data transmission before taking that action; this skill neither grants blanket upload consent nor exposes a submission tool. Never silently post the user's telemetry or invoke report_beta_bug as a measurement path.
