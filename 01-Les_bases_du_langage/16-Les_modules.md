# Les Modules (ES6)

Les modules permettent de découper le code en plusieurs fichiers, ce qui le rend plus maintenable et réutilisable.

## Exportation (`export`)

On peut exporter des variables, des fonctions ou des classes depuis un module.

### Export nommé
On peut avoir plusieurs exports nommés par fichier.

```javascript
// math.js
export const PI = 3.14159;

export function additionner(a, b) {
    return a + b;
}
```

### Export par défaut
Un seul export par défaut par fichier. Utile pour une classe ou une fonction principale.

```javascript
// User.js
export default class User {
    constructor(nom) {
        this.nom = nom;
    }
}
```

## Importation (`import`)

Pour utiliser ce qui a été exporté. Note : dans le navigateur, il faut `<script type="module" src="main.js"></script>`.

### Import nommé
Il faut utiliser les accolades `{}` et le même nom que l'export.

```javascript
// main.js
import { PI, additionner } from './math.js';

console.log(PI);
console.log(additionner(1, 2));
```

### Import par défaut
Pas d'accolades, on peut choisir le nom qu'on veut.

```javascript
// main.js
import Utilisateur from './User.js';

const u = new Utilisateur("Alice");
```

### Renommer un import (`as`)

```javascript
import { additionner as add } from './math.js';
add(1, 2);
```

### Import global en objet
Importe tout ce qui est exporté dans un objet.

```javascript
import * as MathUtils from './math.js';
console.log(MathUtils.PI);
```
