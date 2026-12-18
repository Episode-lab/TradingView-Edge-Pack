# Episode 8: Setup (E8S)

![Episode 8: Setup](../images/episode-8.png)

**Type:** Overlay · **Pine Script:** v6 · **File:** [`scripts/E8S.pine`](../scripts/E8S.pine)

**Keywords:** tradingview, pine script v6, supply and demand, stop loss, take profit, retest, alerts

E8S is a visual setup indicator for TradingView. It marks potential BUY and SELL setups from confirmed price zones, shows a trade plan on the chart, and sends normalized alerts for the full lifecycle of the setup.

## How setups appear

The indicator builds internal supply and demand zones from confirmed swing points. Each zone receives a score based on price reaction, volume context, touches, and age.

BUY setup:
- Price breaks above a valid supply zone, or retests a previously broken supply zone from above.
- If the CCI threshold filter is enabled, BUY is allowed only when CCI is at or below the selected BUY threshold. Default: -100.

SELL setup:
- Price breaks below a valid demand zone, or retests a previously broken demand zone from below.
- If the CCI threshold filter is enabled, SELL is allowed only when CCI is at or above the selected SELL threshold. Default: +100.

When a setup appears, E8S draws:
- ENTER line in blue.
- SL line in red.
- TP1, TP2, and TP3 lines in green.
- Labels with exact prices.
- A result star at the original entry bar after the setup closes. Green means TP logic succeeded; red means stop-loss before TP1.

TP2 and TP3 can be disabled in settings. If disabled, their lines and labels are not shown and they are not used in the internal simulation.

## Alerts

E8S uses one normalized alert structure. Create the TradingView alert with "Any alert() function call" so dynamic messages can include exact prices, setup type, side, score, time, TP, and SL values.

Alert Direction controls which side sends alerts:
- BUY: only BUY setup and BUY follow-up events.
- SELL: only SELL setup and SELL follow-up events.
- BUY+SELL: both sides.

Entry alert:
- Sent when a new BUY or SELL setup appears.
- Includes setup type: Break or Retest.
- Includes symbol, timeframe, time, score, CCI, Enter, SL, TP1, TP2, TP3, and risk percent.

Event alerts:
- TP1: sent when TP1 is reached.
- TP2: sent when TP2 is reached, if TP2 is enabled.
- TP3: sent when TP3 is reached, if TP3 is enabled.
- STOP LOSS: sent when the setup hits SL before TP1.
- BE STOP: sent when TP1 was reached, SL moved to break-even, and price returns to the entry stop.

Alert formats:
- Text: Telegram-style readable alert.
- JSON: webhook-friendly payload with stable fields such as event, side, ticker, timeframe, entry, sl, tp1, tp2, tp3, score, and time.

## Important notes

The indicator is not a guaranteed trading system. It is a setup and trade-plan visualization tool. Results depend on the asset, timeframe, volatility, spread, commission, and execution quality.

For cleaner testing, use standard candle charts. Non-standard chart types can distort historical prices and may not reflect executable market movement.

## About the statistics in the panel

The panel shows `Win Rate (history)`, W/L, TP counts and average R. These numbers come from a simulation of the script's own setups **on historical data only**. They do not guarantee any result in the future. Markets change, and execution costs such as spread and commission are not included.

## Language

The interface language is English by default. Change **Interface Language** in the settings to switch to Russian.

## Disclaimer

**Disclaimer.** These scripts are provided for personal use and research. They are not financial advice. They do not guarantee profit. Any statistics or results they show are calculated on historical data. Past results do not guarantee future results, and market conditions can change. TradingView may also object to some scripts because of their load on the chart engine. Use them at your own risk.
