# Structure du dépôt

Fichiers et dossiers clés
- index.html — page principale (SPA).
- style.css — styles CSS.
- script.js — logique JavaScript (chargement, filtres, favoris, modal, formulaire).
- data.json — exemples de logements.
- docs/ — documentation (wiki en Markdown).
- LICENSE.txt, .gitignore, .editorconfig, .gitattributes, 404.html

Sections principales dans index.html
- #accueil — hero, recherche rapide, stats, features.
- #logements — filtres et grille de listings.
- #favoris — grille des favoris.
- #contact — coordonnées + formulaire.
- #detail-modal — modal pour détail d'un logement.

Fonctions utiles dans script.js (repères)
- loadData() — charge data.json.
- setActivePage() — navigation SPA.
- applyFilters() — applique les filtres sélectionnés.
- renderListings() — rend la grille principale.
- renderFavorites() — rend la grille des favoris.
- showDetail() / closeDetail() — modal de détail.
- initContactForm() — gestion du formulaire de contact.