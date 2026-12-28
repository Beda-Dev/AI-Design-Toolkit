# Checklist d'audit UI/UX

À utiliser page par page. Marquer N/A et justifier les critères non applicables. Une case validée suppose un examen réel, pas uniquement une impression sur une capture d'écran.

## Identité et cohérence
- [ ] Tokens et composants conformes au design system.
- [ ] Typographie lisible et hiérarchie cohérente.
- [ ] Couleurs et effets visuels justifiés par le produit.
- [ ] Pas de badge, icône, animation ou conteneur purement gratuit.
- [ ] Thèmes pris en charge cohérents.

## Composition et contenu
- [ ] Action principale et information prioritaire perceptibles.
- [ ] Éléments liés regroupés ; espacement entre groupes suffisant.
- [ ] Pas de cartes imbriquées ni de répétitions sans utilité.
- [ ] Densité adaptée au métier (comparaisons lisibles, espace non gaspillé).
- [ ] Libellés et titres précis ; aucun texte répétitif ou faux contenu présenté comme réel.
- [ ] Formats locaux et données longues correctement gérés.

## Interaction et accessibilité
- [ ] Navigation au clavier, focus visible, ordre logique.
- [ ] Noms accessibles des boutons et contrôles.
- [ ] Contraste suffisant ; couleur jamais seule porteuse d'information.
- [ ] Formulaires avec erreurs contextualisées, confirmation et validation appropriée.
- [ ] États vides, chargement, erreur, succès et accès refusé.
- [ ] Préférence reduced-motion respectée ; interactions tactiles utilisables.
- [ ] Modales justifiées et gestion correcte du focus.
- [ ] Mobile, desktop, zoom et débordements vérifiés.

## Qualité métier et technique
- [ ] Les règles métier, autorisations et contraintes de l'API restent intactes.
- [ ] Pas de données sensibles dans les logs, démonstrations ou captures.
- [ ] Actions importantes protégées contre les doubles déclenchements.
- [ ] Formats financiers, statuts et erreurs vérifiés le cas échéant.
- [ ] Composants réutilisés et variantes centralisées lorsque pertinent.
- [ ] Tests, lint et typecheck exécutés lorsque disponibles.
- [ ] Aucune régression de parcours critique observée.

## Rapport de sortie
| Page | Constat | Priorité | Preuve | Correction | Statut |
| --- | --- | --- | --- | --- | --- |
| [page] | [défaut] | P0–P3 | [preuve] | [action] | [ouvert] |

Consigner séparément les tests non réalisés, les limites et les décisions à valider. Cette checklist ne constitue pas une certification de conformité.
