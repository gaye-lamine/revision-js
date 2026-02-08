# Les Fonctions

Une fonction est un bloc de code réutilisable qui effectue une tâche spécifique.

## Déclaration de fonction (Function declaration)
C'est la façon classique, hissée (hoisted) au début du script.

```javascript
function direBonjour(nom) {
    return "Bonjour " + nom + " !";
}

console.log(direBonjour("Alice"));
```

## Expression de fonction (Function expression)
On stocke la fonction dans une variable. N'est pas hissée (on ne peut pas l'utiliser avant sa déclaration).

```javascript
const direAuRevoir = function(nom) {
    return "Au revoir " + nom;
};
```

## Fonctions fléchées (Arrow functions) - ES6
Plus concises et conservent le contexte `this` du parent (très utile pour les classes et callbacks).

```javascript
const additionner = (a, b) => {
    return a + b;
};

// Si une seule instruction, return et accolades implicites
const multiplier = (a, b) => a * b;

// Si un seul paramètre, parenthèses optionnelles
const carre = x => x * x;
```

## Paramètres par défaut
On peut définir des valeurs par défaut aux arguments.

```javascript
function bienvenue(nom = "Invité") {
    console.log(`Bienvenue, ${nom} !`);
}

bienvenue(); // "Bienvenue, Invité !"
bienvenue("Bob"); // "Bienvenue, Bob !"
```

## Callback
Une fonction passée en argument à une autre fonction, exécutée plus tard.

```javascript
function operation(x, y, func) {
    return func(x, y);
}

const res = operation(5, 3, (a, b) => a + b); // 8
```
