# Les Erreurs

Gérer les exceptions permet d'éviter que votre programme ne "plante" si quelque chose d'imprévu se produit.

## `try...catch`
Le bloc `try` exécute du code potentiellement dangereux. Si une erreur survient, l'exécution s'arrête dans le `try` et saute dans le `catch`.

```javascript
try {
    const resultat = fonctionInexistante(); // Va créer une erreur
    console.log(resultat); // Ne sera jamais exécuté
} catch (erreur) {
    console.error("Une erreur est survenue :", erreur.message);
    // On peut gérer l'erreur ici (ex: afficher un message à l'utilisateur)
} finally {
    console.log("Ceci s'exécute toujours, erreur ou pas.");
}
```

## Lancer une erreur (`throw`)
Vous pouvez créer vos propres erreurs manuelles.

```javascript
function diviser(a, b) {
    if (b === 0) {
        throw new Error("Division par zéro interdite !");
    }
    return a / b;
}

try {
    console.log(diviser(10, 0));
} catch (e) {
    console.error(e.message); // Division par zéro interdite !
}
```

## Types d'erreurs courants
*   `ReferenceError` : Variable non déclarée.
*   `TypeError` : Opération sur un type incompatible (ex: appeler une string comme fonction).
*   `SyntaxError` : Code mal écrit.
