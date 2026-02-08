# TP : Créer un Carousel (Pagination)

Objectif : Ajouter des points de navigation (puces) en bas du carrousel pour indiquer la position et cliquer pour aller directement à une slide.

## HTML
Ajouter une div pour les indicateurs.

```html
<div class=""carousel-nav"">
    <button class=""indicator current-slide""></button>
    <button class=""indicator""></button>
    <button class=""indicator""></button>
</div>
```

## JavaScript (Ajouts)

```javascript
/* Création dynamique des points (optionnel) ou gestion des clics */

const dotsNav = document.querySelector('.carousel-nav');
const dots = Array.from(dotsNav.children);

dotsNav.addEventListener('click', e => {
    const targetDot = e.target.closest('button');
    if (!targetDot) return;

    const targetIndex = dots.findIndex(dot => dot === targetDot);
    
    // Mettre à jour l'index principal
    currentIndex = targetIndex;
    updateCarousel();
    updateDots(targetDot);
});

function updateDots(currentDot) {
    const currentActive = dotsNav.querySelector('.current-slide');
    currentActive.classList.remove('current-slide');
    currentDot.classList.add('current-slide');
}
```

N'oubliez pas d'appeler `updateDots` aussi quand on clique sur Suivant/Précédent !
