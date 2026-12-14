# Claude adaptation record

Prepared 2026-10-10 from the exact submitted OpenAI archive `signalaf-analyst-0.1.31-public-review.zip`, SHA256 c0ece8fc238a6ebc28591000326b9ccfff7c475265b8ab00893fa24a31f1f907. The source archive is unchanged. OpenAI 0.1.31 is in review according to the owner; no OpenAI submission was modified to prepare this package.

The Claude release starts its independent sequence at **0.1.0**. Internal name `signalaf-analyst` and visible identity **SigRank | SignalAF Analyst** are retained. The MCP key and HTTPS endpoint are the same anonymous Analyst connection. No website, database, scoring, MCP tool, or deployment change is included.

## Packaging changes

- Use `.claude-plugin/plugin.json`, with Claude’s supported display, icon, policy-link and metadata fields. Use root `.mcp.json` with `type: http`. Default component discovery loads the skills and connector once.
- Carry over the existing section-sign artwork and all three skills plus eight analyst references. Per-file hashes are in `review/source-provenance.json`.
- Adapt the welcome’s supported-host sentence; update the analyst’s endpoint reference to the isolated hostname.
- Replace Codex-only local identity lookup with explicit public-codename lookup. Remove the local identity script and its tests from the Claude package. Related reference sentences now describe the same boundary. No local usage analysis is introduced.
- Describe Claude surfaces in beta triage. The shared tool accepts ChatGPT, Codex, Website, Other; use **Other** for Claude and spell out chat/Cowork/Claude Code in the report’s summary or steps.
- Retain five positive and three negative cases, changing only the host-specific beta case and private-log prompt. Cases are plain review documentation, not a claim of completed Claude execution.
- Use the existing upstream MIT license. Replace OpenAI-specific roadmap/submission/history documents with this Claude README and handoff documentation; preserve runtime methodology and narrative in the skills.

There are no local MCP servers, measurement collectors, submission routes, hooks, agents, model settings, userConfig prompts, credentials, or app ownership bindings in this package. It changes no metric formula, archetype rule, board preference, or operator emphasis.


## 0.1.1 (2026-10-12)

- Four Degrees of Leverage now referenced at its stable URL https://signalaf.com/wiki/four-degrees (the homepage placement varies with site redesigns). No metric, rule or tool change.
- Added marketplace manifest and README install line; set `repository`.
- Claude host test results recorded in `review/claude-host-results.md`.


## 2.6.0 (2026-12-14)

- Removed the `contribution-exchange` skill and every Exchange reference from the manifest, marketplace, README, sources and listing notes. The directory's automated policy check refused 2.5.0; the Exchange skill was the only part that registered an agent key, posted data to signalaf.com, or pointed Claude to instructions served from signalaf.com. The Exchange is a separate product and belongs in its own listing.
- No change to the remaining five skills or `.mcp.json`.

## 2.5.0 (2026-12-05)

- Added the `contribution-exchange` skill, copied from https://signalaf.com/exchange/skill/SKILL.md, with the MCP endpoint listed beside the HTTP routes and the `authoritative_exchange_state_advanced: false` note scoped to MCP tool responses. Manifest and marketplace descriptions and README updated; version bumped in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
- The bundled `.mcp.json` is unchanged: the Exchange endpoint is referenced by the skill, not added as a second connector.

## 0.3.0 (2026-12-02)

- Added the `contribution-exchange` skill, copied from https://signalaf.com/exchange/skill/SKILL.md, with the MCP endpoint listed beside the HTTP routes and the `authoritative_exchange_state_advanced: false` note scoped to MCP tool responses. Manifest and marketplace descriptions and README updated; version bumped in `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json`.
- The bundled `.mcp.json` is unchanged: the Exchange endpoint is referenced by the skill, not added as a second connector.

## 0.2.0 (2026-11-24)

- Skills updated for Analyst server contract 1.2.0 (deployed 2026-11-24, sigrank-app PR #461): seven tools, adding `get_platform_stats` and `get_historical_board`. Live defaults are now claimed Total / All-time; leaderboard pagination follows `next_cursor`.
- Built by copying the OpenAI 0.2.0 five-skill package's `skills/` folder (uploaded to the OpenAI draft 2026-11-24T07:00Z) and then applying the Claude host changes. New: `token-research` and `personal-placement` skills; `field-benchmarks.md` and `july-reference-field.md` references.
- Claude host changes: Claude chat/Cowork/Claude Code surfaces; beta reports use `surface="Other"`; public-codename lookup only (no `scripts/resolve-local-profile.mjs`, no local identity or log reading); Four Degrees linked to signalaf.com/wiki/four-degrees. In `personal-placement`, the Codex local-collector path is replaced with user-run tools and pasted aggregate counts, so the plugin itself never reads local telemetry.
- Removed `review/mcp-tools-snapshot.json` (156 KB, 5-tool discovery capture from 0.1.x); it was stale and is not used by the plugin.

## 0.1.2 (2026-10-14)

- Publisher name changed from "SignalAF" to "SigRank SignalAF Analyst" in `plugin.json` and `marketplace.json` (the directory's name check flagged "SignalAF" as close to an unrelated listing).
- Removed `documentationUrl`, `supportUrl` and `termsOfServiceUrl` from `plugin.json`; the directory's validator reported them as fields it doesn't read. Those links are entered in the directory submission form instead. `privacyPolicyUrl` and `displayName` are kept because the directory reads them for the listing. No skill, connector or metric change.
