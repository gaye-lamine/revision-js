# Les Timers

JavaScript permet d'exécuter du code après un délai ou à intervalles réguliers.

## `setTimeout`
Exécute une fonction **une seule fois** après un délai (en millisecondes).

```javascript
console.log("Début");

setTimeout(() => {
    console.log("Ceci s'affiche après 2 secondes");
}, 2000); // 2000ms = 2s

console.log("Fin"); 
// Ordre d'affichage : Début -> Fin -> Ceci s'affiche après 2 secondes
// (Car setTimeout est asynchrone)
```

## `setInterval`
Exécute une fonction **répétitivement** à chaque intervalle.

```javascript
let compteur = 0;

const intervalId = setInterval(() => {
    compteur++;
    console.log(`Compteur : ${compteur}`);
    
    if (compteur === 5) {
        clearInterval(intervalId); // Arrête l'intervalle
        console.log("Fini !");
    }
}, 1000); // Toutes les 1 secondes
```

## `clearTimeout` et `clearInterval`
Ces fonctions servent à annuler un timer avant qu'il ne s'exécute (ou pour arrêter un intervalle).

```javascript
const timeoutId = setTimeout(() => {
    console.log("Ne s'affichera jamais");
}, 5000);

clearTimeout(timeoutId); // Annule le timeout
```

## Cas d'usage
*   Animations.
*   Debounce (attendre que l'utilisateur finisse de taper).
*   Polling (vérifier quelque chose régulièrement).
