# Set & Map

`Set` et `Map` sont deux nouvelles structures de données introduites avec ES6 pour compléter les tableaux et les objets.

## `Set` (Ensemble)
Un `Set` est une collection de valeurs **uniques**.

```javascript
const monSet = new Set();

monSet.add(1);
monSet.add(5);
monSet.add(5); // Ignoré car déjà présent
monSet.add("Hello");

console.log(monSet.size); // 3
console.log(monSet.has(5)); // true

// Astuce : Dédoublonner un tableau
const nombres = [1, 2, 2, 3, 3, 3];
const uniques = [...new Set(nombres)]; // [1, 2, 3]
```

## `Map` (Dictionnaire)
Une `Map` est une collection de paires clé/valeur.
Différences avec un Objet `{}` :
*   Les clés peuvent être de **n'importe quel type** (même un objet ou une fonction), pas juste des strings/symboles.
*   L'ordre d'insertion est garanti.
*   Possède une propriété `.size` directe.

```javascript
const maMap = new Map();

const user1 = { name: "Alice" };

// On utilise l'objet user1 comme clé !
maMap.set(user1, "Cliente fidèle");
maMap.set("role", "admin");

console.log(maMap.get(user1)); // "Cliente fidèle"
console.log(maMap.size); // 2

// Itérer
for (const [cle, valeur] of maMap) {
    console.log(cle, valeur);
}
```
