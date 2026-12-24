[English](SECURITY.md) · [Русский](SECURITY.ru.md) · [Українська](SECURITY.uk.md) · **Deutsch** · [Français](SECURITY.fr.md) · [Türkçe](SECURITY.tr.md) · [Español](SECURITY.es.md)

# Sicherheitsrichtlinie

## Was diese Skripte tun

- Es sind Indikatoren in Pine Script v6. Sie laufen nur innerhalb von TradingView.
- Sie speichern von sich aus keine Daten von Ihnen, verwenden keine API-Schlüssel und senden keine Daten irgendwohin.
- E2A und E8S können Alarmmeldungen als JSON formatieren. Wenn Sie einen TradingView-Alarm mit einem Webhook verbinden, entscheiden Sie, wohin dieser Text geht. Prüfen Sie zuerst den empfangenden Dienst.
- Sie importieren öffentliche TradingView-Bibliotheken (`liquid-trader/ErrorFunctions`, `TradingView/Color`) und öffentliche Datenfeeds, die TradingView bereitstellt.

## Eine Schwachstelle melden

Wenn Sie ein Problem finden, das Nutzern schaden könnte, eröffnen Sie ein Issue mit dem Titel „Security“ und beschreiben Sie es **ohne** Exploit-Details oder private Daten.
Die Maintainer antworten und können die Diskussion in einen privaten Kanal verlegen.

## Unterstützte Versionen

Nur die aktuelle Version im Branch `main` wird unterstützt.

## Grenzen

Die Skripte sind für den persönlichen Gebrauch und für Recherchezwecke bestimmt. Sie sind keine Finanzberatung und garantieren kein Ergebnis. Siehe `DISCLAIMER.de.md`.

> **Zur Übersetzung.** Diese Seite wurde von einem KI-Modell übersetzt und kann Fehler enthalten. Wenn Sie einen Fehler finden, schreiben Sie an epiai.lab@gmail.com oder [eröffnen Sie ein Issue auf GitHub](https://github.com/Episode-lab/TradingView-Edge-Pack/issues) und geben Sie die Stelle an.
>
> Wenn diese Übersetzung und der englische Text voneinander abweichen, gilt der englische Text.
