# Validation status — 2026-10-10

> **0.2.0 (2026-11-24):** `claude plugin validate` passes with nothing to report. The 0.1.x results below are historical. Claude host behavior checks for the seven-tool skills are pending.

Package checks passed: source archive unchanged, source/artwork hashes match, three skill frontmatters, eight reference guides, internal Markdown links, JSON parsing, safe archive layout and file limits. Five positive and three negative review cases are included.

Live anonymous MCP checks passed: initialize, discovery of exactly five no-auth tools with titles, full all/total/100 board read, public operator read, comparison and field statistics. These were direct requests to the declared endpoint; they do not establish Claude model routing or skill behavior. No support report was sent.

**2.6.0 (2026-12-14):** Claude Code **2.1.346** `claude plugin validate --profile directory .` reports **Validation passed** with nothing to report; five skills, one host (analyst.signalaf.com). This command does not run the directory's safety scan or policy review.

**2.5.0:** refused by the directory's automated policy check; superseded by 2.6.0.

**0.2.5:** Claude Code **2.1.337** `claude plugin validate --profile directory .` reports **Validation passed** with one warning, `ICON_MISSING`. That is expected: both PNG assets were removed for the directory image scan, so the manifest has no `icon` field. The `privacyPolicyUrl` is retained. The earlier 2.1.199 run (five warnings about directory-only fields) is historical. Directory portal validation is pending.

Detailed results and four read-call arguments are in `review/validation-results.json`. Initializer/discovery calls are also recorded by their check results. This is not an exhaustive host call log.

Remaining before a public submission: run the Claude behavior test pass, test approved support delivery if attesting execution of every tool, publish the package to its actual GitHub source, validate that commit in the portal, and complete the owner’s data-handling/compliance steps. Name/slug availability and the portal’s interpretation of the support tool’s non-destructive write annotations are unverified. A host or portal result must drive any follow-up server change; the shared server was not modified.

No legal acknowledgements, review submission, or publication occurred. OpenAI review status is owner-reported In review. Passing these package and HTTP checks does not imply Anthropic approval.
