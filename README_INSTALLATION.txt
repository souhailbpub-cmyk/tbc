# 24H SANS TABAC — version 1.0

## Contenu
- `index.html` : application.
- `manifest.webmanifest` : configuration installable PWA.
- `sw.js` : cache hors ligne.
- `icon-192.png` et `icon-512.png` : icônes.

## Installation iPhone (sans App Store)
Une PWA doit être servie depuis une adresse HTTPS. Le plus simple est GitHub Pages :
1. Crée un dépôt GitHub public nommé `24h-sans-tabac`.
2. Envoie les 5 fichiers de ce dossier à la racine du dépôt.
3. Dans Settings > Pages, choisis `Deploy from a branch`, branche `main`, dossier `/root`, puis Save.
4. Attends la publication et ouvre l'URL `https://TON-PSEUDO.github.io/24h-sans-tabac/` dans Safari sur l'iPhone.
5. Appuie sur Partager > Sur l'écran d'accueil > Ajouter.
6. Ouvre l'icône installée, règle l'heure de ta dernière cigarette et autorise les notifications si iOS les propose.

Important iOS : cette PWA ne peut pas garantir une notification automatique toutes les heures lorsque l'app est fermée ou suspendue. Les rappels de cette version fonctionnent lorsque l'application est ouverte et active. Les notifications push en arrière-plan nécessitent un service push distant ou une application native.

## Installation Android
Publie la même version HTTPS, ouvre l'URL dans Chrome > menu ⋮ > Installer l'application / Ajouter à l'écran d'accueil. Le support des notifications varie selon le navigateur et les réglages d'économie de batterie.

## Données et calculs
Les paramètres sont stockés dans le stockage local du navigateur. Prix : 40 DH / paquet de 20, donc 2 DH par cigarette. Économie et cigarettes évitées estimées sur 15 cigarettes/jour. L'app n'envoie aucune donnée à un serveur.

## Limites médicales
Les jalons sont indicatifs, basés sur les repères de santé publique. Ils ne prédisent pas les résultats individuels et ne remplacent pas un avis médical. Les délais peuvent varier.
