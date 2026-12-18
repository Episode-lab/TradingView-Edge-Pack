# Episode TradingView scripts

![Pine Script v6](https://img.shields.io/badge/Pine_Script-v6-E8761F) ![Platform](https://img.shields.io/badge/platform-TradingView-2d2d2d) ![Scripts](https://img.shields.io/badge/scripts-8-E8761F) ![License](https://img.shields.io/badge/license-MPL--2.0-2d2d2d) ![Not financial advice](https://img.shields.io/badge/not-financial_advice-8a8a8a)

Pine Script v6 indicators from [Episode Lab](https://github.com/Episode-lab). Each script is a context tool for the chart. None of them is a complete trading system. Topics covered: reversal, order flow and footprint, order blocks, support and resistance zones, supply and demand zones, liquidity and liquidation levels, multi-timeframe pressure, macro dashboards, and stop-loss and take-profit trade plans.

**Disclaimer.** These scripts are provided for personal use and research. They are not financial advice. They do not guarantee profit. Any statistics or results they show are calculated on historical data. Past results do not guarantee future results, and market conditions can change. TradingView may also object to some scripts because of their load on the chart engine. Use them at your own risk.

[Русская версия](README.ru.md)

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
