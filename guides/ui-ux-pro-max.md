# UI/UX Pro Max

- Source et instructions : https://github.com/nextlevelbuilder/ui-ux-pro-max-skill
- Versions : https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/releases

## Installation

À la racine du projet cible, choisir une commande :

```bash
npx ui-ux-pro-max-cli init --ai claude
npx ui-ux-pro-max-cli init --ai codex
npx ui-ux-pro-max-cli init --ai cursor
npx ui-ux-pro-max-cli init --ai windsurf
```

Il ne faut exécuter que la ligne correspondant à son outil. L'option alternative consiste à installer la CLI `npm install -g ui-ux-pro-max-cli`, puis à lancer `uipro init --ai <assistant>`. Python 3 est nécessaire pour les scripts de recherche. Certains installateurs ont des options de portée et de prévisualisation différentes selon la version : vérifier le README.

## Exemple

> Utilise UI/UX Pro Max pour proposer un design system d'une plateforme de gestion des paiements Mobile Money. Les utilisateurs travaillent sur desktop et parfois sur mobile. Priorise la recherche de transactions, les états, le contraste, la localisation fr-CI et les montants FCFA. Présente les choix et leurs raisons sans modifier le code avant validation.

Consigne les décisions retenues dans DESIGN.md. Évite d'appliquer aveuglément toutes les recommandations : les besoins métier, les contraintes de l'équipe et les tests d'usage doivent guider les choix.
