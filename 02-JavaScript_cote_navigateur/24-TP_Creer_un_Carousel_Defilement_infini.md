# TP : Créer un Carousel (Défilement Infini)

Objectif : Faire en sorte que le carrousel boucle (après le dernier item, on revient au premier, et inversement).

## Logique "Simple" (Saut visuel)
Quand on arrive à la fin, `currentIndex` revient à 0.

```javascript
// Dans le listener 'next'
if (currentIndex < items.length - 1) {
    currentIndex++;
} else {
    currentIndex = 0; // Retour au début
}
```

## Logique "Complexe" (Boucle infinie fluide)
Pour que ça soit fluide (qu'on continue de glisser vers la droite après le dernier item pour voir le premier), il faut dupliquer les éléments.
1.  Cloner le premier item et le mettre à la fin.
2.  Cloner le dernier item et le mettre au début.

Quand l'animation vers le clone se termine (événement `transitionend`), on saute instantanément (sans transition) vers l'élément original correspondant. C'est l'illusion parfaite.

```javascript
track.addEventListener('transitionend', () => {
    if (items[currentIndex].id === 'first-clone') {
        track.style.transition = 'none';
        currentIndex = items.length - currentIndex; // Calcul à ajuster selon implémentation
        track.style.transform = ...;
    }
});
```
