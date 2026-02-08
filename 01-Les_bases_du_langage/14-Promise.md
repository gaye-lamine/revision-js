# Les Promesses (Pulse)

Les Promesses (`Promise`) sont fondamentales pour gérer l'asurchronisme en JavaScript (attendre une réponse serveur, lire un fichier, etc.) sans bloquer l'exécution du reste du code.

## Qu'est-ce qu'une Promise ?
C'est un objet qui représente la réussite ou l'échec éventuel d'une opération asynchrone. Elle a 3 états :
1.  **Pending** (En attente) : L'opération est en cours.
2.  **Fulfilled** (Tenue/Résolue) : L'opération a réussi (avec une valeur).
3.  **Rejected** (Rejetée) : L'opération a échoué (avec une raison/erreur).

## Utilisation (`.then`, `.catch`)

```javascript
const maPromesse = new Promise((resolve, reject) => {
    const success = true;
    setTimeout(() => {
        if (success) {
            resolve("Opération réussie !");
        } else {
            reject("Il y a eu une erreur.");
        }
    }, 2000);
});

console.log("En attente...");

maPromesse
    .then((resultat) => {
        console.log(resultat); // "Opération réussie !" (après 2s)
    })
    .catch((erreur) => {
        console.error(erreur);
    })
    .finally(() => {
        console.log("Terminé.");
    });
```

## `async` / `await`
C'est du sucre syntaxique pour rendre le code asynchrone plus lisible (comme s'il était synchrone).

*   `async` devant une fonction signifie qu'elle retourne toujours une promesse.
*   `await` ne peut être utilisé que dans une fonction `async`. Il met en pause l'exécution de la fonction tant que la promesse n'est pas résolue.

```javascript
const simulationAttente = () => {
    return new Promise(resolve => setTimeout(() => resolve("Données reçues"), 2000));
}

async function recupererDonnees() {
    console.log("Début récupération...");
    try {
        const resultat = await simulationAttente(); // Attend 2s ici
        console.log(resultat);
    } catch (error) {
        console.error("Erreur lors de la récupération");
    }
    console.log("Fin fonction");
}

recupererDonnees();
```
