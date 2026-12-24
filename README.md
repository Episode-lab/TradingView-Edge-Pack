# TradingView Edge Pack: Pine Script v6 Indicator Suite

![Pine Script v6](https://img.shields.io/badge/Pine_Script-v6-E8761F) ![Platform](https://img.shields.io/badge/platform-TradingView-2d2d2d) ![Scripts](https://img.shields.io/badge/scripts-8-E8761F) ![License](https://img.shields.io/badge/license-MPL--2.0-2d2d2d) ![Not financial advice](https://img.shields.io/badge/not-financial_advice-8a8a8a)

**TradingView Edge Pack is a free Pine Script v6 indicator suite and chart-analysis toolkit for TradingView, built for crypto charts.** It has 8 indicators from [Episode Lab](https://github.com/Episode-lab). Each script is a context tool for the chart. None of them is a complete trading system. Topics covered: reversal, order flow and footprint, order blocks, support and resistance zones, supply and demand zones, liquidity and liquidation levels, multi-timeframe pressure, macro dashboards, and stop-loss and take-profit trade plans.

*Keywords: TradingView indicators, Pine Script v6, Pine Script indicator suite, TradingView Edge Pack, ChartMaster Toolkit, chart analysis toolkit, technical analysis, moving averages, support and resistance, supply and demand zones, order flow, liquidity, crypto trading.*

**Disclaimer.** These scripts are provided for personal use and research. They are not financial advice. They do not guarantee profit. Any statistics or results they show are calculated on historical data. Past results do not guarantee future results, and market conditions can change. TradingView may also object to some scripts because of their load on the chart engine. Use them at your own risk.

**English** · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Türkçe](README.tr.md) · [Español](README.es.md)

## What the indicators analyse

| Analysis | What it means in this pack | Scripts |
|---|---|---|
| Moving averages and smoothing | SMA, EMA, RMA (Wilder), ALMA and linear regression smooth momentum, volume and pressure readings. | E1R, E2A, E3P, E4B, E5L, E6N, E8S |
| Momentum and oscillators | A stretched momentum state with a trigger line (crossover and crossunder), plus RSI and MFI inside the pressure dashboard. | E1R, E3P |
| Volatility and statistics | Standard deviation, ATR, probability-style readings of volume and range, kurtosis and a regime-memory reading (persistent or mean-reverting). | E2A, E3P, E4B, E5L, E6N |
| Volume analysis | Unusual volume against range. It separates expansion events from absorption events. | E2A, E4B |
| Support and resistance, supply and demand zones | Zones built from confirmed swing points. Each zone gets a score from price reaction, volume context, touches and age. Breakouts and retests of zones. | E8S, E6N |
| Order blocks and market structure | Structural zones and order blocks in one context panel. | E6N |
| Order flow | Balance between spot and perpetual venues: dominance, climax, absorption and ignition. Native footprint is optional and needs a paid TradingView plan. | E4B, E6N |
| Liquidity | Liquidation-density zones around confirmed pivots, with states: magnet, testing, absorption, loaded. | E5L, E6N |
| Multi-timeframe pressure and correlation | A pressure score per timeframe, BTC and ETH correlation and a sentiment-style score. | E3P, E6N |
| Macro regime | Interest rate, inflation, real yield, debt, GDP and M2 combined into one 0-100 risk score. | E7M |
| Trade plan and alerts | BUY and SELL setups with entry, stop-loss and take-profit lines. Alerts for the full life of a setup. Statistics come from historical simulation only. | E8S |

## Scripts

| ID | Name | Type | What it does |
|---|---|---|---|
| [E1R](docs/E1R.md) | Episode 1: Reversal | Overlay | Marks possible reversal moments on a closed bar. It combines a stretched momentum state, a trigger-line transition and a directional pressure filter. |
| [E2A](docs/E2A.md) | Episode 2: Statistical Density | Separate pane | Finds unusual volume and range behavior. It separates expansion-type events from absorption-type events. |
| [E3P](docs/E3P.md) | Episode 3: Pressure | Overlay dashboard | Multi-timeframe pressure dashboard with BTC/ETH correlation context. |
| [E4B](docs/E4B.md) | Episode 4: Balance | Overlay dashboard | Order-flow balance across spot and perpetual venues: dominance, climax, absorption and ignition states. Native footprint is off by default. Full footprint use needs a paid TradingView plan. |
| [E5L](docs/E5L.md) | Episode 5: Liquidity Density | Overlay | Maps liquidation-density zones around confirmed pivots and tracks their state: magnet, testing, absorption, loaded. Native footprint is off by default. Full footprint use needs a paid TradingView plan. |
| [E6N](docs/E6N.md) | Episode 6: Narrative | Overlay dashboard | One context panel that combines cross-exchange flow, structural zones, liquidity behavior and multi-timeframe pressure. Works only with a paid TradingView plan. |
| [E7M](docs/E7M.md) | Episode 7: Macro | Overlay dashboard | Macro regime panel: interest rate, inflation, real yield, debt, GDP and M2, with one 0-100 risk score. |
| [E8S](docs/E8S.md) | Episode 8: Setup | Overlay | Marks BUY and SELL setups from confirmed supply and demand zones. Draws a trade plan and sends alerts for the full life of a setup. |

Each script has a page in [`docs/`](docs/) with its logic, inputs, alerts and limits.

## How to install a script

1. Open TradingView and open a chart.
2. Open **Pine Editor** at the bottom of the chart.
3. Open the script file in `scripts/` and copy all of its text.
4. Paste the text into a new Pine Editor script.
5. Click **Add to chart**.

Do not edit the text before the first test. Use a standard candle chart. Other chart types can distort historical prices.

## Plan requirements

- E4B and E5L: native footprint is off by default. Full footprint use needs a paid TradingView plan.
- E6N: works only with a paid TradingView plan.
- The other scripts run on a free plan. Free plans limit the number of indicators on one chart.

## Screenshots

### Episode 1: Reversal

![Episode 1: Reversal](images/episode-1.png)

### Episode 2: Statistical Density

![Episode 2: Statistical Density](images/episode-2.png)

### Episode 3: Pressure

![Episode 3: Pressure](images/episode-3.png)

### Episode 4: Balance

![Episode 4: Balance](images/episode-4.png)

### Episode 5: Liquidity Density

![Episode 5: Liquidity Density](images/episode-5.png)

### Episode 6: Narrative

![Episode 6: Narrative](images/episode-6.png)

### Episode 7: Macro

![Episode 7: Macro](images/episode-7.png)

### Episode 8: Setup

![Episode 8: Setup](images/episode-8.png)


## Privacy and safety

The scripts run inside TradingView. They do not send data to any server of ours. The alert messages that some scripts create go only where you send them in your own TradingView alert settings. Read the code before you use any script, ours or not.

## Licence and credit

Mozilla Public License 2.0. See [LICENSE](LICENSE).
E7M carries its own header: reuse or forks must credit "Dev0880" and "X-Trend" and keep the footer credit.
The scripts import public libraries: `liquid-trader/ErrorFunctions` and `TradingView/Color`.

Author: Dev0880 on TradingView.
