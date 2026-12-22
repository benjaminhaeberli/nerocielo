# Nerocielo

Site vitrine de Nerocielo, l'astrologie psychologique d'Alyssa Richard. Brouillon de travail, retravaillé avec elle.

## Stack
- HTML/CSS pur pour l'instant (`index.html`, `css/style.css`). Pas de framework, pas de build. JS minimal (la lueur de la bougie).
- Kirby plus tard : chaque commentaire `<!-- bloc : … -->` dans `index.html` deviendra un bloc Kirby. Garder une section par bloc, avec son commentaire, et ne pas mélanger deux blocs dans une même section.
- Couleurs et polices en variables CSS, tout en haut de `css/style.css`. Passer par ces variables plutôt que par des valeurs en dur.

## Direction artistique
- Noir, violet et vert pour l'Ombre.
- Jaune (`--flamme`) réservé à la flamme et aux actions (boutons, liens d'action, signature). Ne pas l'utiliser comme simple couleur décorative.
- Gravures en lignes blanches (`img/*.png` transparents, SVG en trait `--os`).
- Titres en Goethe Fraktur (payante, pas encore dans `fonts/`) ; en attendant UnifrakturMaguntia. Texte en EB Garamond.

## Contenu
- Ne jamais inventer de tarifs, de durées ni de bio. Tout contenu manquant garde la classe `a-completer` (chercher « a-completer » dans `index.html`). On ne retire la classe qu'une fois le contenu validé par Alyssa.
- Site en français, typographie française (espaces insécables avant `? ! : ;`, apostrophes courbes).

## Publication
- GitHub Pages depuis `main` (racine), domaine `nerocielo.ch` via le fichier `CNAME`.
- Site en test : ne pas indexer. Garder `<meta name="robots" content="noindex,nofollow">` dans `index.html` et `robots.txt` (`Disallow: /`) tant que le site n'est pas lancé officiellement. Les retirer tous les deux le jour du lancement.
- Images : compresser avant de committer (WebP, ~100 Ko max) et retirer les métadonnées (EXIF, GPS).
