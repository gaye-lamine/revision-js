# Découverte de Vite

Vite est l'outil de build standard aujourd'hui. Il est extrêmement rapide comparé à Webpack.

## Créer un projet avec Vite

Ouvrez un terminal et tapez :

```bash
npm create vite@latest
```

1.  Donnez un nom au projet (ex: `mon-projet`).
2.  Choisissez le framework (`Vanilla` pour du JS pur, ou `React`, `Vue`...).
3.  Choisissez la variante (`JavaScript` ou `TypeScript`).

## Lancer le serveur de développement

```bash
cd mon-projet
npm install
npm run dev
```

Vite lance un serveur local (souvent `http://localhost:5173`). Chaque modification de fichier rechargera la page instantanément (HMR - Hot Module Replacement).

## Structure des fichiers
*   `index.html` : Le point d'entrée. Il inclut `<script type="module" src="/main.js"></script>`.
*   `main.js` : Votre code JS principal.
*   `style.css` : Vos styles globaux.
*   `package.json` : Liste des dépendances et scripts.

## Construire pour la production

```bash
npm run build
```

Cela génère un dossier `dist/` avec vos fichiers optimisés, prêts à être mis en ligne (sur Vercel, Netlify, etc.).
