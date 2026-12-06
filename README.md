# DJ KREOBASS

Site officiel de DJ KREOBASS, DJ animateur « all styles » à Chartres (Eure-et-Loir, Centre-Val de Loire).

Site statique hébergé sur GitHub Pages : aucun serveur, aucune base de données, aucun cookie.

## Structure

- `index.html` : page d'accueil
- `mentions-legales.html`, `confidentialite.html` : pages légales
- `assets/css/style.css` : styles
- `assets/js/script.js` : interactions (configurateur, platines, formulaire)
- `assets/fonts/` : polices Anton et Archivo
- `data/data.json` : mixes, formules et options de tarifs
- `sitemap.xml`, `robots.txt` : référencement
- `manifest.json`, `service-worker.js` : installation sur mobile

## Modifier le contenu

Les mixes, formules et options se modifient dans `data/data.json`, sans toucher au HTML.

- `mixes[]` : `title`, `genre`, et soit `soundcloud_url`, soit `audio_url` (fichier dans `assets/audio/`).
- `pricing[].basePrice` et `pricingOptions[].price` : laissés à `0`, le site affiche « Sur devis ».
- `pricingOptions[].photo` : chemin d'une photo (ex. `assets/images/options/eclairage.jpg`), sinon une icône s'affiche.
- Les `id` des formules (`wedding`, `birthday`, `corporate`, `bar`) doivent rester alignés sur le formulaire de contact.

## Formulaire de contact

Le formulaire ne stocke rien : il prépare le message et l'ouvre dans WhatsApp ou dans la messagerie du visiteur.
Le numéro et l'adresse e-mail sont définis en haut de `initContactForm` dans `assets/js/script.js`.

## Nom de domaine

Si un nom de domaine est acheté, remplacer `https://thrax28700.github.io/djkreobass/` par la nouvelle adresse dans
`index.html` (balises `canonical`, `og:` et données structurées), `mentions-legales.html`, `confidentialite.html`,
`sitemap.xml` et `robots.txt`, puis ajouter le domaine dans Settings → Pages du dépôt GitHub.
