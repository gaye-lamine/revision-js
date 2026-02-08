# Les Conditions

Les conditions permettent d'exécuter du code différent selon si une affirmation est vraie ou fausse.

## `if`, `else if`, `else`

C'est la structure de base.

```javascript
const age = 18;

if (age >= 18) {
    console.log("Vous êtes majeur.");
} else if (age >= 16) {
    console.log("Presque majeur.");
} else {
    console.log("Vous êtes mineur.");
}
```

## Opérateurs de comparaison
*   `===` : Égalité stricte (valeur ET type). **Toujours utiliser celui-ci.**
*   `!==` : Inégalité stricte.
*   `>` : Supérieur à.
*   `<` : Inférieur à.
*   `>=` : Supérieur ou égal à.
*   `<=` : Inférieur ou égal à.
*   `==` et `!=` : Égalité/Inégalité faible (convertit les types, à éviter car source de confusion).

```javascript
"5" == 5  // true (bizarre !)
"5" === 5 // false (logique !)
```

## Opérateurs logiques
*   `&&` (ET) : Tout doit être vrai.
*   `||` (OU) : Au moins un doit être vrai.
*   `!` (NON) : Inverse la valeur (vrai devient faux).

```javascript
const aLePermis = true;
const aUneVoiture = false;

if (aLePermis && aUneVoiture) {
    console.log("Vous pouvez conduire.");
} else {
    console.log("Il vous manque quelque chose.");
}
```

## Switch

Utile quand on compare une même variable à plusieurs valeurs différentes.

```javascript
const fruit = "Pomme";

switch (fruit) {
    case "Pomme":
        console.log("C'est une pomme.");
        break; // Important pour ne pas continuer
    case "Banane":
        console.log("C'est une banane.");
        break;
    default:
        console.log("Fruit inconnu.");
}
```

## Opérateur ternaire

Une façon concise d'écrire un `if...else`.
`condition ? valeurSrVrai : valeurSiFaux`

```javascript
const age = 20;
const statut = age >= 18 ? "Majeur" : "Mineur";
console.log(statut); // "Majeur"
```
