# Episode 5: Liquidity Density (E5L)

![Episode 5: Liquidity Density](../images/episode-5.png)

**Type:** Overlay · **Pine Script:** v6 · **File:** [`scripts/E5L.pine`](../scripts/E5L.pine)

**Keywords:** tradingview, pine script v6, liquidity, liquidation levels, pivots, zones

> **Note:** Native footprint is off by default. Full footprint use needs a paid TradingView plan.

Episode 5: Liquidity Density is a chart-overlay liquidity-zone mapper.

## What it does

The script projects potential liquidation-density areas around confirmed pivot structures and tracks how those areas behave after price approaches them. Zones can remain passive magnets, become tested, show absorption, load with volume, or disappear after a squeeze-type move.

The objective is to make nearby liquidity areas easier to inspect, not to predict that price must reach them.

## How the components work together

The pivot layer identifies structural reference points after confirmation. Around those references, the script maps several leverage-style distance buckets to approximate where forced liquidation pressure could cluster.

The density layer evaluates whether the originating area was supported by unusual participation. Higher-density zones are displayed with stronger visual emphasis.

The state machine updates zones as price interacts with them. It tracks contact, accumulated volume, directional delta, absorption-like behavior, and impulse-like behavior.

The higher-timeframe filter helps mark the nearest high-density zone that is aligned with the broader directional context. The tracker table summarizes the closest relevant zones, their state, volume, delta, and density.

## How to use it

Use the mapped zones as contextual liquidity areas. A short-side zone above price can act as a potential upside liquidity target. A long-side zone below price can act as a potential downside liquidity target. Zone state matters: a fresh magnet, a tested zone, and an absorption zone should not be interpreted the same way.

## Inputs

- Detail Level: controls how many zone layers are displayed.
- Liquidity Zones: controls pivot settings, projection length, rendered history, and leverage buckets.
- Time Decay: controls how old zones fade visually.
- Performance: limits the number and age of active zones.
- Footprint: selects native footprint or fallback behavior where available.
- HTF Filter: controls the higher-timeframe confirmation line.

## Alerts

The current script does not include alertcondition() or alert() logic. It is visual and dashboard-based.

## Limitations

- Zones are derived from confirmed pivots, so they appear after the pivot confirmation window.
- Liquidation mapping is an approximation, not exchange order-book data.
- Native footprint behavior depends on market and account support.
- The script does not claim that a zone will be reached, defended, or broken.

## Plan requirements

The option **Use Native Footprint** is off by default. Footprint data needs a paid TradingView plan. With the option off, the script uses aggregate volume and the table shows `FP: N/A`.

## Disclaimer

**Disclaimer.** These scripts are provided for personal use and research. They are not financial advice. They do not guarantee profit. Any statistics or results they show are calculated on historical data. Past results do not guarantee future results, and market conditions can change. TradingView may also object to some scripts because of their load on the chart engine. Use them at your own risk.
