# Episode 6: Narrative (E6N)

![Episode 6: Narrative](../images/episode-6.png)

**Type:** Overlay dashboard · **Pine Script:** v6 · **File:** [`scripts/E6N.pine`](../scripts/E6N.pine)

**Keywords:** tradingview, pine script v6, order block, support resistance, order flow, dashboard

> **Note:** Works only with a paid TradingView plan.

Episode Narrative is a multi-module market-context dashboard that combines cross-exchange flow, structural imbalance, liquidity behavior, and multi-timeframe pressure into one narrative panel.

## What it does

The script is designed to answer a contextual question: what type of market story is developing right now? It does this by comparing spot and derivative participation, structural zones, liquidity-density behavior, and synchronized pressure across several timeframes.

It does not replace a trading plan. It is a diagnostic layer for reading market context.

## How the components work together

The cross-exchange layer collects and normalizes activity from several spot and derivative venues. This helps identify whether pressure is broad or concentrated in one side of the market.

The structural layer tracks high-volume imbalance areas and keeps the nearest relevant bullish or bearish structure visible on the chart.

The liquidity-flow layer evaluates density, climax behavior, and whether activity looks more like continuation, absorption, or trap-like participation.

The multi-timeframe pressure layer checks whether lower and higher contexts are aligned. The final panel combines these modules into narrative states such as active pressure, ignition, absorption, speculative drive, or confirmed broad participation.

## How to use it

Use the dashboard to understand whether price movement is supported by spot flow, derivative pressure, structural imbalance, or multi-timeframe agreement. The panel is most useful as a context filter before interpreting entries from price action or another signal tool.

## Inputs

- Mode: selects Scalp, Intraday, or Swing routing.
- VFI Direction Threshold: controls how much flow dominance is needed before classifying direction.
- LTF Precision Mode: uses lower-timeframe candle structure for a finer directional estimate.
- Dashboard controls: position, size, light/dark style, and language.
- Modular controls: enable or disable structural imbalance, liquidity flow, and volume-velocity modules.
- Structural Zones Style: controls order-block zone appearance.

## Alerts

The current script does not include alertcondition() or alert() calls. It is a dashboard and structural-context tool.

## Limitations

- Cross-exchange data availability can vary by symbol and venue.
- The model uses contextual classifications, not guaranteed predictions.
- No win rate, signal accuracy, future performance, or expected return is claimed.
- The script should be published on a clean chart where the panel and zones are easy to identify.

## Plan requirements

This script works only with a paid TradingView plan.

## Disclaimer

**Disclaimer.** These scripts are provided for personal use and research. They are not financial advice. They do not guarantee profit. Any statistics or results they show are calculated on historical data. Past results do not guarantee future results, and market conditions can change. TradingView may also object to some scripts because of their load on the chart engine. Use them at your own risk.
