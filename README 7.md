# Investor Toolkit (เครื่องมือนักลงทุน)

A web app for analyzing US stocks with classic value-investing frameworks. Type a ticker and the app pulls live market data, then evaluates the stock using Benjamin Graham's and Peter Lynch's approaches. The interface is in Thai.

**Live demo:** https://final-stock-osmx.onrender.com

> The site runs on a free hosting plan, so the first load can take up to a minute while the server wakes up.

## Features

**1. Stock analyzer**
- Fetches price, P/E, P/BV and dividend yield for any US-listed stock or ETF
- Rates each metric (cheap / fair / expensive) against US market benchmarks
- **Benjamin Graham:** calculates the Graham Number and margin of safety
- **Peter Lynch:** classifies the stock (Fast Grower, Stalwart, Slow Grower, Value/Cyclical, Turnaround)
- Detects ETFs and loss-making companies and handles them separately
- 1-year daily closing price chart with hover readout

**2. Risk profile quiz**
- 5 questions that place the user as Conservative, Moderate or Aggressive
- Suggests an asset allocation for each profile

**3. DCA calculator**
- Projects portfolio value from an initial amount, monthly contributions, time horizon and expected return
- Shows total invested vs. portfolio value on a growth chart

## Data sources

| Data | Source |
|---|---|
| Price, P/E, P/BV, dividend yield, EPS | [Finnhub](https://finnhub.io) (free plan) |
| Company name, asset type, 1-year price history | [Massive](https://massive.com) (formerly Polygon.io, free plan) |
| Ratings, Graham Number, Lynch category, quiz, DCA | Calculated in the app |

## How the analysis works

| Metric | Cheap / Good | Fair | Expensive / Low |
|---|---|---|---|
| P/E | below 15x | 15–25x | above 25x |
| P/BV | below 2x | 2–4x | above 4x |
| Dividend yield | above 3% | 1–3% | below 1% |

- **Graham Number** = √(22.5 × EPS × book value per share). A stock passes Graham's test when P/E × P/BV ≤ 22.5.
- A company with negative earnings is flagged as loss-making instead of being scored on P/E.
- A stock that pays no dividend is treated as a growth stock, not penalized.
- Graham's method was designed for stable value stocks, so the app warns when it is applied to high-growth stocks (P/E above 50).

## Limitations

- The free Massive plan allows 5 requests per minute. If you search more than about 2 stocks a minute, the price chart may not load (the metrics still do).
- Price history is end-of-day data, not real-time.
- Lynch categories are estimated from P/E and dividends only; a full PEG analysis would need earnings growth data.
- For education only. Not investment advice.

## Tech

Single-page app in HTML, CSS and vanilla JavaScript (no frameworks). Charts are drawn with SVG. Hosted on Render.

Built with the help of AI coding tools. I defined the features and the analysis approach, chose the investment frameworks and data sources, and tested and debugged the app.

## Author

Wattanun Tosawake (Mon), Economics, Thammasat University
