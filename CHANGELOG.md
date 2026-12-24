# Journal des modifications

Format inspiré de [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/). Versions datées.

## [1.0.1] — 2026-12-24

### Corrigé

- Contraste des textes secondaires (2,9 → 5 pour 1).
- Panneau de l'atelier et tableau comparatif utilisables au clavier, curseur PWM et logo nommés.

### Ajouté

- Contrôle d'accessibilité WCAG 2 A et AA (axe-core) après chaque geste des parcours de test.

## [1.0.0] — 2026-11-25

### Ajouté

- Sources découpées (`src/js`, `src/styles`, `src/vendor`) et build vers un fichier unique `dist/robotics-lab.html`.
- Tests d'intégrité (node:test) et parcours de bout en bout bureau et mobile (Playwright), CI GitHub Actions.
- Publication de la démonstration sur GitHub Pages.
- Documentation : architecture (modèles procéduraux, atelier, vérification), captures, sécurité, contribution, licence de three.js.

### Modifié

- En-tête HTML complet (description, couleur de thème, icône).
