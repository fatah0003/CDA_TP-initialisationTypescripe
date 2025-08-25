PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> npm init -y
npm : Impossible de charger le fichier C:\Program Files\nodejs\npm.ps1, car l’exécution de scripts est désactivée sur ce système. Pour plus d’informations, consultez about_Execution_Policies à l’adresse 
https://go.microsoft.com/fwlink/?LinkID=135170.
Au caractère Ligne:1 : 1
+ npm init -y
+ ~~~
    + CategoryInfo          : Erreur de sécurité : (:) [], PSSecurityException
    + FullyQualifiedErrorId : UnauthorizedAccess
PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> npm init -y
Wrote to E:\Formation CDA\Cours\22-TypeScript\exercice 2\package.json:
{
  "name": "exercice-2",
  "version": "1.0.0",
  "main": "index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> npm init -y
Wrote to E:\Formation CDA\Cours\22-TypeScript\exercice 2\package.json:
{
  "name": "exercice-2",
  "version": "1.0.0",
  "main": "index.js",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [],
  "author": "",
}


PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> npm install i -D typescript

added 2 packages, and audited 3 packages in 3s

found 0 vulnerabilities

Created a new tsconfig.json                                                                                             
                                                                                                                     TS 
You can learn more at https://aka.ms/tsconfig
PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> node dist/index.js
Hello, Fatah
PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> npm install --save-dev rimraf

added 41 packages, and audited 44 packages in 8s
14 packages are looking for funding
  run `npm fund` for details

found 0 vulnerabilities
PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> npm run build

> exercice-2@1.0.0 build
> tsc

PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> npm run start

> exercice-2@1.0.0 start
> node dist/index.js

Hello, Fatah
PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> npm run clean

> exercice-2@1.0.0 clean
> rimraf dist

PS E:\Formation CDA\Cours\22-TypeScript\exercice 2> 




Réponsesd aux questions :
Pourquoi installe-t-on TypeScript comme dépendance de développement et non comme dépendance “classique” ?
On utilsie typescript seulement en dev pour compiler.

Quelle est l’utilité de npx par rapport à une installation globale d’outils ?
pour utilsert npm que sur le projet.


Pourquoi ne pas utiliser rm -rf pour nettoyer un dossier dans un projet partagé entre plusieurs OS ?
rm -rf ne marche pas sur windows