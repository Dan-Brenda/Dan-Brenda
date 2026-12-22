# Daniel Brenda

I coordinate projects, run operations and use AI to get work done faster. I've spent five years running operations for a service business and two years running the analysis and proposals on every solar project at JKB Energy. I also founded two live products, Measured Size and Taurly, by writing clear specs and directing AI coding agents to build against them, and built a SQL and Power BI dashboard on my own trade history. I'm looking for project coordination, operations and implementation roles.

## What I'm building

**[Measured Size](https://measuredsize.com)**: your bra size, in each store's own labels. Enter two measurements once, and on a product page it shows your size as that listing labels it, whether it is in stock, and how confident it is, with a reason. It covers 167 brands, and the sizing engine is deterministic: no AI model decides a size.

- [Chrome Web Store](https://chromewebstore.google.com/detail/phffgakipjdnplpmkibfgnondilcfkpa) (Chrome, Edge and Brave)
- [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/measured-size/) (Firefox on desktop and Android)
- [App Store](https://apps.apple.com/app/measured-size/id6821079398) (iPhone and iPad)
- [Free bra size calculator](https://measuredsize.com/bra-size-calculator.html), installable on a phone
- [Free Fit API and MCP server](https://measuredsize.com/how-it-works.html#api) for AI agents, listed in [awesome-remote-mcp-servers](https://github.com/punkpeye/awesome-remote-mcp-servers/pull/1429)
- [Public project board](https://github.com/users/Dan-Brenda/projects/1): releases, bugs and next work

**[Trading Performance Dashboard](https://github.com/Dan-Brenda/trading-performance-dashboard)**: 2,416 of my own prop-firm trades, cleaned and reconciled in PostgreSQL to the firm's records for all 21 accounts, then turned into a Power BI report that answers seven business questions. One trade type, 7.5% of trades, produced more than the entire net result. [Case study](https://dan-brenda.github.io/trading-dashboard.html)

**[Solar Offset Analyzer](https://github.com/Dan-Brenda/solar-offset-analyzer)**: a Python and SQL model, written by AI coding agents under my direction, that rebuilds a home's electric bill hour by hour under California's NEM 3.0. Tested the average-bill shortcut many solar calculators use on 232 modeled San Diego homes: it landed within 10% of the hour-by-hour answer for 1 home in 4. [Case study](https://dan-brenda.github.io/solar-offset-analyzer.html) | [Live app](https://solar-offset-analyzer.streamlit.app)

**[Taurly](https://taurly.com)**: see how your money really did. A privacy-first web app that shows traders and investors their real results from their own broker files, read on the device and never uploaded.

## How I work

- **Spec-driven development with Claude Code.** Every change starts as a written phase spec with scope and acceptance criteria, and ends with a findings report of what changed and what was verified.
- **Release gates.** A store build ships only after scripted checks pass: package contents, per-browser QA, and a check that no personal data is in the build.
- **Automated testing.** Unit and page tests, plus a benchmark that re-runs the engine against saved real retailer product pages before each release.

## Contact

- Email: [dan.breny@gmail.com](mailto:dan.breny@gmail.com)
- LinkedIn: [linkedin.com/in/danielbrenda](https://www.linkedin.com/in/danielbrenda)
- Portfolio: [dan-brenda.github.io](https://dan-brenda.github.io)
