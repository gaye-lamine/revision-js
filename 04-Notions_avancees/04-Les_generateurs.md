# Les Générateurs (`function*`)

Les générateurs sont des fonctions spéciales qui peuvent être mises en pause et reprises. Elles ne renvoient pas une seule valeur, mais une série de valeurs au fil du temps (itérateur).

## Syntaxe
On utilise `function*` et le mot-clé `yield`.

```javascript
function* compteur() {
    yield 1;
    yield 2;
    yield 3;
}

const generateur = compteur(); // Ne lance pas le code, retourne un objet générateur

console.log(generateur.next()); // { value: 1, done: false }
console.log(generateur.next()); // { value: 2, done: false }
console.log(generateur.next()); // { value: 3, done: false }
console.log(generateur.next()); // { value: undefined, done: true }
```

## Exemple : ID infini
Avec un générateur, on peut créer une boucle infinie sans planter le navigateur, car on ne l'exécute que demande par demande.

```javascript
function* idGenerator() {
    let i = 1;
    while (true) {
        yield i++;
    }
}

const gen = idGenerator();

console.log(gen.next().value); // 1
console.log(gen.next().value); // 2
// ... à l'infini
```

## Utilisation avec `for...of`
Les générateurs sont des itérables.

```javascript
function* couleurs() {
    yield "Rouge";
    yield "Vert";
    yield "Bleu";
}

for (const couleur of couleurs()) {
    console.log(couleur);
}
```

## `async` vs `function*`
Les générateurs étaient la base de bibliothèques comme `co` pour gérer l'asynchrone avant l'arrivée de `async/await`. Aujourd'hui, `async/await` est plus courant pour l'asynchrone, mais les générateurs restent utiles pour des algorithmes complexes ou la gestion de flux de données personnalisés.
