# Le Sucre Syntaxique (Syntactic Sugar)

Le sucre syntaxique permet d'écrire du code plus concis et lisible sans changer la fonctionnalité.

## Déstructuration (Destructuring)

### Objets
Extraire des propriétés directement dans des variables.

```javascript
const user = { nom: "Alice", age: 25, ville: "Paris" };

// Avant
// const nom = user.nom;
// const age = user.age;

// Après
const { nom, age } = user;
console.log(nom); // "Alice"

// Renommage
const { ville: city } = user;
console.log(city); // "Paris"
```

### Tableaux
Extraire des éléments par position.

```javascript
const coords = [10, 20];
const [x, y] = coords;
console.log(x); // 10
```

## Spread Operator (`...`)

### Pour les tableaux
Copier ou fusionner des tableaux.

```javascript
const t1 = [1, 2];
const t2 = [3, 4];
const t3 = [...t1, ...t2]; // [1, 2, 3, 4]
```

### Pour les objets
Copier ou fusionner des objets.

```javascript
const userBase = { nom: "Alice" };
const userComplet = { ...userBase, age: 25 }; // { nom: "Alice", age: 25 }
```

## Rest Parameter (`...`)
Récupérer le "reste" des arguments dans une fonction.

```javascript
function additionner(...nombres) {
    // nombres est un tableau
    return nombres.reduce((acc, val) => acc + val, 0);
}

console.log(additionner(1, 2, 3, 4)); // 10
```

## Template Literals
Les backticks `` ` `` pour insérer des variables.

```javascript
const nom = "Bob";
// Avant : "Bonjour " + nom + " !"
// Après :
console.log(`Bonjour ${nom} !`);
```
