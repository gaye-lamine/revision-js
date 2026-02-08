# TP : Apparition au défilement

Objectif : Créer un effet d'apparition (fade-in) lorsque les éléments entrent dans l'écran.

## HTML

```html
<section class="section">
    <h2>Section 1</h2>
    <p>Contenu...</p>
</section>
<section class="section">
    <h2>Section 2</h2>
    <p>Contenu...</p>
</section>
<!-- Répétez pour avoir du scroll -->
```

## CSS

```css
.section {
    opacity: 0;
    transform: translateY(50px);
    transition: all 0.6s ease-out;
}

.section.visible {
    opacity: 1;
    transform: translateY(0);
}
```

## JavaScript

```javascript
/* Utilisation de l'IntersectionObserver */

const ratio = .1; // 10% de l'élément doit être visible

const options = {
  root: null,
  rootMargin: '0px',
  threshold: ratio
}

const handleIntersect = function (entries, observer) {
  entries.forEach(function (entry) {
    if (entry.intersectionRatio > ratio) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target); // On arrête d'observer une fois affiché
    }
  });
}

const observer = new IntersectionObserver(handleIntersect, options);

document.querySelectorAll('.section').forEach(function (r) {
  observer.observe(r);
});
```
