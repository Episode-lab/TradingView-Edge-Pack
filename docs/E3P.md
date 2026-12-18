# Episode 3: Pressure (E3P)

![Episode 3: Pressure](../images/episode-3.png)

**Type:** Overlay dashboard · **Pine Script:** v6 · **File:** [`scripts/E3P.pine`](../scripts/E3P.pine)

**Keywords:** tradingview, pine script v6, multi timeframe, pressure, correlation, dashboard

Episode 3 Pressure is a multi-timeframe pressure dashboard that summarizes momentum intensity, directional bias, and market-correlation context.

## What it does

The script evaluates pressure across several automatically selected timeframes and converts the result into a compact macro pressure reading. It is designed to show whether pressure is broad and aligned or weak and fragmented.

The dashboard also includes contextual references such as BTC/ETH correlation and a sentiment-style score derived from market behavior. These values are not trade signals on their own; they are supporting context for interpreting the main pressure reading.

## How the components work together

The core engine blends several momentum and flow-style measurements into a normalized pressure score for each timeframe. The readings are then combined into an aggregate directional state.

The model does not rely on one classic indicator alone. It uses a basket-style pressure estimate and then compares the current result against its own recent distribution. This gives the dashboard a percentile-like view of whether pressure is ordinary or unusually strong.

The correlation layer helps identify whether the current symbol is moving with or against broader crypto benchmarks. This can help separate isolated movement from broader market participation.

## How to use it

Use E3P to inspect directional pressure before acting on a setup from another tool or from price structure. A high bullish or bearish pressure reading means that the internal pressure model is extended in that direction, not that a trade must be taken.

The compact mode is intended for quick reading. The expanded mode is intended for diagnostics and multi-timeframe comparison.

## Inputs

- Dashboard controls: show/hide, position, size, compact mode.
- Theme controls: automatic, dark, or light rendering.
- Alert Format: Text or JSON.
- Trigger Condition: Any, Bullish Only, or Bearish Only.
- Percentile Threshold: minimum pressure magnitude required for alert dispatch.
- Optional payload toggles: include sentiment-style score and correlations.

## Alerts

The script has dynamic alert() output and static alert conditions for bullish and bearish macro-threshold events.

Current dynamic text is a compact line with ticker, direction, macro pressure, and optional context fields. Current JSON includes ticker, direction, macro pressure, and optional context fields.

## Limitations

- The dashboard is contextual; it is not a complete strategy.
- Correlation and sentiment-style fields are supportive context, not proof of future movement.
- The script does not claim performance, accuracy, expected return, or statistical reliability.
- Multi-timeframe data is requested with lookahead disabled.

## Disclaimer

**Disclaimer.** These scripts are provided for personal use and research. They are not financial advice. They do not guarantee profit. Any statistics or results they show are calculated on historical data. Past results do not guarantee future results, and market conditions can change. TradingView may also object to some scripts because of their load on the chart engine. Use them at your own risk.
