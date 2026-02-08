# Évènements Personnalisés (Custom Events)

Vous pouvez créer vos propres types d'événements pour faire communiquer différentes parties de votre application.

## Créer et dispatcher un événement

On utilise `CustomEvent`.

```javascript
// Création de l'événement
const myEvent = new CustomEvent('userLogin', {
    detail: {      // On peut passer des données via 'detail'
        username: 'Alice',
        role: 'admin'
    }
});

// Dispatch (lancer) l'événement sur un élément (souvent document)
document.dispatchEvent(myEvent);
```

## Écouter un événement personnalisé

Comme un événement classique.

```javascript
document.addEventListener('userLogin', (e) => {
    console.log(`L'utilisateur ${e.detail.username} s'est connecté !`);
    
    if (e.detail.role === 'admin') {
        console.log("Afficher le panneau d'administration");
    }
});
```

## Cas d'usage
*   Découpler le code : Le composant "Login" lance juste un événement, il ne sait pas qui l'écoute (le header, le menu, les notifications...).
*   Architecture orientée événements.
