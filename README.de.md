# TradingView Edge Pack: Indikator-Suite für Pine Script v6

![Pine Script v6](https://img.shields.io/badge/Pine_Script-v6-E8761F) ![Platform](https://img.shields.io/badge/platform-TradingView-2d2d2d) ![Scripts](https://img.shields.io/badge/scripts-8-E8761F) ![License](https://img.shields.io/badge/license-MPL--2.0-2d2d2d) ![Not financial advice](https://img.shields.io/badge/not-financial_advice-8a8a8a)

**TradingView Edge Pack ist eine kostenlose Pine-Script-v6-Indikator-Suite und ein Toolkit zur Chartanalyse für TradingView, entwickelt für Krypto-Charts.** Sie enthält 8 Indikatoren von [Episode Lab](https://github.com/Episode-lab). Jedes Skript ist ein Kontext-Werkzeug für den Chart. Keines davon ist ein vollständiges Handelssystem. Themen: Umkehr, Orderflow und Footprint, Order Blocks, Unterstützungs- und Widerstandszonen, Angebots- und Nachfragezonen, Liquiditäts- und Liquidationsniveaus, Multi-Timeframe-Druck, Makro-Dashboards sowie Handelspläne mit Stop-Loss und Take-Profit.

*Schlüsselwörter: TradingView-Indikatoren, Pine Script v6, Pine-Script-Indikator-Suite, TradingView Edge Pack, ChartMaster Toolkit, Toolkit zur Chartanalyse, technische Analyse, gleitende Durchschnitte, Unterstützung und Widerstand, Angebots- und Nachfragezonen, Orderflow, Liquidität, Krypto-Handel.*

**Haftungsausschluss.** Diese Skripte werden für den persönlichen Gebrauch und für Recherchezwecke bereitgestellt. Sie sind keine Finanzberatung. Sie garantieren keinen Gewinn. Alle Statistiken und Ergebnisse, die sie anzeigen, werden auf Basis historischer Daten berechnet. Vergangene Ergebnisse garantieren keine zukünftigen Ergebnisse, und die Marktbedingungen können sich ändern. TradingView kann außerdem bei einigen Skripten wegen ihrer Last auf die Chart-Engine Einwände erheben. Die Nutzung erfolgt auf eigenes Risiko.

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · **Deutsch** · [Français](README.fr.md) · [Türkçe](README.tr.md) · [Español](README.es.md)

## Was die Indikatoren analysieren

| Analyse | Was es in diesem Paket bedeutet | Skripte |
|---|---|---|
| Gleitende Durchschnitte und Glättung | SMA, EMA, RMA (Wilder), ALMA und lineare Regression glätten die Werte für Momentum, Volumen und Druck. | E1R, E2A, E3P, E4B, E5L, E6N, E8S |
| Momentum und Oszillatoren | Ein überdehnter Momentum-Zustand mit einer Trigger-Linie (Crossover und Crossunder) sowie RSI und MFI innerhalb des Druck-Dashboards. | E1R, E3P |
| Volatilität und Statistik | Standardabweichung, ATR, wahrscheinlichkeitsartige Werte für Volumen und Spanne, Kurtosis und ein Regime-Gedächtnis-Wert (persistent oder mittelwertrückkehrend). | E2A, E3P, E4B, E5L, E6N |
| Volumenanalyse | Ungewöhnliches Volumen im Verhältnis zur Spanne. Sie trennt Expansionsereignisse von Absorptionsereignissen. | E2A, E4B |
| Unterstützung und Widerstand, Angebots- und Nachfragezonen | Zonen, die aus bestätigten Swing-Punkten aufgebaut werden. Jede Zone erhält eine Bewertung aus Preisreaktion, Volumenkontext, Berührungen und Alter. Ausbrüche und Retests von Zonen. | E8S, E6N |
| Order Blocks und Marktstruktur | Strukturzonen und Order Blocks in einem Kontext-Panel. | E6N |
| Orderflow | Balance zwischen Spot- und Perpetual-Handelsplätzen: dominance (Dominanz), climax (Höhepunkt), absorption (Absorption) und ignition (Zündung). Natives Footprint ist optional und erfordert einen kostenpflichtigen TradingView-Plan. | E4B, E6N |
| Liquidität | Zonen mit Liquidationsdichte rund um bestätigte Pivots mit den Zuständen: magnet (Magnet), testing (Test), absorption (Absorption), loaded (geladen). | E5L, E6N |
| Multi-Timeframe-Druck und Korrelation | Ein Druckwert je Zeiteinheit, BTC- und ETH-Korrelation und ein stimmungsartiger Wert. | E3P, E6N |
| Makro-Regime | Leitzins, Inflation, Realrendite, Schulden, BIP und M2, zusammengefasst zu einem Risikowert von 0 bis 100. | E7M |
| Handelsplan und Alarme | BUY- und SELL-Setups mit Einstiegs-, Stop-Loss- und Take-Profit-Linien. Alarme für den gesamten Lebenszyklus eines Setups. Die Statistik stammt ausschließlich aus historischer Simulation. | E8S |

## Skripte

| ID | Name | Typ | Was es tut |
|---|---|---|---|
| [E1R](docs/E1R.md) | Episode 1: Reversal | Overlay | Markiert mögliche Umkehrmomente auf einer geschlossenen Kerze. Es kombiniert einen überdehnten Momentum-Zustand, einen Übergang der Trigger-Linie und einen Filter für gerichteten Druck. |
| [E2A](docs/E2A.md) | Episode 2: Statistical Density | Eigenes Fenster | Findet ungewöhnliches Volumen- und Spannenverhalten. Es trennt Ereignisse vom Expansionstyp von Ereignissen vom Absorptionstyp. |
| [E3P](docs/E3P.md) | Episode 3: Pressure | Overlay-Dashboard | Multi-Timeframe-Druck-Dashboard mit dem Kontext der BTC/ETH-Korrelation. |
| [E4B](docs/E4B.md) | Episode 4: Balance | Overlay-Dashboard | Orderflow-Balance über Spot- und Perpetual-Handelsplätze: Zustände dominance (Dominanz), climax (Höhepunkt), absorption (Absorption) und ignition (Zündung). Natives Footprint ist standardmäßig aus. Die volle Nutzung von Footprint erfordert einen kostenpflichtigen TradingView-Plan. |
| [E5L](docs/E5L.md) | Episode 5: Liquidity Density | Overlay | Bildet Zonen mit Liquidationsdichte rund um bestätigte Pivots ab und verfolgt ihren Zustand: magnet (Magnet), testing (Test), absorption (Absorption), loaded (geladen). Natives Footprint ist standardmäßig aus. Die volle Nutzung von Footprint erfordert einen kostenpflichtigen TradingView-Plan. |
| [E6N](docs/E6N.md) | Episode 6: Narrative | Overlay-Dashboard | Ein Kontext-Panel, das börsenübergreifenden Fluss, Strukturzonen, Liquiditätsverhalten und Multi-Timeframe-Druck kombiniert. Funktioniert nur mit einem kostenpflichtigen TradingView-Plan. |
| [E7M](docs/E7M.md) | Episode 7: Macro | Overlay-Dashboard | Makro-Regime-Panel: Leitzins, Inflation, Realrendite, Schulden, BIP und M2, mit einem Risikowert von 0 bis 100. |
| [E8S](docs/E8S.md) | Episode 8: Setup | Overlay | Markiert BUY- und SELL-Setups aus bestätigten Angebots- und Nachfragezonen. Zeichnet einen Handelsplan und sendet Alarme für den gesamten Lebenszyklus eines Setups. |

Jedes Skript hat eine Seite in [`docs/`](docs/) mit seiner Logik, seinen Eingaben, Alarmen und Grenzen.

## So installieren Sie ein Skript

1. Öffnen Sie TradingView und öffnen Sie einen Chart.
2. Öffnen Sie den **Pine Editor** am unteren Rand des Charts.
3. Öffnen Sie die Skriptdatei in `scripts/` und kopieren Sie ihren gesamten Text.
4. Fügen Sie den Text in ein neues Skript im Pine Editor ein.
5. Klicken Sie auf **Add to chart**.

Bearbeiten Sie den Text nicht vor dem ersten Test. Verwenden Sie einen Standard-Kerzenchart. Andere Charttypen können historische Preise verzerren.

## Anforderungen an den Plan

- E4B und E5L: Natives Footprint ist standardmäßig aus. Die volle Nutzung von Footprint erfordert einen kostenpflichtigen TradingView-Plan.
- E6N: funktioniert nur mit einem kostenpflichtigen TradingView-Plan.
- Die anderen Skripte laufen mit einem kostenlosen Plan. Kostenlose Pläne begrenzen die Anzahl der Indikatoren in einem Chart.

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


## Datenschutz und Sicherheit

Die Skripte laufen innerhalb von TradingView. Sie senden keine Daten an einen Server von uns. Die Alarmmeldungen, die einige Skripte erzeugen, gehen nur dorthin, wohin Sie sie in Ihren eigenen TradingView-Alarmeinstellungen senden. Lesen Sie den Code, bevor Sie ein Skript verwenden, egal ob von uns oder von anderen.

## Lizenz und Urheberhinweis

Mozilla Public License 2.0. Siehe [LICENSE](LICENSE).
E7M trägt einen eigenen Header: Bei Wiederverwendung oder Forks müssen "Dev0880" und "X-Trend" genannt und der Footer-Hinweis beibehalten werden.
Die Skripte importieren öffentliche Bibliotheken: `liquid-trader/ErrorFunctions` und `TradingView/Color`.

Autor: Dev0880 auf TradingView.

> **Zur Übersetzung.** Diese Seite wurde von einem KI-Modell übersetzt und kann Fehler enthalten. Wenn Sie einen Fehler finden, schreiben Sie an epiai.lab@gmail.com oder [eröffnen Sie ein Issue auf GitHub](https://github.com/Episode-lab/TradingView-Edge-Pack/issues) und geben Sie die Stelle an.
