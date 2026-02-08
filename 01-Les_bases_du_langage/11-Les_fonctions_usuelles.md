# Les Fonctions Usuelles

JavaScript possède de nombreuses fonctions intégrées pour manipuler les chaînes, les nombres, les tableaux, etc.

## String (Chaînes de caractères)
*   `length` : Longueur de la chaîne.
*   `toUpperCase()`, `toLowerCase()` : Majuscule / Minuscule.
*   `includes(substring)` : Vérifie si contient une sous-chaîne.
*   `indexOf(substring)` : Position de la sous-chaîne (-1 si absent).
*   `slice(start, end)` : Extrait une partie.
*   `replace(search, replacement)` : Remplace une partie.
*   `split(separator)` : Coupe la chaîne en tableau.
*   `trim()` : Enlève les espaces au début et à la fin.

```javascript
const str = "  Bonjour le monde  ";
console.log(str.trim().toUpperCase()); // "BONJOUR LE MONDE"
```

## Number (Nombres)
*   `parseInt(string)` : Convertit une chaîne en entier.
*   `parseFloat(string)` : Convertit une chaîne en décimal.
*   `toFixed(digits)` : Arrondi à X chiffres après la virgule (retourne une string).
*   `Math.round()`, `Math.floor()`, `Math.ceil()` : Arrondis.
*   `Math.random()` : Nombre aléatoire entre 0 et 1.
*   `Math.max()`, `Math.min()` : Maximum et minimum.

```javascript
const prix = 9.99;
console.log(Math.floor(prix)); // 9
console.log(Math.random() * 10); // Entre 0 et 10
```

## Array (Tableaux)
*   `push(item)` : Ajoute à la fin.
*   `pop()` : Retire le dernier.
*   `shift()` : Retire le premier.
*   `unshift(item)` : Ajoute au début.
*   `includes(item)` : Vérifie la présence.
*   `join(separator)` : Joint les éléments en chaîne.
*   `slice(start, end)` : Copie une partie.
*   `splice(start, count)` : Modifie le contenu (retire/ajoute).

### Méthodes d'itération (ES6+)
*   `forEach(callback)` : Pour chaque élément.
*   `map(callback)` : Crée un *nouveau* tableau en transformant chaque élément.
*   `filter(callback)` : Crée un *nouveau* tableau avec les éléments qui valident la condition.
*   `find(callback)` : Trouve le *premier* élément qui valide.
*   `reduce(callback, initial)` : Réduit le tableau à une seule valeur.

```javascript
const nombres = [1, 2, 3, 4];
const doubles = nombres.map(n => n * 2); // [2, 4, 6, 8]
const pairs = nombres.filter(n => n % 2 === 0); // [2, 4]
```
