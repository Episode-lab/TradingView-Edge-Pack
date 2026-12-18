# Episode 2: Statistical Density (E2A)

![Episode 2: Statistical Density](../images/episode-2.png)

**Type:** Separate pane · **Pine Script:** v6 · **File:** [`scripts/E2A.pine`](../scripts/E2A.pine)

**Keywords:** tradingview, pine script v6, volume analysis, statistics, absorption, anomaly

Episode 2: Statistical Density is a separate-pane anomaly detector focused on unusual volume and range behavior.

## What it does

The script classifies market activity into density states. It highlights when volume and price range become statistically unusual compared with their own recent history, and it separates expansion-type events from absorption-type events.

This is useful because high activity does not always mean trend continuation. A candle with unusually high volume and broad range can represent expansion, while unusually high volume without proportional structure can suggest absorption or stalled movement.

## How the components work together

The model uses a statistical density layer, a structural candle filter, and a regime-memory estimate.

The density layer evaluates volume and range as probability-style readings rather than raw values. This helps compare different volatility regimes without relying only on fixed thresholds.

The structural layer checks whether the candle body is strong enough relative to the full bar range. This helps distinguish directional expansion from high-volume compression.

The regime-memory layer gives context for whether recent price action behaves more persistently or more mean-reverting. The dashboard summarizes these readings, while the DTS line visualizes the smoothed anomaly pressure.

## How to use it

Use the bar coloring and dashboard to identify abnormal participation. Expansion states can point to active directional participation. Absorption states can point to heavy activity that does not translate into clean directional range.

The indicator is intended for context and filtering. It does not provide entries, exits, stops, position sizing, or performance statistics.

## Inputs

- Core Lookback: controls the historical sample used for density comparisons.
- Base Probability Threshold: sets the baseline outlier level.
- Kurtosis Sensitivity: adjusts how much the threshold adapts to heavy-tailed data.
- Hurst Lookback: controls the regime-memory estimate.
- Structural Ratio: controls how strict the expansion classification is.
- Output Format: selects Standard Text or JSON Payload for dynamic alert messages.

## Alerts

The script includes static alert conditions for expansion, absorption, and any anomaly transition. It also provides dynamic telemetry through "Any alert() function call".

Current dynamic JSON includes symbol, timestamp, price, state, regime-memory reading, kurtosis, and volume probability. Current text output is a compact pipe-separated summary.

## Limitations

- Statistical density does not predict future direction by itself.
- A high-probability activity event can occur before continuation, reversal, or consolidation.
- The script does not make claims about win rate, signal accuracy, or expected performance.
- Use a clean chart when publishing so the colored states and dashboard are easy to identify.

## Disclaimer

**Disclaimer.** These scripts are provided for personal use and research. They are not financial advice. They do not guarantee profit. Any statistics or results they show are calculated on historical data. Past results do not guarantee future results, and market conditions can change. TradingView may also object to some scripts because of their load on the chart engine. Use them at your own risk.
