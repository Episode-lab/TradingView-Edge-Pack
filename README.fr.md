# TradingView Edge Pack : suite d'indicateurs Pine Script v6

![Pine Script v6](https://img.shields.io/badge/Pine_Script-v6-E8761F) ![Platform](https://img.shields.io/badge/platform-TradingView-2d2d2d) ![Scripts](https://img.shields.io/badge/scripts-8-E8761F) ![License](https://img.shields.io/badge/license-MPL--2.0-2d2d2d) ![Not financial advice](https://img.shields.io/badge/not-financial_advice-8a8a8a)

**TradingView Edge Pack est une suite d'indicateurs Pine Script v6 gratuite et une boîte à outils d'analyse de graphiques pour TradingView, conçue pour les graphiques crypto.** Elle contient 8 indicateurs d'[Episode Lab](https://github.com/Episode-lab). Chaque script est un outil de contexte pour le graphique. Aucun d'eux n'est un système de trading complet. Thèmes couverts : retournement, flux d'ordres et footprint, order blocks, zones de support et de résistance, zones d'offre et de demande, niveaux de liquidité et de liquidation, pression multi-timeframe, tableaux de bord macro, et plans de trade avec stop-loss et take-profit.

*Mots-clés : indicateurs TradingView, Pine Script v6, suite d'indicateurs Pine Script, TradingView Edge Pack, ChartMaster Toolkit, boîte à outils d'analyse de graphiques, analyse technique, moyennes mobiles, support et résistance, zones d'offre et de demande, flux d'ordres, liquidité, trading de crypto.*

**Avertissement.** Ces scripts sont fournis pour un usage personnel et pour la recherche. Ils ne constituent pas un conseil financier. Ils ne garantissent aucun profit. Les statistiques et les résultats qu'ils affichent sont calculés sur des données historiques. Les résultats passés ne garantissent pas les résultats futurs, et les conditions du marché peuvent changer. TradingView peut aussi faire objection à certains scripts en raison de leur charge sur le moteur de graphiques. Utilisez-les à vos propres risques.

[English](README.md) · [Русский](README.ru.md) · [Українська](README.uk.md) · [Deutsch](README.de.md) · **Français** · [Türkçe](README.tr.md) · [Español](README.es.md)

## Ce que les indicateurs analysent

| Analyse | Ce que cela signifie dans ce pack | Scripts |
|---|---|---|
| Moyennes mobiles et lissage | SMA, EMA, RMA (Wilder), ALMA et la régression linéaire lissent les lectures de momentum, de volume et de pression. | E1R, E2A, E3P, E4B, E5L, E6N, E8S |
| Momentum et oscillateurs | Un état de momentum étiré avec une ligne de déclenchement (croisement à la hausse et à la baisse), plus RSI et MFI dans le tableau de bord de pression. | E1R, E3P |
| Volatilité et statistiques | Écart type, ATR, lectures de type probabiliste du volume et de l'amplitude, kurtosis et une lecture de mémoire de régime (persistant ou à retour à la moyenne). | E2A, E3P, E4B, E5L, E6N |
| Analyse du volume | Volume inhabituel par rapport à l'amplitude. Elle sépare les événements d'expansion des événements d'absorption. | E2A, E4B |
| Support et résistance, zones d'offre et de demande | Zones construites à partir de points de swing confirmés. Chaque zone reçoit un score selon la réaction du prix, le contexte de volume, les contacts et l'ancienneté. Cassures et retests des zones. | E8S, E6N |
| Order blocks et structure de marché | Zones structurelles et order blocks dans un seul panneau de contexte. | E6N |
| Flux d'ordres | Équilibre entre les places spot et perpétuelles : dominance (dominance), climax (apogée), absorption (absorption) et ignition (amorçage). Le footprint natif est facultatif et nécessite un abonnement TradingView payant. | E4B, E6N |
| Liquidité | Zones de densité de liquidations autour de pivots confirmés, avec les états : magnet (aimant), testing (test), absorption (absorption), loaded (chargé). | E5L, E6N |
| Pression multi-timeframe et corrélation | Un score de pression par unité de temps, la corrélation avec BTC et ETH et un score de type sentiment. | E3P, E6N |
| Régime macro | Taux d'intérêt, inflation, rendement réel, dette, PIB et M2 combinés en un seul score de risque de 0 à 100. | E7M |
| Plan de trade et alertes | Setups BUY et SELL avec lignes d'entrée, de stop-loss et de take-profit. Alertes pour toute la durée de vie d'un setup. Les statistiques proviennent uniquement d'une simulation historique. | E8S |

## Scripts

| ID | Nom | Type | Ce qu'il fait |
|---|---|---|---|
| [E1R](docs/E1R.md) | Episode 1: Reversal | Superposition | Marque les moments de retournement possibles sur une bougie clôturée. Il combine un état de momentum étiré, une transition de la ligne de déclenchement et un filtre de pression directionnelle. |
| [E2A](docs/E2A.md) | Episode 2: Statistical Density | Panneau séparé | Repère un comportement inhabituel du volume et de l'amplitude. Il sépare les événements de type expansion des événements de type absorption. |
| [E3P](docs/E3P.md) | Episode 3: Pressure | Tableau de bord en superposition | Tableau de bord de pression multi-timeframe avec le contexte de corrélation BTC/ETH. |
| [E4B](docs/E4B.md) | Episode 4: Balance | Tableau de bord en superposition | Équilibre du flux d'ordres entre les places spot et perpétuelles : états dominance (dominance), climax (apogée), absorption (absorption) et ignition (amorçage). Le footprint natif est désactivé par défaut. L'usage complet du footprint nécessite un abonnement TradingView payant. |
| [E5L](docs/E5L.md) | Episode 5: Liquidity Density | Superposition | Cartographie les zones de densité de liquidations autour de pivots confirmés et suit leur état : magnet (aimant), testing (test), absorption (absorption), loaded (chargé). Le footprint natif est désactivé par défaut. L'usage complet du footprint nécessite un abonnement TradingView payant. |
| [E6N](docs/E6N.md) | Episode 6: Narrative | Tableau de bord en superposition | Un seul panneau de contexte qui combine le flux entre plusieurs bourses, les zones structurelles, le comportement de la liquidité et la pression multi-timeframe. Fonctionne uniquement avec un abonnement TradingView payant. |
| [E7M](docs/E7M.md) | Episode 7: Macro | Tableau de bord en superposition | Panneau de régime macro : taux d'intérêt, inflation, rendement réel, dette, PIB et M2, avec un seul score de risque de 0 à 100. |
| [E8S](docs/E8S.md) | Episode 8: Setup | Superposition | Marque les setups BUY et SELL à partir de zones d'offre et de demande confirmées. Dessine un plan de trade et envoie des alertes pour toute la durée de vie d'un setup. |

Chaque script a une page dans [`docs/`](docs/) avec sa logique, ses paramètres, ses alertes et ses limites.

## Comment installer un script

1. Ouvrez TradingView et ouvrez un graphique.
2. Ouvrez le **Pine Editor** en bas du graphique.
3. Ouvrez le fichier du script dans `scripts/` et copiez tout son texte.
4. Collez le texte dans un nouveau script de l'éditeur Pine Editor.
5. Cliquez sur **Add to chart**.

Ne modifiez pas le texte avant le premier test. Utilisez un graphique en bougies standard. Les autres types de graphiques peuvent fausser les prix historiques.

## Exigences d'abonnement

- E4B et E5L : le footprint natif est désactivé par défaut. L'usage complet du footprint nécessite un abonnement TradingView payant.
- E6N : fonctionne uniquement avec un abonnement TradingView payant.
- Les autres scripts fonctionnent avec un abonnement gratuit. Les abonnements gratuits limitent le nombre d'indicateurs sur un même graphique.

## Captures d'écran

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


## Confidentialité et sécurité

Les scripts s'exécutent dans TradingView. Ils n'envoient aucune donnée à un serveur qui nous appartient. Les messages d'alerte que créent certains scripts vont uniquement là où vous les envoyez dans vos propres paramètres d'alerte TradingView. Lisez le code avant d'utiliser un script, le nôtre ou celui d'un autre.

## Licence et crédits

Mozilla Public License 2.0. Voir [LICENSE](LICENSE).
E7M porte son propre en-tête : toute réutilisation ou tout fork doit mentionner "Dev0880" et "X-Trend" et conserver la mention de crédit en pied.
Les scripts importent des bibliothèques publiques : `liquid-trader/ErrorFunctions` et `TradingView/Color`.

Auteur : Dev0880 sur TradingView.

> **À propos de la traduction.** Cette page a été traduite par un modèle d'IA et peut contenir des erreurs. Si vous remarquez une erreur, écrivez à epiai.lab@gmail.com ou [ouvrez un ticket sur GitHub](https://github.com/Episode-lab/TradingView-Edge-Pack/issues) en indiquant l'endroit concerné.
