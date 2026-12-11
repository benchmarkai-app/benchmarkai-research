# Rebalance operations

Use these mechanics alongside the rebalance skill. Retries, revisions, saved reads, research saves and backdrop saves follow [run operations](../../guided-research/references/run-operations.md). Server refusals and returned limits are authoritative. Results from `read_saved_portfolio` (first page) and from a rebalance comparison carry a `method` field with the same rules for hosts that have no skills; keep it out of conversation.

## Room

The first page of `read_saved_portfolio` returns `rebalanceBlocked: "strategy_changed_since_allocation"` when the strategy changed after the latest final allocation (no rebalance can be saved, so do no research), and `capacity {rebalances, comparisons, allocations, datedCompanyUpdates, backdropUpdates}`: what remains of each store on this portfolio (12 rebalance records, 12 comparisons, 16 allocations, 100 dated company updates, 52 backdrop updates). Superseded and declined proposals count. Read it before any research. Every limit fails closed with its named refusal and nothing saved is dropped to make room; the reader sentence is “This portfolio is full; I can export it and start a new one.”

## The proposal

`save_portfolio_progress` with `{runId, expectedRevision, key, edit:{kind:"rebalance", value}}`:

```json
{"asOfDate":"2026-11-13","summary":"…","rules":[{"rule":"…","finding":"met","note":"…"}],
 "changes":[{"ticker":"AAA","action":"remove","reason":"…","basis":[{"kind":"company_update","ref":"aaa-update-2026-11-13"}]}],
 "positions":[{"ticker":"BBB","weightPct":4.166666666666667,"rationale":"…","risk":"…","evidenceKeys":["bbb-update-2026-11-13"]},
              {"ticker":"CCC","weightPct":4.166666666666667}],
 "cashWeightPct":0,"supplied":null,"supersedes":null}
```

- `asOfDate`: a closed trading day, no later than the latest closed session. From a saved portfolio it is later than the date of the allocation it starts from and later than the latest accepted rebalance date (`rebalance_date_must_follow_allocation`). From a supplied list it is the portfolio's own date, the brief's (`rebalance_date_must_be_portfolio_date`).
- `summary` at most 2,000 characters. `rules` at most 8: `rule` (copied from the brief's `reviewRules` in its own words, at most 200; any other text is refused as `rule_not_in_brief`), `finding` `met|not_met|not_assessable`, `note` (at most 400).
- `positions`: the full proposed list, at most 40, zero cash, one listing per issuer, weights totalling exactly 100; with equal weights each is 100 divided by the count, unrounded. Every proposed company must be admitted by the current strategy's screen; an added company that is not is refused (`unsupported_addition`).
  - From a saved portfolio, a kept holding may be sent as ticker and weight only and inherits its saved rationale, risk and evidence; if you send `evidenceKeys` for it, they must be some of the keys it already carries, never a new one (`incomplete_evidence`).
  - An Add or an Increase carries all fields and exactly one evidence key: a company analysis for that company dated the rebalance date, saved under the current strategy (`dated_research_required`). For an Increase it replaces the carried keys.
  - From a supplied list, a supplied company may be sent as ticker and weight only and inherits from its latest analysis dated the portfolio's date: that analysis's key, and its fit and risk as rationale and risk, cut to 400 characters. If you send keys, it inherits from the one dated that date. Send your own text to replace either. With no such analysis it is refused (`dated_research_required`). A company you add carries all fields.
  - An added company with no rationale or risk is refused (`position_text_required`).
  - With an equal-weight brief a saved portfolio takes only Add, Remove or Keep: the unequal weights an Increase or Reduce needs are refused (`equal_weights_required`).
  - At most 4 evidence keys per position (`allocation_evidence_limit:4`); rationale and risk at most 400 characters each.
- `changes`: at most 80, one per company. `action` is `keep|add|remove|increase|reduce` and must match the arithmetic (`action_mismatch`). Every added or removed company, and every company whose comparable weight differs, needs an entry (`change_missing`), except a kept holding whose equal weight moved only because the count changed. `reason` at most 400 characters, required for every action but Keep (`reason_required`). Remove and Reduce need at least one basis (`unknown_basis`); give an Add or an Increase its `company_update` basis too.
- `basis`: at most 3 per change, `{kind, ref}`. The server checks that the named record exists on this portfolio, never whether the reason is good (`unknown_basis`):
  - `company_update`: `ref` is the key of an analysis of that company dated on or before the rebalance date.
  - `published_rating`: `ref` is a `reportKey` you read for that company with `read_report_for_portfolio`, or one named in `against` on the portfolio's latest comparison or on the comparison of the proposal this one replaces.
  - `backdrop`: `ref` is the rebalance date (or null); a saved portfolio needs a backdrop update saved for exactly that date. For a supplied list it is the portfolio's own backdrop.
  - `brief_rule`: `ref` is null (the brief's rules) or the exact `rule` text from this proposal's `rules`.
- `supplied` (a supplied list only; null otherwise): `{sourceAsOf (ISO date or null), sourceKind (agent_supplied|pasted|file|screenshot|saved_research), weightDenominator (whole_portfolio|supplied_positions|equity_only|unknown), positions:[{ticker, weightPct|null}], notIncluded:[{name, reason}], notIncludedCount?}`. `positions` are the included companies as supplied, at most 40, with each weight exactly as given or null. `notIncluded` at most 60 names of at most 120 characters, `reason` `fund|bond|other_instrument|unresolved|below_size_floor|over_research_limit`; `notIncludedCount` is the true count when more were left out. No names of accounts, values or quantities.
- Weights are compared only when they are comparable: always from a saved portfolio; from a supplied list only when nothing was left out, every supplied weight is known and they total 100. Otherwise a retained company's action is Keep whatever the two numbers are, and an Increase or Reduce is refused (`action_mismatch`).
- `supersedes`: null, or the `rebalanceId` of the open proposal this one replaces. A second proposal while one is open is refused (`rebalance_open`); naming one that is not open is refused (`rebalance_not_open`).
- The result carries `rebalance {rebalanceId, status:"proposed", counts {kept, added, removed, increased, reduced}}`. The server fills each change's weights before and after; you never send them.

A refused proposal saves nothing. The refusal names the field or the company; fix that and save again with a new key.

## The comparison

`check_portfolio_against_models` with `{runId, expectedRevision, key, hostProvider, rebalanceId}` (send `hostProvider` every time: `unknown` only when you do not know) compares the proposal's holdings, on the rebalance date as the evidence date, and links the comparison to the proposal. Never pass `supersedes` with `rebalanceId` (`invalid_supersedes`). Each proposal is compared once (`rebalance_already_compared`), and only while it is open (`rebalance_not_open`, `rebalance_already_decided`); a revised proposal gets its own comparison. It becomes the portfolio's comparison only when the proposal is applied. Rows, counts and `against` read as in run operations.

## The answer

`save_portfolio_progress` with `edit:{kind:"rebalance_decision", value}`:

```json
{"rebalanceId":"…","checkId":"…","apply":true,"userConfirmed":true,
 "decisions":[{"ticker":"CCC","decision":"keep","outcome":"kept","confirmedByUser":true,"reason":"…"}],
 "finalize":true}
```

- Apply: `userConfirmed` true (the user's yes to this proposal and this comparison), `checkId` the proposal's comparison (`check_mismatch` otherwise), `finalize` true, and a confirmed Keep for every holding with `responseRequired` (`decisions_incomplete`). A `change` decision is refused (`change_pending`): a change belongs in a revised proposal. One write appends the proposed holdings as a new final allocation carrying the rebalance date (none for a saved portfolio's review with no changes), binds and finalizes the comparison, and marks the rebalance applied. The result carries the index comparison summary, as any final allocation save does.
- No comparison could be made: `checkId` null, `finalize` false, `decisions` []. Open only to a proposal that appends an allocation and has no linked comparison (`check_required` otherwise). The portfolio then reads not finalized; finalize later with an ordinary comparison and `check_decisions`.
- Decline: `apply` false, `userConfirmed` true, `finalize` false, `decisions` [] (`invalid_decline` otherwise). Nothing the user accepted changes.
- Refusals: `user_confirmation_required`, `rebalance_already_decided` (the user answered it, applied or not; a lost response is retried with the original key and content), `rebalance_not_open` (a newer proposal replaced it and the user never answered it; use the open proposal's `rebalanceId`), `rebalance_out_of_date at edit.value.rebalanceId` (a newer final allocation exists or the strategy changed; the proposal cannot be applied; on a comparison it names `rebalanceId`), `rebalance_date_must_follow_allocation`, `allocation_revision_limit:16`, `unknown_rebalance`. An exact retry (same key and content) returns the saved receipt and writes nothing more.

## Reading it back

`show_portfolio_run` summary carries `rebalance {line, ask, merged}`: the run view's one line and, while a proposal is open, its one prompt. View `rebalance` returns the latest rebalance as the reader sees it: the line, the research and backdrop dates, the changes with reasons, the sentence for the other holdings, the met rules, what was not included and the linked comparison. It carries no identifiers: take `rebalanceId` and `checkId` from `openRebalance` on the first page of `read_saved_portfolio`, present while a proposal is open (`checkId` null until it is compared). The full records are in the `rebalances` it returns beside `checks`. Export includes every rebalance; deletion removes them with the portfolio.
