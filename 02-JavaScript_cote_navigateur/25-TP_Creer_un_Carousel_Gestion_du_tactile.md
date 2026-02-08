# TP : Créer un Carousel (Tactile / Swipe)

Objectif : Permettre de changer de slide en glissant le doigt sur mobile (Touch Events).

## Événements Touch
*   `touchstart` : Le doigt touche l'écran.
*   `touchmove` : Le doigt bouge.
*   `touchend` : Le doigt se lève.

## JavaScript

```javascript
let touchStartX = 0;
let touchEndX = 0;

track.addEventListener('touchstart', e => {
    touchStartX = e.changedTouches[0].screenX;
});

track.addEventListener('touchend', e => {
    touchEndX = e.changedTouches[0].screenX;
    handleSwipe();
});

function handleSwipe() {
    const threshold = 50; // Distance min pour valider le swipe
    
    if (touchEndX < touchStartX - threshold) {
        // Swipe vers la GAUCHE -> Suivant
        if (currentIndex < items.length - 1) {
            currentIndex++;
            updateCarousel();
        }
    }
    
    if (touchEndX > touchStartX + threshold) {
        // Swipe vers la DROITE -> Précédent
        if (currentIndex > 0) {
            currentIndex--;
            updateCarousel();
        }
    }
}
```
