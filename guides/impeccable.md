# Impeccable

- Source : https://github.com/pbakaus/impeccable
- Documentation : https://impeccable.style/docs/
- Catalogue anti-patterns : https://impeccable.style/slop/

## Installation

À la racine du projet cible :

```bash
npx impeccable install
```

Sélectionne les assistants et la portée désirés, inspecte les fichiers ajoutés et redémarre-les. Le projet propose aussi des archives par assistant sur son site officiel. Si tu utilises les hooks, vérifie leur contenu et n'approuve que ceux dont tu souhaites réellement l'exécution ; Codex peut demander une validation via /hooks.

## Utilisation

Claude Code : `/impeccable init`
Codex : `$impeccable init`

L'initialisation recueille le contexte produit. La commande document permet de consigner le système visuel. Vérifie les fichiers PRODUCT.md et DESIGN.md obtenus avant toute refonte.

| Commande | Usage |
| --- | --- |
| critique | Évaluer la composition et l'expérience |
| audit | Examiner qualité technique et accessibilité |
| distill | Retirer les éléments qui n'aident pas le parcours |
| polish | Corriger les détails visuels |
| layout | Ajuster la structure, les alignements et l'espacement |
| typeset | Régler l'échelle et la lisibilité typographiques |
| adapt | Adapter aux différentes tailles d'écran |
| harden | Traiter erreurs, débordements et cas limites |
| document | Consigner les conventions visuelles |
| extract | Extraire les motifs réutilisables |

Exemple dans Codex : `$impeccable critique la page Transactions`.

Pour une application de gestion, audite une page à la fois, hiérarchise les constats, puis demande la correction des problèmes sélectionnés. Préserve les règles métier, les composants existants et les autorisations.
