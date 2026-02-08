# Les Expressions Régulières (Regex)

Les Regex sont des motifs utilisés pour valider ou manipuler des chaînes de caractères complexes.

## Création

```javascript
const regex1 = /ab+c/;
const regex2 = new RegExp('ab+c');
```

## Tester une chaîne (`.test`)
Renvoie `true` ou `false`.

```javascript
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
console.log(emailRegex.test("test@example.com")); // true
console.log(emailRegex.test("test@@com")); // false
```

## Trouver des correspondances (`.exec` ou `match`)

```javascript
const str = "Le tarif est de 45€ et 12€ de frais.";
const nombreRegex = /\d+/g; // \d = chiffre, + = au moins un, g = global

const resultats = str.match(nombreRegex);
console.log(resultats); // ["45", "12"]
```

## Remplacer (`replace`)

```javascript
const date = "2023-12-25";
// On veut 25/12/2023
// Les parenthèses créent des groupes de capture ($1, $2, $3)
const newDate = date.replace(/(\d{4})-(\d{2})-(\d{2})/, '$3/$2/$1');
console.log(newDate); // "25/12/2023"
```

## Cheat Sheet rapide
*   `^` : Début de ligne.
*   `$` : Fin de ligne.
*   `.` : N'importe quel caractère.
*   `*` : 0 ou plus.
*   `+` : 1 ou plus.
*   `?` : 0 ou 1.
*   `\d` : Chiffre.
*   `\w` : Caractère alphanumérique.
*   `[abc]` : a, b ou c.
