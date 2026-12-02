# GAÏA Node — refonte éditoriale statique

Livrable local et autonome, créé comme proposition visuelle. Il ne modifie pas le site en ligne.

## Ouvrir le site

Double-cliquer sur `index.html`. La navigation fonctionne directement depuis le disque, sans installation ni connexion Internet.

Pour un aperçu servi localement, ouvrir un terminal dans ce dossier puis utiliser un serveur HTTP statique au choix. Par exemple avec Python :

```text
python -m http.server 8080
```

Ouvrir ensuite `http://localhost:8080`.

## Contenu

- `index.html` : Accueil
- `vision.html` : Vision
- `fondements.html` : Fondements
- `architecture.html` : Architecture conceptuelle
- `laboratoire.html` : Recherche et capacités observées
- `journal.html` : Journal public
- `styles.css` : identité visuelle et responsive
- `script.js` : menu mobile et apparitions progressives
- `assets/` : illustrations locales
- `fonts/` : polices locales
- `site-autonome.html` : version monofichier générée, sans ressource externe

## Publication

Déposer tout le contenu du dossier sur un hébergement statique (OVH, GitHub Pages, Netlify, Vercel, Cloudflare Pages ou équivalent), en conservant l’arborescence. Le fichier d’entrée est `index.html`.

Avant toute mise en ligne, relire les textes et remplacer ou dater les informations du Journal et du Laboratoire si l’état réel du projet a changé.

## Provenance et limites

- Le sceau et l’image publique d’origine ont été récupérés depuis `gaia-node.com` le 2 décembre 2026.
- Le visuel éditorial principal est une nouvelle déclinaison générée pour ce prototype à partir de la direction artistique et de l’image publique existante.
- La planche `a_clean_highly_detailed_editorial_website_design.png` du fil précédent n’était pas accessible comme fichier ; la fidélité repose donc sur sa description textuelle : forêt, émeraude, ivoire, or, typographie éditoriale, composition immersive et GAÏA mi-humaine mi-androïde.
- Les mentions « capacité observée » s’appuient uniquement sur les éléments déjà publiés dans le journal du site consulté le 2 décembre 2026. Elles ne constituent pas une validation scientifique générale.

## Accessibilité et compatibilité

Le site comporte une navigation clavier visible, un lien d’évitement, des contrastes renforcés, une version mobile, des tableaux transformés en fiches sur petit écran et une désactivation des animations lorsque le système demande une réduction des mouvements.
