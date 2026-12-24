# TradingView Edge Pack: suite de indicadores Pine Script v6

![Pine Script v6](https://img.shields.io/badge/Pine_Script-v6-E8761F) ![Platform](https://img.shields.io/badge/platform-TradingView-2d2d2d) ![Scripts](https://img.shields.io/badge/scripts-8-E8761F) ![License](https://img.shields.io/badge/license-MPL--2.0-2d2d2d) ![Not financial advice](https://img.shields.io/badge/not-financial_advice-8a8a8a)

**TradingView Edge Pack es una suite gratuita de indicadores Pine Script v6 y un conjunto de herramientas de análisis de gráficos para TradingView, creada para gráficos de criptomonedas.** Incluye 8 indicadores de [Episode Lab](https://github.com/Episode-lab). Cada script es una herramienta de contexto para el gráfico. Ninguno es un sistema de trading completo. Temas que cubre: reversión, flujo de órdenes y footprint, order blocks, zonas de soporte y resistencia, zonas de oferta y demanda, niveles de liquidez y de liquidación, presión multitemporal, paneles macro y planes de operación con stop-loss y take-profit.

*Palabras clave: indicadores de TradingView, Pine Script v6, suite de indicadores Pine Script, TradingView Edge Pack, ChartMaster Toolkit, herramientas de análisis de gráficos, análisis técnico, medias móviles, soporte y resistencia, zonas de oferta y demanda, flujo de órdenes, liquidez, trading de criptomonedas.*

**Aviso legal.** Estos scripts se ofrecen para uso personal y para investigación. No son asesoramiento financiero. No garantizan ganancias. Las estadísticas o resultados que muestran se calculan con datos históricos. Los resultados pasados no garantizan resultados futuros, y las condiciones del mercado pueden cambiar. Además, TradingView puede objetar algunos scripts por su carga sobre el motor de gráficos. Úselos bajo su propia responsabilidad.

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Türkçe](README.tr.md) · **Español**

## Qué analizan los indicadores

| Análisis | Qué significa en este paquete | Scripts |
|---|---|---|
| Medias móviles y suavizado | SMA, EMA, RMA (Wilder), ALMA y la regresión lineal suavizan las lecturas de momentum, volumen y presión. | E1R, E2A, E3P, E4B, E5L, E6N, E8S |
| Momentum y osciladores | Un estado de momentum estirado con una línea de activación (cruce al alza y a la baja), además de RSI y MFI dentro del panel de presión. | E1R, E3P |
| Volatilidad y estadística | Desviación estándar, ATR, lecturas de tipo probabilístico del volumen y del rango, curtosis y una lectura de memoria de régimen (persistente o de reversión a la media). | E2A, E3P, E4B, E5L, E6N |
| Análisis de volumen | Volumen inusual frente al rango. Separa los eventos de expansión de los eventos de absorción. | E2A, E4B |
| Soporte y resistencia, zonas de oferta y demanda | Zonas construidas a partir de puntos de giro (swing) confirmados. Cada zona recibe una puntuación según la reacción del precio, el contexto de volumen, los toques y la antigüedad. Rupturas y retests de las zonas. | E8S, E6N |
| Order blocks y estructura de mercado | Zonas estructurales y order blocks en un solo panel de contexto. | E6N |
| Flujo de órdenes | Equilibrio entre mercados spot y de perpetuos: dominance (dominio), climax (clímax), absorption (absorción) e ignition (ignición). El footprint nativo es opcional y requiere un plan de pago de TradingView. | E4B, E6N |
| Liquidez | Zonas de densidad de liquidaciones alrededor de pivotes confirmados, con los estados: magnet (imán), testing (prueba), absorption (absorción), loaded (cargado). | E5L, E6N |
| Presión multitemporal y correlación | Una puntuación de presión por marco temporal, correlación con BTC y ETH y una puntuación de tipo sentimiento. | E3P, E6N |
| Régimen macro | Tipo de interés, inflación, rendimiento real, deuda, PIB y M2 combinados en una sola puntuación de riesgo de 0 a 100. | E7M |
| Plan de operación y alertas | Setups BUY y SELL con líneas de entrada, stop-loss y take-profit. Alertas para toda la vida de un setup. Las estadísticas proceden solo de simulación histórica. | E8S |

## Scripts

| ID | Nombre | Tipo | Qué hace |
|---|---|---|---|
| [E1R](docs/E1R.md) | Episode 1: Reversal | Superposición | Marca posibles momentos de reversión en una vela cerrada. Combina un estado de momentum estirado, una transición de la línea de activación y un filtro de presión direccional. |
| [E2A](docs/E2A.md) | Episode 2: Statistical Density | Panel separado | Detecta un comportamiento inusual del volumen y del rango. Separa los eventos de tipo expansión de los eventos de tipo absorción. |
| [E3P](docs/E3P.md) | Episode 3: Pressure | Panel en superposición | Panel de presión multitemporal con contexto de correlación BTC/ETH. |
| [E4B](docs/E4B.md) | Episode 4: Balance | Panel en superposición | Equilibrio del flujo de órdenes entre mercados spot y de perpetuos: estados dominance (dominio), climax (clímax), absorption (absorción) e ignition (ignición). El footprint nativo está desactivado por defecto. El uso completo del footprint requiere un plan de pago de TradingView. |
| [E5L](docs/E5L.md) | Episode 5: Liquidity Density | Superposición | Mapea las zonas de densidad de liquidaciones alrededor de pivotes confirmados y sigue su estado: magnet (imán), testing (prueba), absorption (absorción), loaded (cargado). El footprint nativo está desactivado por defecto. El uso completo del footprint requiere un plan de pago de TradingView. |
| [E6N](docs/E6N.md) | Episode 6: Narrative | Panel en superposición | Un panel de contexto que combina el flujo entre exchanges, zonas estructurales, comportamiento de la liquidez y presión multitemporal. Funciona solo con un plan de pago de TradingView. |
| [E7M](docs/E7M.md) | Episode 7: Macro | Panel en superposición | Panel de régimen macro: tipo de interés, inflación, rendimiento real, deuda, PIB y M2, con una sola puntuación de riesgo de 0 a 100. |
| [E8S](docs/E8S.md) | Episode 8: Setup | Superposición | Marca setups BUY y SELL a partir de zonas de oferta y demanda confirmadas. Dibuja un plan de operación y envía alertas durante toda la vida de un setup. |

Cada script tiene una página en [`docs/`](docs/) con su lógica, sus parámetros, sus alertas y sus límites.

## Cómo instalar un script

1. Abra TradingView y abra un gráfico.
2. Abra el **Pine Editor** en la parte inferior del gráfico.
3. Abra el archivo del script en `scripts/` y copie todo su texto.
4. Pegue el texto en un script nuevo del Pine Editor.
5. Haga clic en **Add to chart**.

No edite el texto antes de la primera prueba. Use un gráfico de velas estándar. Otros tipos de gráfico pueden distorsionar los precios históricos.

## Requisitos de plan

- E4B y E5L: el footprint nativo está desactivado por defecto. El uso completo del footprint requiere un plan de pago de TradingView.
- E6N: funciona solo con un plan de pago de TradingView.
- Los demás scripts funcionan con un plan gratuito. Los planes gratuitos limitan el número de indicadores en un mismo gráfico.

## Capturas de pantalla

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


## Privacidad y seguridad

Los scripts se ejecutan dentro de TradingView. No envían datos a ningún servidor nuestro. Los mensajes de alerta que crean algunos scripts van solo adonde usted los envíe en su propia configuración de alertas de TradingView. Lea el código antes de usar cualquier script, sea nuestro o no.

## Licencia y créditos

Mozilla Public License 2.0. Consulte [LICENSE](LICENSE).
E7M lleva su propia cabecera: la reutilización o los forks deben acreditar a "Dev0880" y "X-Trend" y conservar el crédito del pie.
Los scripts importan bibliotecas públicas: `liquid-trader/ErrorFunctions` y `TradingView/Color`.

Autor: Dev0880 en TradingView.

> **Sobre la traducción.** Esta página fue traducida por un modelo de IA y puede contener errores. Si encuentra un error, escriba a epiai.lab@gmail.com o [abra una incidencia en GitHub](https://github.com/Episode-lab/TradingView-Edge-Pack/issues) e indique dónde está.
