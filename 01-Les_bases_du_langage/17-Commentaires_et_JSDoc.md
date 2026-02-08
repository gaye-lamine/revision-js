# Commentaires et JSDoc

Bien commenter son code est crucial pour le rendre compréhensible par les autres (et par soi-même dans 6 mois !).

## Commentaires classiques

```javascript
// Ceci est un commentaire sur une ligne

/*
   Ceci est un commentaire
   sur plusieurs lignes
*/

const x = 10; // On peut mettre un commentaire après le code
```

## JSDoc

JSDoc est un standard pour documenter le code JavaScript. Il permet de générer une documentation automatique et offre une excellente autocomplétion dans les éditeurs comme VS Code.

Démarre par `/**`.

### Documenter une fonction

```javascript
/**
 * Calcule la surface d'un rectangle.
 * 
 * @param {number} longueur - La longueur du rectangle.
 * @param {number} largeur - La largeur du rectangle.
 * @returns {number} La surface calculée.
 */
function surfaceRectangle(longueur, largeur) {
    return longueur * largeur;
}
```

### Documenter un type

```javascript
/**
 * Représente un utilisateur.
 * @typedef {Object} User
 * @property {string} name - Le nom de l'utilisateur.
 * @property {number} age - L'âge de l'utilisateur.
 * @property {boolean} [isAdmin] - (Optionnel) Est-il administrateur ?
 */

/**
 * Crée un nouvel utilisateur.
 * @param {string} name
 * @returns {User}
 */
function createUser(name) {
    return { name, age: 0 };
}
```

Grâce à JSDoc, en survolant `surfaceRectangle` ailleurs dans le code, VS Code affichera la description et les types attendus. C'est très puissant !
