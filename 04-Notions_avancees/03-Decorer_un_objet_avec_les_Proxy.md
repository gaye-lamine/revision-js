# Décorer un objet avec les Proxy

L'objet `Proxy` permet d'intercepter et de redéfinir les opérations fondamentales pour un objet (lecture de propriété, assignation, énumération, appel de fonction, etc.). C'est de la méta-programmation.

## Syntaxe
`const p = new Proxy(target, handler)`

*   `target` : L'objet original.
*   `handler` : Un objet contenant les "trappes" (fonctions d'interception).

## Exemple : Validation des données

```javascript
const user = {
    age: 25
};

const validator = {
    set: function(obj, prop, value) {
        if (prop === 'age') {
            if (!Number.isInteger(value)) {
                throw new TypeError('L\'âge doit être un entier');
            }
            if (value < 0 || value > 120) {
                throw new RangeError('Âge invalide');
            }
        }
        
        // Comportement par défaut (sauvegarder la valeur)
        obj[prop] = value;
        return true; // Indique que le set a réussi
    }
};

const userProxy = new Proxy(user, validator);

userProxy.age = 30; // OK
console.log(userProxy.age); // 30

// userProxy.age = "trente"; // Erreur TypeError
// userProxy.age = 200; // Erreur RangeError
```

## Exemple : Valeur par défaut (Magic getter)

```javascript
const dictionnaire = {
    hello: "Bonjour",
    bye: "Au revoir"
};

const traducteur = new Proxy(dictionnaire, {
    get: function(target, prop) {
        return prop in target ? target[prop] : "Traduction inconnue";
    }
});

console.log(traducteur.hello); // Bonjour
console.log(traducteur.dog);   // Traduction inconnue (au lieu de undefined)
```
