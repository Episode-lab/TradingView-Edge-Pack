**English** · [Русский](SECURITY.ru.md) · [Українська](SECURITY.uk.md) · [Deutsch](SECURITY.de.md) · [Français](SECURITY.fr.md) · [Türkçe](SECURITY.tr.md) · [Español](SECURITY.es.md)

# Security policy

## What these scripts do

- They are Pine Script v6 indicators. They run inside TradingView only.
- They do not store your data, use API keys or send data anywhere by themselves.
- E2A and E8S can format alert messages as JSON. If you connect a TradingView alert to a webhook, you decide where that text goes. Check the receiving service first.
- They import public TradingView libraries (`liquid-trader/ErrorFunctions`, `TradingView/Color`) and public data feeds that TradingView provides.

## Report a vulnerability

If you find a problem that could harm users, open an issue with the title "Security" and describe it **without** exploit details or private data.
The maintainers will answer and may move the discussion to a private channel.

## Supported versions

Only the current version on the `main` branch is supported.

## Limits

The scripts are for personal use and research. They are not financial advice and do not guarantee any result. See `DISCLAIMER.md`.
