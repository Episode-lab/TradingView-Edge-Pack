# Episode 7: Macro (E7M)

![Episode 7: Macro](../images/episode-7.png)

**Type:** Overlay dashboard · **Pine Script:** v6 · **File:** [`scripts/E7M.pine`](../scripts/E7M.pine)

**Keywords:** tradingview, pine script v6, macroeconomics, dashboard, real yield

Episode 7 Macro is a macro-regime dashboard for displaying broad economic risk conditions directly on the chart.

## What it does

The script collects several macroeconomic series and converts them into a readable risk-regime panel. It is designed to help traders see whether the macro background is closer to risk-on, neutral, or risk-off conditions.

The dashboard focuses on context. It does not generate trade entries or exits.

## How the components work together

The data layer requests macro series such as interest rates, consumer-price data, government debt, GDP, and money supply. These values are shown in a table with compact trend markers.

The real-yield layer compares interest-rate conditions with inflation behavior. This gives a basic view of whether nominal rates are above or below inflation.

The risk-score layer combines several macro stress components into a single 0-100 reading. Higher values represent a more restrictive or risk-off macro backdrop. Lower values represent a more supportive or risk-on backdrop.

The gauge and table are intended to make slow-moving macro context visible beside normal chart analysis.

## How to use it

Use E7M as a background regime filter. It can help frame whether short-term signals are occurring in a supportive, neutral, or restrictive macro environment. Because macro data updates slowly, the dashboard should not be treated like an intraday entry signal.

## Inputs

- Country/Region: selects the macro series group.
- Dashboard Position and Widget Size: control panel placement and scale.
- Dark Mode: selects the visual theme.
- Show Risk Gauge and Show Data Table: control dashboard sections.
- Gauge settings: control gauge density and colors.

## Alerts

The script includes alert conditions for high-risk threshold, low-risk threshold, and negative real-yield transition. Current alert messages are static TradingView alertcondition() messages.

## Limitations

- Macro series can update slowly and may be revised by data providers.
- Some selected regions may have less complete data coverage depending on the requested series.
- Macro regime context does not predict the next candle or guarantee market direction.
- The script does not claim performance, accuracy, or future returns.

## Disclaimer

**Disclaimer.** These scripts are provided for personal use and research. They are not financial advice. They do not guarantee profit. Any statistics or results they show are calculated on historical data. Past results do not guarantee future results, and market conditions can change. TradingView may also object to some scripts because of their load on the chart engine. Use them at your own risk.
