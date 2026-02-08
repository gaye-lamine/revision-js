# Les Boucles

Les boucles permettent de répéter des instructions plusieurs fois.

## La boucle `for`
C'est la boucle la plus classique, où l'on contrôle l'initialisation, la condition de fin et l'incrémentation.

```javascript
// Compter de 0 à 4
for (let i = 0; i < 5; i++) {
    console.log("Compteur : " + i);
}
```

## La boucle `while` (Tant que)
Exécute le code tant que la condition est vraie. Attention aux boucles infinies !

```javascript
let i = 0;
while (i < 5) {
    console.log(i);
    i++;
}
```

## La boucle `for...of` (ES6)
Idéale pour parcourir des tableaux ou des chaînes de caractères (tout ce qui est "itérable"). C'est souvent plus lisible qu'un `for` classique.

```javascript
const fruits = ["Pomme", "Banane", "Fraise"];

for (const fruit of fruits) {
    console.log(fruit);
}
```

## La boucle `for...in`
Utilisée pour parcourir les propriétés d'un *objet*. (Moins utilisée pour les tableaux).

```javascript
const utilisateur = {
    nom: "Alice",
    age: 25,
    ville: "Paris"
};

for (const cle in utilisateur) {
    console.log(`${cle} : ${utilisateur[cle]}`);
}
```

## Mots-clés `break` et `continue`
*   `break` : Arrête immédiatement la boucle.
*   `continue` : Passe immédiatement à l'itération suivante (saute le reste du code pour ce tour).

```javascript
for (let i = 0; i < 10; i++) {
    if (i === 2) continue; // Saute le 2
    if (i === 5) break;    // Arrête tout à 5
    console.log(i);
}
// Affichera : 0, 1, 3, 4
```
