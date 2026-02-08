# Comprendre l'écosystème JavaScript

JavaScript ne vient jamais seul. Il est entouré d'outils pour faciliter le développement.

## Node.js et NPM
*   **Node.js** : Environnement d'exécution JavaScript hors du navigateur (serveur, outils CLI).
*   **NPM (Node Package Manager)** : Le plus grand registre de paquets au monde. Permet d'installer des bibliothèques (ex: React, Lodash, Vite).

## Les Bundlers (Empaqueteurs)
Historiquement, on liait chaque fichier JS avec une balise `<script>`. C'est devenu ingérable.
Les bundlers (Webpack, Parcel, Rollup, Vite) prennent tous vos fichiers (JS, CSS, images) et les "empaquètent" en un ou plusieurs fichiers optimisés pour le navigateur.

Ils permettent de :
*   Utiliser la syntaxe `import / export` partout.
*   Minifier le code (le rendre plus léger).
*   Transpiler le code (voir Babel).

## Les Transpilers (Babel)
Le JavaScript évolue vite. Tous les navigateurs ne supportent pas les dernières nouveautés.
Babel transforme votre code "moderne" (ES6+) en code "ancien" (ES5) compatible avec les vieux navigateurs (comme Internet Explorer, RIP).

## Les Frameworks Frontend
Pour gérer des interfaces complexes, le DOM natif devient verbeux.
*   **React** : Développé par Facebook, le plus populaire.
*   **Vue.js** : Très apprécié pour sa simplicité.
*   **Angular** : Framework complet par Google.
*   **Svelte** : Compilation, pas de Virtual DOM.
