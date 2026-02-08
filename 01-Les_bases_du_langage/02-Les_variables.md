# Les Variables

Une variable est un espace de stockage nommé pour conserver des données.

## Déclaration

En JavaScript moderne (ES6+), on utilise principalement `const` et `let`. `var` est l'ancienne façon de faire et doit être évitée si possible.

### `const` (Constant)
Utilisé pour les valeurs qui ne seront **pas réassignées**. C'est la déclaration par défaut à privilégier.

```javascript
const nom = "Alice";
const pi = 3.14159;

// nom = "Bob"; // Erreur ! Impossible de réassigner une constante.
```

### `let`
Utilisé pour les variables dont la valeur peut changer.

```javascript
let age = 25;
age = 26; // Valide
```

### `var` (Obsolète)
À éviter. `var` a une portée de fonction (et non de bloc), ce qui peut causer des bugs inattendus.

```javascript
var vieux = "Je suis vieux";
```

## Nommage
*   Utiliser le **camelCase** : `maVariable`, `nombreDutilisateurs`.
*   Être descriptif : `prixTotal` est mieux que `p`.
*   Sensible à la casse : `age` et `Age` sont deux variables différentes.

## Types de données
JavaScript est *dynamiquement typé*, vous n'avez pas besoin de déclarer le type.

*   `String` (Chaîne de caractères) : `"Bonjour"`, `'Salut'`, `` `Hello` ``.
*   `Number` (Nombre) : `42`, `3.14`, `-10`.
*   `Boolean` (Booléen) : `true`, `false`.
*   `Null` : Valeur intentionnellement vide.
*   `Undefined` : Variable déclarée mais non initialisée.
*   `Object` : `{ nom: "Alice", age: 25 }`.
*   `Array` (Tableau) : `[1, 2, 3]`.

```javascript
const message = "Hello"; // String
const count = 10;        // Number
const isActive = true;   // Boolean
```
