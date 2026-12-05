# Site statique hors-ligne

<!-- bloc-github:debut -->
> 📦 **Dépôt GitHub de la collection « 200_Personnages »** — fichiers texte uniquement ; les médias restent sur le site.

- 🌐 **Site en ligne** : <https://filedn.eu/llN3kr5vmyEBPIWCwFj3O6h/200_Personnages/index.html>
- 💾 **En local** : copiez le dossier complet (avec les médias) et double-cliquez sur `index.html`.

## 📁 Contenu du dossier

| Dossier | Contenu (premier niveau) |
|---|---|
| racine | HTML : 1 · sous-dossiers (non versionnés) : 2 |
| `image/` | HTML : 4 · images : 200 |
| `musique/` | HTML : 1 · audio : 7 |

## 🚫 Ce que ce dépôt GitHub contient (et ne contient pas)

- Seuls les **fichiers texte** (HTML, CSS, JS, JSON, Markdown, TXT, scripts) de la racine et des sous-dossiers directs sont versionnés, 10 Mo maximum par fichier.
- **Ne sont pas versionnés** : images, audio, vidéos, polices, curseurs, PDF et ebooks, archives, exécutables, ainsi que tous les sous-dossiers de 2e niveau et plus.
- Un clone du dépôt ne contient donc pas les médias : la consultation complète se fait en ligne ou avec une copie locale du dossier.
<!-- bloc-github:fin -->


Ce dossier contient un site HTML/CSS/JS pur, navigable localement par double-clic sur `index.html`.

## Structure

- `index.html` : accueil racine et accès aux collections.
- `image/` : 200 média(s), 4 page(s) HTML générée(s).
  - `image/index.html`
  - `image/page-2.html`
  - `image/page-3.html`
  - `image/page-4.html`
- `musique/` : 7 média(s), 1 page(s) HTML générée(s).
  - `musique/index.html`

## Ouverture locale

Double-cliquer sur `index.html` à la racine. Le site fonctionne en `file://` sans serveur web.

## Fonctionnalités

- Trois menus centrés sur chaque page : menu principal, menu social et barre d’outils.
- Lightbox plein écran pour les images, fermeture avec Échap et navigation par flèches.
- Mode clair/sombre persistant via `localStorage["theme"]`.
- Cycle de 5 polices persistant via `localStorage["font-idx"]`.
- Lecteur Musique ouvert dans une fenêtre nommée `lecteurMusique`, réutilisée entre pages quand le navigateur le permet.
- Audio et vidéo avec lecteurs HTML5 natifs et `preload="none"`.

## Ressources externes

Les favicons et feuilles CSS distantes sont déclarées avec échec silencieux (`onerror="this.remove()"`). Le site reste utilisable hors-ligne grâce au CSS et au JS inline.

Audit pré-flight des scripts distants déclarés :

- `script.js` : verdict `drop+reason`. Le script ajoute du SVG avec `innerHTML`, ajoute des éléments par `appendChild`, installe un `MutationObserver` global non borné, ajoute un `<link rel="canonical">` et réécrit `document.title`. Il n’est pas inclus afin de respecter les règles JS du site généré.
- `menu.js` : verdict `drop+reason`. Exclu par défaut conformément au cahier des charges, car il a déjà été identifié comme écrasant le contenu de `<header>` avec `header.innerHTML`.
- `style.css`, `basedusite.css`, favicons, canonical : verdict `keep`; ressources non-JS, enrichissement optionnel seulement.

## Récapitulatif chiffré

- Médias indexés : 207
- Pages HTML produites : 6
- Collections : 2

## Notes de génération

La génération est déterministe : tris stables, chemins relatifs encodés et absence de valeur aléatoire ou datée dans les pages produites.
