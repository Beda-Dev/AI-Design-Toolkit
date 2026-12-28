# AI-Design-Toolkit

Une sélection rigoureuse de compétences en conception assistée par IA, de prompts, de directives UI/UX et de ressources visant à éviter les contenus générés par IA de piètre qualité, à destination des développeurs frontend professionnels.

Ce dépôt centralise les outils et les méthodes pour concevoir des interfaces originales, utiles, accessibles et maintenables avec Claude Code, Codex, Cursor et Windsurf. Il est particulièrement adapté aux applications React, Next.js, Tailwind CSS et shadcn/ui.

## Les quatre ressources

| Ressource | Usage principal | Guide |
| --- | --- | --- |
| [Impeccable](https://github.com/pbakaus/impeccable) | Détecter les anti-patterns et améliorer une interface | [Installation et usage](guides/impeccable.md) |
| [Frontend Design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Choisir une direction visuelle intentionnelle | [Installation et usage](guides/frontend-design.md) |
| [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Concevoir une identité et un système de design | [Installation et usage](guides/ui-ux-pro-max.md) |
| [Web Design Guidelines](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) | Auditer l'ergonomie et l'accessibilité | [Installation et usage](guides/web-design-guidelines.md) |

## Exemples visuels : avant / après

Ces maquettes originales illustrent des choix de conception sur un produit fictif. Elles ne sont pas des captures de véritables applications ni des résultats de benchmark.

### Tableau de bord financier

![Comparaison entre cartes génériques et tableau de bord orienté transactions](examples/dashboard-avant-apres.png)

### Landing page

![Comparaison entre une promesse marketing générique et une présentation explicite du service](examples/landing-avant-apres.png)

[Lire les explications et les limites des exemples](examples/README.md).

## Démarrage rapide

1. Clone ce dépôt pour conserver les références et les modèles :
   `git clone https://github.com/Beda-Dev/AI-Design-Toolkit.git`
2. Ouvre **ton projet cible** et suis le [guide d'installation](guides/installation.md). Ne lance pas les installateurs dans ce dépôt de documentation, sauf si c'est volontaire.
3. Copie [DESIGN.md](templates/DESIGN.md) dans la racine du projet cible, renseigne ses décisions et enlève les exemples qui ne s'appliquent pas.
4. Donne à l'agent le [prompt anti-IA](prompts/anti-ai-ui.md), ou référence-le dans les instructions de ton projet.
5. Utilise la [checklist d'audit](audits/UI-UX-CHECKLIST.md) pour contrôler le rendu réel avant livraison.

## Flux de travail conseillé

- **Nouveau produit :** UI/UX Pro Max pour cadrer le design, puis Frontend Design ou Impeccable pour l'implémentation.
- **Application existante :** respecter d'abord le design system ; utiliser Impeccable pour critiquer, simplifier et améliorer une surface précise.
- **Avant livraison :** Vercel Web Design Guidelines, vérifications manuelles et tests de parcours.

Ne charge pas toutes les skills simultanément par défaut. Choisis celles qui répondent au besoin et traite les conflits avec les conventions déjà présentes.

## Documents réutilisables

- [Prompt anti-IA](prompts/anti-ai-ui.md) — instructions applicables à la conception ou la refonte.
- [Prompt d'audit](prompts/ui-audit.md) — revue priorisée sans modification automatique.
- [Modèle DESIGN.md](templates/DESIGN.md) — identité, tokens, composants, accessibilité.
- [Checklist UI/UX](audits/UI-UX-CHECKLIST.md) — critères de validation.

## Sécurité, maintenance et attribution

Les skills tierces restent dans leurs dépôts d'origine, sous leurs licences respectives. Ce toolkit fournit des liens officiels, des guides et des modèles originaux ; il ne redistribue pas les scripts ni les fichiers SKILL.md des projets tiers.

Inspecte les sources, les versions et les scripts avant installation. N'approuve aucun hook ou accès inattendu. Évite les installations globales non nécessaires et ne publie jamais de secrets, de données clients ou de captures d'écran sensibles.

Les commandes évoluent : les documentations officielles liées dans chaque guide font foi. Guides préparés le 28 décembre 2026 ; les commandes n'ont pas été exécutées sur ta machine.

## Objectif

Une UI n'est pas mauvaise parce qu'elle utilise Inter, des cartes ou des dégradés. Le problème est leur emploi automatique, sans rapport avec le métier, l'utilisateur ou l'identité du produit. L'expérience utilisateur prime sur la simple volonté de masquer une génération IA.
