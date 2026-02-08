# Fonctions usuelles dans le navigateur

Au delà du DOM, le navigateur fournit des API très utiles.

## `window.scrollTo`
Faire défiler la page.

```javascript
window.scrollTo({
    top: 0,
    behavior: 'smooth' // Défilement fluide
});
```

## `window.location` (URL)
Gérer l'URL courante.

```javascript
console.log(window.location.href); // URL complète
console.log(window.location.pathname); // Chemin (/page)
console.log(window.location.search); // Paramètres (?id=1)

// Rediriger
// window.location.href = 'https://google.com';
```

## `window.history`
Naviguer dans l'historique.

```javascript
window.history.back(); // Retour arrière
window.history.forward(); // Page suivante
```

## `navigator.clipboard` (Presse-papier)
Copier du texte (asynchrone).

```javascript
navigator.clipboard.writeText("Texte à copier")
    .then(() => console.log("Copié !"))
    .catch(err => console.error("Erreur", err));
```

## `alert`, `confirm`, `prompt` (Bloquants, démodés mais utiles pour debug)

```javascript
if (confirm("Êtes-vous sûr ?")) {
    const nom = prompt("Votre nom ?");
    alert("Bonjour " + nom);
}
```
