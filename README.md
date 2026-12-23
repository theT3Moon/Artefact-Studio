# Artéfact Studio

Éditeur HTML / CSS / JS autonome en un seul fichier, sans aucune dépendance externe, conçu pour une utilisation rapide et tactile sur mobile (PWA) comme sur ordinateur.

## Fonctionnalités

- **Mode Single-File** : idéal pour coller et exécuter un artefact HTML complet d'un seul bloc.
- **Mode séparé** : onglets dédiés `HTML`, `CSS` et `JS`.
- **Aperçu en direct** et **console JS intégrée**.
- **Pensé pour le tactile** : boutons **Coller** / **Copier** rapides et barre de symboles adaptée au mobile.
- **Hors-ligne & local-first** : sauvegarde des brouillons dans `localStorage`, export `.html` et fonctionnement 100 % hors connexion via Service Worker.

## Structure du dépôt

```text
artefact-studio/
├── index.html      # L'application Artéfact Studio
├── manifest.json   # Configuration PWA
├── sw.js           # Service Worker (cache hors-ligne)
├── icon-192.png    # Icône Android 192×192
├── icon-512.png    # Icône Android 512×512
└── README.md
