[English](SECURITY.md) · [Русский](SECURITY.ru.md) · [Українська](SECURITY.uk.md) · [Deutsch](SECURITY.de.md) · [Français](SECURITY.fr.md) · [Türkçe](SECURITY.tr.md) · **Español**

# Política de seguridad

## Qué hacen estos scripts

- Son indicadores de Pine Script v6. Solo se ejecutan dentro de TradingView.
- Por sí mismos no almacenan sus datos, no usan claves de API ni envían datos a ningún sitio.
- E2A y E8S pueden dar formato JSON a los mensajes de alerta. Si conecta una alerta de TradingView a un webhook, usted decide adónde va ese texto. Compruebe primero el servicio que lo recibe.
- Importan bibliotecas públicas de TradingView (`liquid-trader/ErrorFunctions`, `TradingView/Color`) y fuentes de datos públicas que ofrece TradingView.

## Informar de una vulnerabilidad

Si encuentra un problema que podría perjudicar a los usuarios, abra una incidencia con el título «Security» y descríbalo **sin** detalles del exploit ni datos privados.
Los responsables del mantenimiento responderán y pueden trasladar la conversación a un canal privado.

## Versiones compatibles

Solo se da soporte a la versión actual de la rama `main`.

## Límites

Los scripts son para uso personal y para investigación. No son asesoramiento financiero y no garantizan ningún resultado. Consulte `DISCLAIMER.es.md`.

> **Sobre la traducción.** Esta página fue traducida por un modelo de IA y puede contener errores. Si encuentra un error, escriba a epiai.lab@gmail.com o [abra una incidencia en GitHub](https://github.com/Episode-lab/TradingView-Edge-Pack/issues) e indique dónde está.
>
> Si esta traducción y el texto en inglés difieren, prevalece el texto en inglés.
