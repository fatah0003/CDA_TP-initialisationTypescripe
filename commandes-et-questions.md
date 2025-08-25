npm init -y
npm install i -D typescript
npx tsc --init

décommenter dans tconfig.json
    "rootDir": "./src",
    "outDir": "./dist",
    

npx tsc

dans package.json on ajoute 
    "build": "tsc",
    "start": "node dist/index.js",
    "clean": "rimraf dist"





Réponsesd aux questions :
Pourquoi installe-t-on TypeScript comme dépendance de développement et non comme dépendance “classique” ?
On utilsie typescript seulement en dev pour compiler.

Quelle est l’utilité de npx par rapport à une installation globale d’outils ?
pour utilsert npm que sur le projet.


Pourquoi ne pas utiliser rm -rf pour nettoyer un dossier dans un projet partagé entre plusieurs OS ?
rm -rf ne marche pas sur windows