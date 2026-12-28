# Installation

## Prérequis

- Un projet local versionné avec Git.
- Node.js et npm/npx pour les installateurs. Vérifier la version Node requise dans la documentation officielle de chaque outil ; le CLI skills peut nécessiter une version récente.
- Python 3 pour les recherches de UI/UX Pro Max.
- Un assistant compatible, installé et configuré.

## Choisir la portée

L'installation locale au projet est préférable : elle permet de vérifier les changements, de partager les conventions avec l'équipe et de limiter les permissions. Une installation globale peut être utile si tu utilises les mêmes règles partout.

Depuis la racine du **projet cible**, lance une seule installation à la fois :

| Besoin | Commande |
| --- | --- |
| Impeccable | `npx impeccable install` |
| Anthropic Frontend Design | `npx skills add anthropics/skills --skill frontend-design` |
| UI/UX Pro Max (Claude Code) | `npx ui-ux-pro-max-cli init --ai claude` |
| Vercel Guidelines | `npx skills add vercel-labs/agent-skills --skill web-design-guidelines` |

Pour les deux commandes utilisant le CLI skills, sélectionne l'assistant voulu dans le menu interactif. Voir [la documentation officielle du CLI](https://github.com/vercel-labs/skills).

UI/UX Pro Max accepte aussi `--ai codex`, `--ai cursor` ou `--ai windsurf`. Les chemins de configuration peuvent varier selon les versions : vérifie le résultat affiché par chaque installateur au lieu de déplacer manuellement les fichiers au hasard.

## Contrôle après installation

1. Inspecte `git status` et `git diff`. Les fichiers nouvellement créés peuvent nécessiter une lecture séparée.
2. Vérifie les scripts, les hooks, les permissions et les dépendances.
3. Redémarre l'assistant. Vérifie que la skill apparaît dans son catalogue ou ses commandes.
4. Teste sur un composant non critique, puis vérifie le résultat visuellement.
5. Ne valide aucun changement automatique sur un projet de production sans revue.

## Mise à jour

Impeccable documente `npx impeccable update`. Pour le CLI skills, consulte `npx skills --help` et la [référence officielle](https://github.com/vercel-labs/skills/blob/main/docs/commands.md). Pour UI/UX Pro Max, consulte son README avant de mettre à jour la CLI. Privilégie une version ou un commit revu pour les projets d'équipe.

## Sans installation

Tu peux consulter les SKILL.md depuis les sources officielles et utiliser les prompts de ce dépôt comme instructions textuelles. Cela ne donne pas automatiquement accès aux scripts, détecteurs ou autres fonctionnalités de la skill.
