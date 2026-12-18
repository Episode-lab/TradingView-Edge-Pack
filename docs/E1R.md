# Episode 1: Reversal (E1R)

![Episode 1: Reversal](../images/episode-1.png)

**Type:** Overlay · **Pine Script:** v6 · **File:** [`scripts/E1R.pine`](../scripts/E1R.pine)

**Keywords:** tradingview, pine script v6, reversal, momentum, pressure

E1R is a chart-overlay reversal context tool that marks moments when directional pressure may be losing balance after an extended move.

## What it does

E1R waits for three elements to align:

- A stretched internal momentum state.
- A trigger-line transition inside that stretched area.
- A directional pressure filter that confirms the market is still leaning into the prior move.

This makes the script different from a simple oscillator cross. It does not mark every crossover. It only marks a closed bar when the internal momentum state, signal transition, and pressure background agree.

## How the components work together

The first component evaluates price position inside a recent adaptive range and compares it with a central price reference. This helps separate normal fluctuation from a more extended condition.

The second component smooths the internal momentum reading and creates the trigger line used for signal timing.

The third component measures directional pressure separately, using normalized upward and downward movement. A buy label requires a lower-extreme momentum context with an upward trigger while pressure remains bearish. A sell label requires the opposite structure.

## How to use it

Use E1R as a timing and context marker, not as a complete trading plan. A label can be used to inspect a possible exhaustion or reversal area, but it should be evaluated together with market structure, liquidity, volatility, session context, and separate risk management.

## Inputs

- Signal Smoothing: selects the smoothing style for the internal trigger line.
- ALMA Offset and ALMA Sigma: adjust the ALMA trigger behavior when ALMA is selected.
- Alert Direction: selects BUY, SELL, or BUY+SELL.
- Alert Message Format: selects Text or JSON.
- Alert Time Zone: controls the HH:mm time used in dynamic alert messages.

## Alerts

For dynamic alerts, use "Any alert() function call" in TradingView. The script settings control direction, format, and time output.

Text alert example:

```text
📊 E1R Signal

🟢 BUY setup

Symbol: BINANCE:BTCUSDT
Timeframe: 15
Time: 17:45 (Europe/Kyiv)
Price: 65000.00

Oscillator: -45.20
Signal line: -46.10
Flux: -12.40

Signal confirmed on closed bar.
```

JSON alert example:

```json
{"script":"E1R","signal":"BUY","ticker":"BTCUSDT","exchange":"BINANCE","timeframe":"15","time":"17:45","timezone":"Europe/Kyiv","price":65000.00,"oscillator":-45.20,"signal_line":-46.10,"flux":-12.40}
```

## Limitations

- Labels and dynamic alerts are designed around confirmed bars.
- The script does not define position size, stops, take-profit levels, or portfolio risk.
- It does not claim a win rate, accuracy level, expected return, or statistical reliability.
- Signals on non-standard chart types may not reflect executable market prices.

## Disclaimer

**Disclaimer.** These scripts are provided for personal use and research. They are not financial advice. They do not guarantee profit. Any statistics or results they show are calculated on historical data. Past results do not guarantee future results, and market conditions can change. TradingView may also object to some scripts because of their load on the chart engine. Use them at your own risk.
