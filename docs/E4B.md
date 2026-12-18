# Episode 4: Balance (E4B)

![Episode 4: Balance](../images/episode-4.png)

**Type:** Overlay dashboard · **Pine Script:** v6 · **File:** [`scripts/E4B.pine`](../scripts/E4B.pine)

**Keywords:** tradingview, pine script v6, order flow, footprint, delta, dashboard

> **Note:** Native footprint is off by default. Full footprint use needs a paid TradingView plan.

Episode 4 Balance is an order-flow balance dashboard for comparing spot, perpetual, and broader volume pressure.

## What it does

The script aggregates volume information from multiple venues and separates spot-style participation from derivative-style participation. It then presents a balance view that helps identify when flow is neutral, one-sided, climactic, or unusually synchronized.

The tool is designed for context around participation and pressure. It does not generate a full trading plan.

## How the components work together

The cross-exchange layer normalizes venue volume so the dashboard can compare activity from different sources on a more consistent basis.

The flow layer estimates directional dominance from volume and candle position. This is used to display whether current participation is leaning bullish, bearish, or balanced.

The climax layer evaluates volume and delta extremes against recent statistical behavior. This helps distinguish ordinary active bars from unusually intense participation.

The absorption and ignition states combine footprint or synthetic delta context, climax readings, and lower-timeframe synchronization. These states are meant to describe flow quality rather than guarantee a directional result.

## How to use it

Use E4B to understand whether current price action is supported by broad activity, isolated pressure, or possible absorption. The dashboard can be used alongside price structure, support/resistance, liquidity zones, and risk controls.

## Inputs

- Use Native Footprint for Signals: chooses footprint-based or synthetic delta behavior where available.
- Dashboard controls: position, size, collapse mode.
- Theme controls: visual style and pressure color theme.
- Alert controls: enable or disable absorption, ignition, climax, and flow-cross events.
- Payload controls: include or exclude price, aggregated power, and global volume in dynamic alerts.

## Alerts

The script provides static alert conditions for absorption, ignition, volume climax, delta climax, and flow-cross events. It also sends dynamic alert() messages in Text or JSON according to the selected format.

Current dynamic messages include exchange, symbol, timeframe, signal type, and optional fields such as price, aggregated power, timeframe synchronization, and global volume.

## Limitations

- Cross-exchange data availability can vary by symbol and venue.
- Footprint availability depends on TradingView support for the selected market and plan.
- High volume or high delta does not imply a guaranteed continuation or reversal.
- The script does not claim win rate, accuracy, or future performance.

## Plan requirements

The option **Use Native Footprint for Signals** is off by default. Footprint data needs a paid TradingView plan. With the option off, the script uses synthetic delta from volume and candle position.

## Disclaimer

**Disclaimer.** These scripts are provided for personal use and research. They are not financial advice. They do not guarantee profit. Any statistics or results they show are calculated on historical data. Past results do not guarantee future results, and market conditions can change. TradingView may also object to some scripts because of their load on the chart engine. Use them at your own risk.
