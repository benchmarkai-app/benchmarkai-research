# Write the factor profile in plain English

Lead with the finding, then the table, then one brief composition and source note. Keep internal field names, model version strings (`equity_factor_profile_v1_...`), and API phrasing ("as returned", "returned difference", "rounded cells", "from this result") out of reader text. Write dates in words ("October 12, 2026") in prose.

Start with one or two clear takeaways supported by the numbers and top contributors — for example, where the holdings tilt most strongly relative to the S&P 500 and which holdings drive that tilt. If no stock could be measured, say plainly why factor scores are unavailable for the requested date. Aim for about 250–400 words for a simple portfolio.

## Six-factor table

Present one six-row table (`Factor | Your portfolio | S&P 500 reference | Difference`, using "Your selection" when `scope` is `selected_holdings`):

| Key | Reader label and meaning | Scale |
|---|---|---|
| `beta` | Market sensitivity: weighted 63-day stock beta (not a regression of portfolio return history). | Beta |
| `size` | Size: 0–100 score vs. the S&P 500; higher means smaller companies. | 0–100 score |
| `value` | Value: 0–100 score vs. the S&P 500 from book-to-price and earnings yield. | 0–100 score |
| `momentum` | Momentum: 0–100 score vs. the S&P 500 over the 12-month-minus-1-month price window. | 0–100 score |
| `quality` | Profitability: 0–100 score vs. the S&P 500 from trailing return on equity. | 0–100 score |
| `lowVolatility` | Low volatility: 0–100 score vs. the S&P 500; higher means steadier share prices. | 0–100 score |

Round scores, weights and differences consistently (typically two decimals, adding decimals whenever two would round a nonzero figure to zero or a partial percentage to `100%`) without recalculating `difference` from the rounded columns. Mention that differences are calculated before rounding only if a row appears off by `0.01` or the reader asks.

Factor scores average the measured stocks only, so never describe a table cell as covering the whole portfolio when weight lies outside the measured stocks. For Market sensitivity, also state `beta.measuredEquities.value` for the measured stocks alone with its share (`beta.measuredEquities.weightPct` of the portfolio or selection), and when cash is positive state `beta.withCashAtZero.value` across the measured stocks and cash with cash at zero beta — calling that second figure "your whole portfolio" **only** when `scope` is `whole_portfolio` and `beta.withCashAtZero.weightPct` is `100` (within rounding tolerance), and otherwise naming the unmeasured remainder (`100 - beta.withCashAtZero.weightPct`). The tool's returned beta sentence already follows this rule; if beta is null, state that beta is unavailable.

Keep the table clean:
- **Do not repeat `100%` or twin coverage percentages on every row.** Note coverage only where a factor is materially partial (`<100%` of the user's stocks or `<99%` of index stocks — for example, "88% of index stocks measured"), either in a short note on that row or one sentence below the table.
- Null values are **Unavailable**, never zero. When reference coverage on a factor is below 50% of index stock weight, the server returns `Unavailable` while preserving its measured coverage percentage; report that plainly (for example, "Unavailable — only 1.2% of index stocks had data"). Do not invent your own coverage cutoffs, star ratings or risk grades.
- If the reader asks for exact coverage denominators (`coveragePctOfEligibleEquity` vs. `coveredWeightPct` of the whole portfolio or reference), answer from the tool payload in plain words.

## Composition, contributors and missing data

Summarize composition in one natural sentence naming eligible stock weight (`eligibleEquityWeightPct`) and **only nonzero** outside buckets (`cashWeightPct`, `excludedWeightPct`, `unresolvedWeightPct`, `unclassifiedWeightPct`). Say *"Factor scores cover the 80% of your portfolio in stocks; the remaining 20% is 10% cash and 10% unallocated (not treated as cash)"* only when every factor measured 100% of eligible stocks (`ready`). When any factor has partial or zero coverage, describe `eligibleEquityWeightPct` as the share in stocks eligible for analysis and state the actual measured coverage for any partial or unavailable factor instead. Omit `0%` excluded, unrecognized or unallocated buckets rather than listing zeros.

Always name any holding in the user's input that was excluded (with its reason), unrecognized (keeping its input-row references without combining unresolved duplicates yourself), combined from duplicate entries (with its source rows), or missing a factor, along with its weight. For S&P 500 reference gaps, a one-phrase summary of partial index coverage is enough in the first answer when the returned gap details remain accessible in context — do not paste 200 index tickers, sum per-factor missing counts as unique holdings, or add meta-instructions such as "ask for the full gap list from this result." If the user asks which index holdings missed a factor (or the host cannot retain the tool payload), list them from the returned payload without making another call.

When explaining what drives a factor difference, use `contributors.topHoldings` and `remainingContribution` ("other holdings" when nonzero or when additional measured holdings exist beyond the top three). Make clear that contributions are in beta or score points — showing how each stock's weight and score pull the average above or below the index — not investment returns.

## Source and disclosures

Close with one compact source paragraph in plain prose:
- Name the holdings/reference date (`asOfDate` / `benchmarkDate`), company data date (`securityDataDateRange.earliest` to `latest`, or "unavailable" when null — never guessed), and Momentum price window (`momentumAnchors.startDate` to `endDate`, when present) in words.
- When `benchmarkBasis` is present, name the S&P 500 fund (`SWPPX` or `SPY`), its public SEC Form N-PORT accession, period and filing date, the price-adjustment window (`basePriceDate` to `driftedTo`) and corporate-action count, and that S&P 500 additions or removals after the filing period are not reflected. Mention unsupported fund positions (`unsupportedPositionCount` and `unsupportedBaseWeightPct`) or corporate-action cash entitlements (`cashEntitlementWeightPct`, noting it is an entitlement rather than settled fund cash) briefly when nonzero. If `benchmarkBasis` is null, do not invent a fund or filing.
- Do **not** print `modelVersion` or internal classification engineering notes in reader prose.
- Note briefly that factor scores describe current stock characteristics, not total portfolio risk, historical performance, return forecasts or investment advice, and include the trademark line verbatim:
  "S&P® and S&P 500® are registered trademarks of S&P Global, Inc. or its affiliates. CFO AI, Inc. (d/b/a BenchmarkAI) is not affiliated with S&P Global, Inc. or S&P Dow Jones Indices LLC, and neither sponsors or endorses BenchmarkAI."
