# Utiliser NPM (Node Package Manager)

NPM est l'outil qui gère les dépendances de votre projet.

## Commandes essentielles

### `npm init`
Initialise un fichier `package.json` à la racine. (Utilisez `npm init -y` pour tout accepter par défaut).
Le `package.json` est la carte d'identité de votre projet.

### `npm install <package>` (ou `npm i`)
Installe une bibliothèque et l'ajoute aux dépendances (`dependencies`). Créé un dossier `node_modules` (NE JAMAIS MODIFIER CE DOSSIER !).

Exemple : `npm i lodash`

### `npm install <package> --save-dev` (ou `npm i -D`)
Installe une dépendance de développement (utile seulement pour coder/tester, pas en production).
Exemple : `npm i -D nodemon` (redémarre le serveur automatiquement).

### `npm install`
Si vous récupérez le projet de quelqu'un (qui n'a pas inclus `node_modules`, ce qui est la norme), cette commande lit le `package.json` et installe tout ce qu'il faut.

### Scripts NPM
Dans `package.json`, section `"scripts"`.

```json
"scripts": {
  "start": "node index.js",
  "dev": "nodemon index.js",
  "test": "echo \"Error: no test specified\" && exit 1"
}
```

Pour lancer : `npm run dev` ou `npm start`.
