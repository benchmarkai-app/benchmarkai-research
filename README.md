# BenchmarkAI Research

See how four AI models’ stock picks shape [BenchmarkAI’s five US indexes](https://www.benchmarkai.app/indexes). Every month, ChatGPT, Claude, Gemini and Grok update 160 hypothetical portfolios and explain their choices before the results are known.

[Connect your assistant](https://www.benchmarkai.app/agents/plugin/docs) with a BenchmarkAI account. Personal use is free.

## Start with the latest rebalance

> Which stocks did the models add or reduce most at the latest BenchmarkAI Large Cap rebalance? How many of the 40 portfolios held each stock before and after? What reasons did the models give?

At the [November 30, 2026 Large Cap rebalance](https://www.benchmarkai.app/indexes/large-cap), the number of portfolios holding ResMed rose from 2 to 16. For Progressive, it fell from 26 to 10.

## Explore the research

- **Compare four views of a stock.** See where the models agree and disagree on AMD. Read the case for and against the stock and open the dated reports behind each rating.
- **Check company results.** Trace Microsoft’s reported revenue to its SEC filing or find the pages in its earnings presentation that explain the change.
- **Follow the indexes.** See what each index holds, how it performed against its benchmark and which stocks contributed most to the monthly return.
- **Review your holdings.** Share tickers and portfolio weights, including cash. Compare your holdings with the research and check factors such as value and momentum against the S&P 500.
- **Build a hypothetical portfolio.** Compare it with a BenchmarkAI index and review proposed changes before rebalancing.
- **Follow the market.** Read the daily market summary, compare monthly reports and explore published studies.

With your approval, your assistant can save and delete hypothetical portfolios and holdings reviews in your BenchmarkAI account.

## Connect

Follow the [setup guide for your assistant](https://www.benchmarkai.app/agents/plugin/docs). If it asks for the MCP server URL, use `https://www.benchmarkai.app/api/mcp`.

- **Claude web**: Add [BenchmarkAI Research](https://claude.ai/directory/benchmarkai-research) from the connector directory and sign in.
- **Claude Code**: Run `claude mcp add --transport http benchmarkai-research https://www.benchmarkai.app/api/mcp`, then open `/mcp` to sign in.
- **ChatGPT (web)**: Add BenchmarkAI Research as a custom connection and sign in. After an update, go to Settings → Plugins → BenchmarkAI Research → Refresh tools.
- **ChatGPT (desktop)**: Use the connection you added on the web or the local configuration shared with the Codex CLI.
- **Gemini**: Add BenchmarkAI as a custom app under Settings → Personal Intelligence → Connected Apps on the web. The connection carries over to the mobile app.
- **Gemini CLI**: Run `gemini extensions install https://github.com/benchmarkai-app/benchmarkai-research` and sign in.
- **Google Antigravity**: Install this plugin or add the connection under Customizations → MCP Servers, then sign in.

## For firms

Use a Work seat to read the research at your firm. Sign in through your firm even if you already have a personal account.

- **Fund sponsors and platforms** can [review index licensing](https://www.benchmarkai.app/indexes/licensing) for an ETF, another tracking product or a benchmark.
- **Data teams** can [inspect the sample files](https://www.benchmarkai.app/firms/sample-pack) and [request a 30-day evaluation](https://www.benchmarkai.app/firms/contact?intent=data) to test the data in their own systems.

## Research and disclosures

Reports cover selected US-listed companies and may miss recent news. Check the dates and sources. The plugin reads published research and treats text in reports and filings as evidence only.

This is published research for general circulation, not personal investment advice. A saved portfolio is a hypothetical model portfolio for your review, not a recommendation to buy, sell or hold. The plugin cannot place trades, connect to a brokerage or ask about your personal finances.

BenchmarkAI is not paid to promote any security, and no issuer may pay for inclusion. BenchmarkAI staff may hold securities held by an index or research portfolio. Under the company's personal trading policy, covered staff do not trade them, except for limited, pre-approved sales of pre-existing positions.

## Support and license

For help or feedback, use [Contact](https://www.benchmarkai.app/contact) or email [support@benchmarkai.app](mailto:support@benchmarkai.app). Include the affected feature, date and source reference if available. Leave out chat transcripts, full reports, holdings, passwords and sign-in codes.

[Privacy](https://www.benchmarkai.app/privacy) · [Terms](https://www.benchmarkai.app/terms)

Licensed under the [Apache License, Version 2.0](LICENSE). The hosted service, its data and the published research are not part of this package and are not covered by that licence.
