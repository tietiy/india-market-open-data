# India market open data: free NSE datasets by tietiy.in

An index of free, open datasets about the Indian stock market (NSE), each built only from public NSE sources, checked, and released under CC BY 4.0.

**Last updated:** 8 December 2026 · **Compiled by Abhishek Lalwani, [tietiy.in](https://tietiy.in/)**

## Datasets

| Repository | What it holds | Coverage | Formats | Page on tietiy.in |
|---|---|---|---|---|
| [tietiy/nse-market-holidays](https://github.com/tietiy/nse-market-holidays) | NSE trading holidays, each linked to its NSE circular; Diwali Muhurat session times; special weekend sessions | 2016–2026 (2027 once NSE publishes it) | CSV, JSON, ICS | [NSE holidays 2026](https://tietiy.in/nse-holidays-2026/) |
| [tietiy/nse-fno-expiry-calendar](https://github.com/tietiy/nse-fno-expiry-calendar) | Every F&O expiry date (Nifty, Bank Nifty, other indices, stocks) since 2016, plus upcoming dates (listed by NSE or computed from the current rule, clearly marked) | Jan 2016 – Dec 2027 | CSV, ICS | [F&O expiry dates](https://tietiy.in/fno-expiry-dates/) |
| [tietiy/nse-fno-ban-history](https://github.com/tietiy/nse-fno-ban-history) | Every NSE F&O ban: the daily ban list and ban episodes, from NSE's public ban-list files | 2018–2026 | CSV | [F&O ban history](https://tietiy.in/articles/fno-ban-history-most-banned-stocks/) |
| [tietiy/nifty50-valuation-from-filings](https://github.com/tietiy/nifty50-valuation-from-filings) | NIFTY 50 P/E, P/B and dividend yield computed by tietiy.in from NSE bhavcopy prices and company filings (not NSE Indices' official figure); every non-price input and the build script included; DOI [10.5281/zenodo.25812579](https://doi.org/10.5281/zenodo.25812579) | Apr 2021 – Dec 2026 | CSV | — |

More files (monthly FII/DII net flows, daily bulk and block deal counts, monthly delivery %, study tables) are free to download at [tietiy.in/data](https://tietiy.in/data/).

## Ground rules for every dataset here

- Public sources only, each named in the dataset's README.
- No copies of NSE's raw files: no bhavcopy rows, no price or index series, no deal-by-deal client lists, no daily FII/DII prints. NSE's terms of use restrict redistributing those; use NSE's website or a licensed vendor for them.
- Every dataset says how it was checked and what it does not cover.
- Not affiliated with or endorsed by NSE. Descriptive data, not investment advice.

## Licence and credit

CC BY 4.0. Please credit: **"Source: NSE; compiled by tietiy.in (Abhishek Lalwani)"** with a link to the dataset repository.

Questions or corrections: open an issue on the dataset's repository, or write to contact@tietiy.in.
