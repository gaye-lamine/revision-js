# TP : Zoom Produit

Objectif : Au survol d'une image produit, afficher un zoom loupe.

## Structure

```html
<div class="product-image" style="background-image: url('produit.jpg');">
    <!-- Image principale en background ou <img> -->
</div>
```

## Logique JS

Avoir un conteneur qui écoute `mousemove`.
Calculer la position de la souris relative à l'image (en %).
Déplacer le `background-position` de l'image (ou d'une div "loupe") en fonction.

```javascript
const imageContainer = document.querySelector('.product-image');

imageContainer.addEventListener('mousemove', function(e) {
    const { offsetWidth: width, offsetHeight: height } = this;
    const { offsetX: x, offsetY: y } = e;
    
    // Calcul de la position de la souris en pourcentage (0% à 100%)
    const xPercent = (x / width) * 100;
    const yPercent = (y / height) * 100;
    
    // Déplacer l'image de fond
    // On suppose que l'image de fond est plus grande que le conteneur ou en background-size: cover/contain avec un scale
    this.style.backgroundPosition = `${xPercent}% ${yPercent}%`;
});

// Reset au départ de la souris
imageContainer.addEventListener('mouseleave', function() {
    this.style.backgroundPosition = 'center center';
});
```
