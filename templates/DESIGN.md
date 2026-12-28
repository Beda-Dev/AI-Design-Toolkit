# Design system — [Nom du produit]

> Modèle à personnaliser. Ne pas implémenter les exemples comme s'il s'agissait de décisions validées.

## 1. Produit et contexte
- Public cible : [rôles, expertise et contraintes]
- Tâches prioritaires : [actions]
- Supports : [desktop, mobile, tablette]
- Langues, devise et conventions locales : [ex. fr-CI, XOF/FCFA]
- Direction visuelle : [ex. sobre, précise, orientée données]
- Références autorisées : [principes d'inspiration, pas de copie d'interface]
- À éviter pour ce produit : [anti-références justifiées]

## 2. Tokens
Définir une source unique (CSS variables, thème ou fichier de tokens existant).

| Token | Valeur validée | Usage |
| --- | --- | --- |
| background | [à définir] | Fond d'application |
| surface | [à définir] | Surfaces |
| foreground | [à définir] | Texte principal |
| muted-foreground | [à définir] | Texte secondaire |
| border | [à définir] | Séparateurs |
| primary | [à définir] | Action principale |
| success / warning / danger / info | [à définir] | États sémantiques |
| focus-ring | [à définir] | Focus clavier |

- Polices, tailles, hauteurs de ligne et graisses : [à définir].
- Espacements et dimensions de contrôle : [à définir].
- Rayons et ombres : [à définir].
- Breakpoints et largeur de contenu : [à définir].
- Mouvement et reduced-motion : [à définir].
- Mode sombre (si pris en charge) : [à définir].

## 3. Composants
- Boutons : variantes primaire, secondaire, danger ; états focus, disabled et loading.
- Formulaires : libellé visible, aide utile, erreurs proches du champ, validation côté serveur.
- Tables : colonnes, alignement numérique, tri, filtre, pagination, état vide et mobile.
- Badges : réserver aux statuts utiles ; texte explicite et pas de couleur seule.
- Cartes : utiliser pour regrouper une information distincte, éviter l'imbrication décorative.
- Dialogues : réserver aux décisions ou interactions qui justifient une interruption.
- Navigation : localisation claire, accès clavier, choix portables sur mobile.

## 4. Règles métier et UX
- Actions principales par page : [à définir].
- Permissions et visibilité : [à définir].
- Formatages et arrondis financiers : [à définir].
- Confirmations et actions irréversibles : [à définir].
- États de réseau et récupération : [à définir].

## 5. Accessibilité et tests
- Viser WCAG 2.2 AA quand applicable ; vérifier contrastes, clavier, focus et labels.
- Tester zoom, tailles d'écran, contenus longs et préférence de mouvement réduit.
- Vérifier les parcours critiques et tous leurs états.
- Ne pas annoncer une conformité sans audit adéquat.

## 6. Gouvernance
- Références au thème et aux composants : [chemins]
- Owner / validation : [à définir]
- Comment documenter un nouveau token ou composant : [à définir]
- Dernière révision : [date]
