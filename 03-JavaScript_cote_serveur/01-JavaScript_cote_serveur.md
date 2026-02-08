# JavaScript côté serveur (Node.js)

Jusqu'à 2009, JavaScript ne s'exécutait que dans le navigateur. Ryann Dahl a créé **Node.js**, qui permet d'utiliser le moteur V8 de Google Chrome directement sur un ordinateur ou un serveur.

## Qu'est-ce que Node.js ?
Ce n'est pas un langage ni un framework, c'est un **environnement d'exécution** (Runtime).

## Pourquoi utiliser Node.js ?
1.  **Un seul langage** : Frontend et Backend en JS.
2.  **Non-bloquant (Asynchrone)** : Très performant pour les I/O (lecture de fichiers, requêtes réseau).
3.  **Écosystème** : NPM est gigantesque.

## Différences avec le navigateur
*   Pas de `window` ni de `document` (DOM).
*   Accès au système de fichiers (`fs`).
*   Modules CommonJS (`require`) vs ES Modules (`import`). Node supporte maintenant les deux.
*   Variables globales spécifiques : `process`, `__dirname`, `__filename`.

```javascript
console.log("Hello from Node!");
console.log(process.platform); // Affiche l'OS (ex: darwin, win32)
```
