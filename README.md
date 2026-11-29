# Météoptimiste — v1

PWA statique : 4 fichiers, aucun serveur ni clé d'API.

## Mise en ligne
Dépose `index.html`, `manifest.webmanifest`, `sw.js` et `icon.svg` sur n'importe quel hébergement HTTPS
(GitHub Pages, Netlify, ton hébergeur habituel…). En HTTPS, l'appli s'installe sur l'écran d'accueil du téléphone.

## À régler
- `APP_LINK` en haut du script (index.html) : l'adresse affichée dans le sceau et sous la carte partagée.
- `DEFAULT_PLACE` : le lieu affiché à la première ouverture.

## Données
Météo et recherche de lieux : Open-Meteo (gratuit, sans clé, mention CC BY 4.0 en pied de page).
Lieux et « Ma météo » sont enregistrés sur l'appareil (localStorage).
