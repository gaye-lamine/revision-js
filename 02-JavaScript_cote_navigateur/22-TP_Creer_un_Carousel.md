# TP : Créer un Carousel (Basique)

Objectif : Créer un carrousel d'images (slider) avec boutons "Suivant" et "Précédent".

## Structure HTML

```html
<div class=""carousel"">
    <div class=""carousel-container"">
        <div class=""carousel-item"">Item 1</div>
        <div class=""carousel-item"">Item 2</div>
        <div class=""carousel-item"">Item 3</div>
    </div>
    <button class=""prev"">Précédent</button>
    <button class=""next"">Suivant</button>
</div>
```

## CSS
Le conteneur est en `overflow: hidden`. Les items sont alignés horizontalement (flex). On bouge le conteneur avec `transform: translateX()`.

```css
.carousel-container {
    display: flex;
    transition: transform 0.5s ease-in-out;
}
.carousel-item {
    min-width: 100%; /* Chaque item prend tout l'espace */
}
```

## JavaScript

```javascript
const track = document.querySelector('.carousel-container');
const items = Array.from(track.children);
const nextButton = document.querySelector('.next');
const prevButton = document.querySelector('.prev');

let currentIndex = 0;

function updateCarousel() {
    const width = items[0].getBoundingClientRect().width;
    track.style.transform = 'translateX(-' + (currentIndex * width) + 'px)';
}

nextButton.addEventListener('click', () => {
    if (currentIndex < items.length - 1) {
        currentIndex++;
        updateCarousel();
    }
});

prevButton.addEventListener('click', () => {
    if (currentIndex > 0) {
        currentIndex--;
        updateCarousel();
    }
});
```
