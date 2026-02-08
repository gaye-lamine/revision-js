# Les écouteurs d'évènements

Pour rendre une page interactive, il faut écouter les actions de l'utilisateur (clic, survol, touche clavier...).

## `addEventListener`
C'est la méthode standard pour attacher un évènement à un élément.

```javascript
const bouton = document.querySelector('#mon-bouton');

bouton.addEventListener('click', function() {
    console.log("On a cliqué sur le bouton !");
});

// Version fléchée
bouton.addEventListener('click', () => {
    alert("Clic !");
});
```

## L'objet `event` (ou `e`)
La fonction de callback reçoit automatiquement un objet "événement" contenant des informations utiles.

```javascript
document.querySelector('input').addEventListener('keydown', (e) => {
    console.log(`Touche pressée : ${e.key}`);
    
    if (e.key === 'Enter') {
        console.log("Validation !");
    }
});
```

## Empecher le comportement par défaut (`preventDefault`)
Très utile pour les formulaires (empêcher le rechargement de la page) ou les liens.

```javascript
document.querySelector('form').addEventListener('submit', (e) => {
    e.preventDefault(); // Empêche l'envoi classique du formulaire
    console.log("Formulaire soumis en JS !");
    // Ici on ferait un fetch() par exemple
});
```

## Propagation des évènements (Bubbling)
Un clic sur un enfant se propage vers les parents.

```javascript
// HTML: <div id="parent"><button id="enfant">Click</button></div>

document.querySelector('#parent').addEventListener('click', () => {
    console.log('Parent cliqué');
});

document.querySelector('#enfant').addEventListener('click', (e) => {
    console.log('Enfant cliqué');
    e.stopPropagation(); // Arrête la propagation vers le parent
});
```
