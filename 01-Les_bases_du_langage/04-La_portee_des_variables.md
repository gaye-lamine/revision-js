# La portée des variables (Scope)

La portée (scope) détermine où une variable est visible et accessible dans votre code.

## Portée globale
Une variable déclarée en dehors de toute fonction ou bloc est globale. Elle est accessible partout (à éviter pour ne pas polluer l'espace global).

```javascript
const globalVar = "Je suis partout";
```

## Portée de fonction
C'est la portée historique de `var`. Une variable déclarée dans une fonction n'existe que dans cette fonction.

```javascript
function maFonction() {
    const locale = "Je suis locale";
    console.log(locale); // OK
}
// console.log(locale); // Erreur : locale is not defined
```

## Portée de bloc (`let` et `const`)
C'est la portée moderne introduite avec ES6. Un bloc est délimité par des accolades `{ ... }` (comme dans un `if`, une boucle, ou simplement des accolades seules). `let` et `const` respectent la portée de bloc, contrairement à `var`.

```javascript
if (true) {
    let blocVar = "Visible seulement ici";
    var functionVar = "Visible en dehors du bloc (si dans une fonction)";
    
    console.log(blocVar); // OK
}

// console.log(blocVar); // Erreur !
console.log(functionVar); // OK (mauvaise pratique, préferer let/const)
```

## En résumé
*   Utilisez toujours `const` par défaut.
*   Utilisez `let` si la valeur doit changer.
*   N'utilisez jamais `var` (sauf cas très spécifiques de legacy code).
*   Vos variables sont "enfermées" dans le bloc `{}` où elles sont déclarées.
