# TP : ScrollSpy

Objectif : Mettre en surbrillance le lien du menu correspondant à la section visible à l'écran lors du défilement.

## HTML

```html
<nav>
    <a href=""#section1"" class=""nav-link active"">Section 1</a>
    <a href=""#section2"" class=""nav-link"">Section 2</a>
</nav>

<section id=""section1"">...</section>
<section id=""section2"">...</section>
```

## JavaScript (Intersection Observer)

Le moyen le plus moderne et performant.

```javascript
const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
        if (entry.isIntersecting) {
            // L'id de la section visible
            const id = entry.target.getAttribute('id');
            
            // Retirer la classe active de tous les liens
            document.querySelectorAll('.nav-link').forEach(link => {
                link.classList.remove('active');
            });
            
            // Ajouter la classe active au lien correspondant
            document.querySelector(`.nav-link[href=""#${id}""]`).classList.add('active');
        }
    });
}, {
    threshold: 0.5 // Déclenche quand 50% de la section est visible
});

// Observer toutes les sections
document.querySelectorAll('section').forEach(section => {
    observer.observe(section);
});
```
