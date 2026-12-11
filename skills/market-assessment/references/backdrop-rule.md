# Backdrop rule

## Selection: which reports to retrieve

Use the research date, not the host's clock, for a dated exercise. Initial portfolio construction uses the saved `brief.playbook.asOfDate`; a later Apply request uses the user's requested update date. A Friday brief confirmed on Sunday still selects Friday's daily plus weeklies. Follow production's loader. First read the latest completed monthly assessment. If its assessment date is at most seven calendar days before the research date, use it alone; otherwise use the daily/weekly selection below. Do not substitute month-to-date for a completed month.

- Tuesday–Friday: latest daily within the last five calendar dates, plus the two most recent weeklies searched over the last four week-ends.
- Monday and weekends: two weeklies, no daily.

`read_market_backdrop` returns one report per call. For weeklies, start with the most recent Sunday on or before the research date, then step back seven calendar days per request. Use calendar week-ends, not the last trading Friday: Monday 2026-10-19 starts with Sunday 2026-10-18, then 2026-10-11. Stop after two distinct reports or four searched week-ends; an unavailable result is not a report. Deduplicate by assessment identity/date because a request can return an older report. For daily selection inspect the served date against the five-calendar-date window. Retain cadence, requested date and writer with each continuation until `endReached`. No selected report may be used before all its pages and sources have been read. `coverage.state` describes the pipeline's route coverage (stored row status), not reading completeness or corroboration. Keep failed routes, partial coverage and other disclosed limitations in the saved summary. Name one to the reader only beside a finding it changes.

`search_limit` means the bounded search could not establish the result; do not call it missing or enter Author mode. Only exhausted absence of usable assessments establishes the gap. An older synthesis edition is a distinct published source: use it only when it is the most recent usable context, read its relied-on topics and supporting reports completely, and retain its dates and gaps.

## Freshness: what the dates establish

Selection is not freshness. Daily assessment recency is judged from `assessmentDate`: stale beyond five trading days before the research date. Weekly is stale beyond ten trading days after its stored window end. Monthly is stale beyond 35 calendar days after its stored window end. Use the US market trading calendar, including holidays; calendar weekdays are not a substitute. An unknown assessment date or required window end cannot establish current recency.

The backdrop is current when the newest cadence used is current. `marketDataDate` is currently `unknown` on all cadences: never label that underlying data current or infer its date from a window or record time, and do not mention it to the reader. `staleness: current` describes assessment recency only. Monday with current weeklies is not stale because there is no daily.

Before the strategy memo and at the start of an Apply answer, use one of these fixed lines, adapting only the named cadences and dates to the reports actually read. A Read answer gives its finding first and this line second. Dates use words (include the year where needed). Do not add the market-data date, requested date, recorded date or source coverage to the line.

- Monthly: “Market backdrop: BenchmarkAI's monthly view for <Month>.”
- Current: “Market backdrop: BenchmarkAI's daily view for <Month D> and weekly views for the weeks ending <Month D> and <Month D>.”
- Monday or weekend: “Market backdrop: BenchmarkAI's weekly views for the weeks ending <Month D> and <Month D>.” Monday has no daily under the selection rule, not because Monday is a weekend.
- Stale: “Market backdrop: BenchmarkAI's latest views are older than your research date: <cadence> for <dates>.”
- None: “Market backdrop: BenchmarkAI has no usable view for the period searched.”

For stale or missing context start directly with that fixed sentence, without an introduction repeating it. Later refer to “the backdrop”. Missing optional backdrop fields on an old portfolio mean “This portfolio was built without a saved market backdrop.” In conversation translate the saved contrary-reading sentinel as “The view offers no reading against this theme.”
