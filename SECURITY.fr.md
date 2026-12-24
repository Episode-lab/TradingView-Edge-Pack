[English](SECURITY.md) · [Русский](SECURITY.ru.md) · [Українська](SECURITY.uk.md) · [Deutsch](SECURITY.de.md) · **Français** · [Türkçe](SECURITY.tr.md) · [Español](SECURITY.es.md)

# Politique de sécurité

## Ce que font ces scripts

- Ce sont des indicateurs Pine Script v6. Ils s'exécutent uniquement dans TradingView.
- D'eux-mêmes, ils ne stockent pas vos données, n'utilisent pas de clés API et n'envoient de données nulle part.
- E2A et E8S peuvent formater les messages d'alerte en JSON. Si vous reliez une alerte TradingView à un webhook, c'est vous qui décidez où va ce texte. Vérifiez d'abord le service destinataire.
- Ils importent des bibliothèques TradingView publiques (`liquid-trader/ErrorFunctions`, `TradingView/Color`) et des flux de données publics fournis par TradingView.

## Signaler une vulnérabilité

Si vous trouvez un problème qui pourrait nuire aux utilisateurs, ouvrez un ticket intitulé « Security » et décrivez-le **sans** détails d'exploitation ni données privées.
Les mainteneurs répondront et pourront déplacer la discussion vers un canal privé.

## Versions prises en charge

Seule la version actuelle de la branche `main` est prise en charge.

## Limites

Les scripts sont destinés à un usage personnel et à la recherche. Ils ne constituent pas un conseil financier et ne garantissent aucun résultat. Voir `DISCLAIMER.fr.md`.

> **À propos de la traduction.** Cette page a été traduite par un modèle d'IA et peut contenir des erreurs. Si vous remarquez une erreur, écrivez à epiai.lab@gmail.com ou [ouvrez un ticket sur GitHub](https://github.com/Episode-lab/TradingView-Edge-Pack/issues) en indiquant l'endroit concerné.
>
> En cas de divergence entre cette traduction et le texte anglais, le texte anglais prévaut.
