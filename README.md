# Scratch Player

Scratch Player est une application web installable (PWA) pour lancer et utiliser des projets Scratch dans une interface adaptée au navigateur et aux appareils tactiles.

## Utilisation

Publiez les fichiers du dépôt sur un hébergement web statique, puis ouvrez le site dans un navigateur moderne. L’interface et les composants d’exécution Scratch sont fournis dans le dépôt ; aucun processus serveur Node.js n’est requis pour servir les fichiers.

## Fichiers

- `index.html` : interface du lecteur
- `scratch-vm.js`, `scratch-render.js`, `scratch-storage.js`, `scratch-svg-renderer.js` et `scratch-audio.js` : composants du lecteur Scratch
- `manifest.webmanifest` et `sw.js` : métadonnées PWA et service worker
- `vercel.json` : configuration de déploiement Vercel
