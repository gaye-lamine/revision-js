# IntersectionObserver

L'Intersection Observer API permet de détecter quand un élément entre ou sort du champ de vision (viewport). C'est bien plus performant que d'écouter l'événement `scroll`.

## Cas d'usage
*   Lazy loading d'images (charger l'image quand on arrive dessus).
*   Animations au défilement (apparaître en fondu).
*   Infinite scroll (charger la suite quand on arrive en bas).

## Exemple : Apparition au scroll

```html
<div class="box">Contenu</div>
<div class="box">Contenu</div>
<!-- CSS: .box { opacity: 0; transition: 1s; } .box.visible { opacity: 1; } -->
```

```javascript
const boxes = document.querySelectorAll('.box');

const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            // L'élément est visible
            entry.target.classList.add('visible');
            
            // Optionnel : arrêter d'observer une fois apparu
            observer.unobserve(entry.target); 
        }
    });
}, {
    threshold: 0.5 // Déclenche quand 50% de l'élément est visible
});

boxes.forEach(box => observer.observe(box));
```
