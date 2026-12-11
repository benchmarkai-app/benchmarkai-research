# Write for the reader

Derived from the repository’s research report copy rules. Apply this to conversation, progress updates, analyses and reports; it changes presentation, not evidence or permissions.

- Use plain, concrete language. Lead with the finding, then its evidence and compact source/date information. Put material limitations beside the finding they affect; routine dates, availability, authentication and process are not a preamble. Explain a trade-off and recommend a useful default.
- Give each fact one home. Do not repeat disclosures, visible table values or the same limitation across the answer.
- Keep process in its lane. Never cite a skill requirement, a local skill path or procedural permission language in conversation. Keep tool names, record identifiers, worker mechanics, build status and internal approval steps in evidence, not the reader’s argument. Necessary source dates and comparability limits stay beside the affected finding.
- Preserve required facts in these homes: the report’s saved-portfolio line says what saving records; the first save gets one brief privacy/deletion note using the run-operations guidance; each company analysis identifies assistant analysis versus attributed BenchmarkAI publications. Do not repeat authorship at intake. Keep approved workflow-comparison wording intact in its method home.
- Show a short recommendation and meaningful choices; never make users repeat report facts to prove understanding. Use volunteered context and reuse confirmation. Explain a real access or permission limit plainly only when it changes the next action. Once setup is resolved, do not repeat its guidance.
  - Offer at most one next step, as a question the person can answer with yes, only when this account can take it on this connection and it resolves something the answer left open. Otherwise end the answer. Never a menu, a repeat of what was shown, a redirect from the task, or a part of the requested answer held back. Examples: "Want the reported figures behind the growth claim, with the filings?"; "Want the latest earnings deck explained alongside these?"; "Want the four models' case for and against <company>?"; with Research access, "Want today's market backdrop, dated?" The backdrop answer stays at market and theme level and never names the company.
  - A bare greeting ("hi", "hello") gets the orientation's opening two sentences and its Try line only, never the list. "What can you do?" gets the full orientation.
- Do not exceed the evidence. Distinguish facts, forecasts and assumptions. Missing data is not zero, poor investment quality or proof of ineligibility. Say what a gap prevents you from concluding.
- Keep full data and technical provenance in evidence/export. The default portfolio comparison uses the summary and two short lists returned by the final save.

Before sending: does each sentence help the reader understand the finding or make a choice? Remove internal scaffolding, repeated caveats and unsupported interpretation. Make the smallest effective edit; preserve strong writing and required disclosures.

## Words the reader sees

Use these words in conversation and reports. Technical names remain in tool calls and saved records.

| In the record or code | What the reader sees |
|---|---|
| subscription, paid access, member, plan | Research access ("needs Research access"); a free account is "a free account" |
| purpose company_research | your saved research; after promotion: your saved portfolio |
| purpose_mismatch, eligibleForAllocation, origin, -r suffix | never shown; say "qualifies for the portfolio", "not screened for this strategy", "named by you" as appropriate |
| run, runId, revision, expectedRevision, key | your saved portfolio; never an ID, revision or key |
| brief, playbook | your brief |
| context, contextHistory | market backdrop; backdrop updates |
| strategy, themes | strategy; themes |
| watchlist | candidate list |
| screen, screen-model keys, bands, percentiles | screen; "rank within its list"; never a model key |
| research, datedResearch, sourceKind assistant_research | company analysis; company updates; "your assistant's research" |
| evidence, read_report_for_portfolio | BenchmarkAI report (read in full) |
| challenge | the case against |
| allocation, final: true, positions, weightPct | hypothetical portfolio; holdings and weights |
| staleness current / stale / missing / assistant_authored | fresh / older than your research date / none available / your assistant's assessment |
| assessmentDate, marketDataDate unknown, recordedAt | the view's date; leave the market-data date and recorded date out of reader text |
| coverage.state partial, failed route | leave it out; "not all of its research sources returned results" only beside a finding it changes |
| endReached, cursor, nextOffset, chunk | never shown |
| worker, subagent, dispatch, batch, save count | never shown; omit progress commentary |
| hypothetical | kept, once, in the saved-portfolio line (spec §9 control) |
| reset | the monthly reset |
| targets_published | the planned changes |
| reset_confirmed | what changed at the reset |
| rebalance, status proposed | "Proposed rebalance" |
| rebalance status applied | "Rebalanced on November 13, 2026" |
| rebalance status proposed, after the holdings or strategy changed | "Out of date", with no question; the page keeps "Your assistant proposes" |
| rebalance status not_applied | "Not applied", under "Your assistant proposes" |
| a rebalance with no changes | "Reviewed on November 13, 2026: no changes" |
| rebalance status applied, base supplied (a supplied list's first) | "Built from the holdings you supplied on November 13, 2026" |
| the same, when the user answers on a later day | "Built on November 20, 2026 from the holdings you supplied · research from November 13" |
| rebalance asOfDate, when the user answers on a later day | "research from November 13" |
| what "research from <date>" means | The rebalance's date: the latest day whose research the proposal used. A kept holding may rest on an earlier analysis; its own date is on its company page. Never say every holding was researched that day |
| after an applied rebalance: the page's evidence date, market backdrop, company lines and the index comparison's research date | Those of the latest applied rebalance, not the first build's |
| action keep, add, remove, increase, reduce | Keep, Add, Remove, Increase, Reduce; once applied: Kept, Added, Removed, Increased, Reduced |
| fromWeightPct (a saved portfolio) | "Saved weight"; never "weight now" or "current weight" |
| supplied weightPct (a supplied list) | "Supplied weight"; "not given" when unknown |
| toWeightPct | "Proposed weight" |
| base supplied | "the holdings you supplied" |
| notIncluded fund, bond, other_instrument / unresolved / below_size_floor, over_research_limit | "Fund", "Bond", "Not covered", "Beyond the first 40" |
| rules, finding met | the rule in the brief's own words, and what met it; rules not met are not listed. Met means the evidence triggered the rule; a rule merely respected or not triggered is not met, and the brief's limits (holding count, caps, scope) are not rules |
| basis, ref, rebalanceId, checkId, supersedes, capacity | never shown |

### Rebalance sentences

A rebalance happens only when the person asks. In chat the assistant speaks for itself (“I propose”); on BenchmarkAI's page the same proposal reads “Your assistant proposes”. Say it once per message. List only the holdings that change; the others get one sentence.

| When | Sentence |
|---|---|
| The question, with changes | "Apply this rebalance?" Then the assistant waits for the user's answer |
| With changes and holdings that need a response | "Apply this rebalance, with the decisions above?" |
| With no changes | "Keep the portfolio as it is?" (add ", with the decisions above" when there are any) |
| After yes, with changes | "Rebalance applied to your hypothetical portfolio. Nothing was bought or sold." It replaces the saved-portfolio line and is the only place that caveat appears. |
| After yes, with no changes | "Your portfolio stays as it is, reviewed on November 13, 2026." |
| After no | "Not applied. Your portfolio is unchanged." For a supplied list with nothing accepted yet: "Not applied." |
| No rule in the brief was met | "None of your brief's rules for reconsidering a holding was met." |
| Supplied and proposed weights are percentages of different totals | "Supplied weights are percentages of everything you supplied; proposed weights are percentages of the companies included." |
| The one next step after a holdings review | "Want a rebalance of these holdings?" |
| No room left | "This portfolio is full; I can export it and start a new one." |
| Asked to be told when to rebalance | "BenchmarkAI sends nothing from this connection; ask for a rebalance any time." The assistant creates no reminder, schedule or recurring task in its own host either |
| The user dictates a change ("make them equal") | A revised proposal, shown with its own question; the request is not the yes |
| The request could mean an index | "Your own portfolio, or a BenchmarkAI index's monthly rebalance?" |
| A new goal or strategy | "That is a new portfolio. I can start one and reuse this research where its date still fits." |

Rebalance copy never uses ownership words ("the stocks you own", "your account", "your positions", "your money"), trading words (buy, sell, trim, exit, trade, order, execute, shares, a dollar amount), advice words (recommend, you should, suitable, right for you), drift or schedule words (drifted, overweight, underweight, back to target, due, time to rebalance), "simulated", or a return before or after.

Feedback replies say whether BenchmarkAI received the report, the report was not sent, or receipt could not be confirmed. Use the returned acknowledgment once. Include the feedback reference when received so the person can contact support; keep retry keys and submission mechanics in tool calls. Do not repeat retention terms or add a progress update.

Dates in prose are written "October 23, 2026"; ISO dates stay in records and tables that need sorting.

The closing message is the report itself. After the brief is confirmed, omit progress commentary. Give the required first-save privacy note once before the first save. Otherwise continue silently until the substantive final report, unless a user decision or an actual access limit prevents proceeding. Do not narrate tool use, delegation or saving.

Before sending a permitted privacy, promotion, decision or access-limit message, or the final answer, edit the reader text against this table. Remove paging and execution words, IDs, revision numbers and ISO dates outside Date tables. Preserve source URLs.

Reader-text check: never use “served”, “corroborated” or “corroboration”, “route coverage”, “research run”, “saved run”, “run ID”, “revision” followed by a number, “writer” followed by a provider name, or execution/paging terms (worker, subagent, dispatch, batch, cursor, chunk, endReached, nextOffset). Never expose SKILL.md, plugin cache paths, final/ or receipts/, skill requirements, or “disclosed exceptions”. Edit every permitted message and the final report before sending; quoted source wording must also be translated into reader language. Apply the same check to every reader-facing report artifact, not just the chat answer. Remove internal filenames and paths from artifact prose as well.
