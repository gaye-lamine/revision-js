# JavaScript côté navigateur

Le JavaScript ne vit pas que dans la console ou sur un serveur. Son environnement d'origine et de prédilection, c'est le **navigateur web**.

## L'objet `window`
C'est l'objet global dans le navigateur. Il représente la fenêtre ouverte. Toutes les variables globales deviennent des propriétés de `window`.

```javascript
console.log(window.innerHeight); // Hauteur de la fenêtre
window.alert("Hello"); // Pareil que alert("Hello")
```

## Le DOM (Document Object Model)
Le DOM est une représentation en arbre de votre page HTML. Chaque balise HTML devient un objet JavaScript manipulable.

C'est grâce au DOM que JavaScript peut :
*   Changer le texte d'un paragraphe.
*   Masquer ou afficher des images.
*   Changer les couleurs CSS.
*   Créer de nouveaux éléments HTML.

L'objet principal d'accès au DOM est `document`.

```javascript
console.log(document.title); // Titre de la page
document.body.style.backgroundColor = "red"; // Change le fond en rouge
```

## L'objet `navigator`
Donne des infos sur le navigateur et le système de l'utilisateur.

```javascript
console.log(navigator.userAgent); // Info sur le navigateur
console.log(navigator.language); // Langue (ex: "fr-FR")
```

## La console développeur
F12 ou Clic droit -> Inspecter. C'est votre meilleur ami pour debugger.
*   Onglet **Elements** : Voir le HTML/CSS en temps réel.
*   Onglet **Console** : Voir les `console.log` et erreurs.
*   Onglet **Network** : Voir les requêtes réseau (fetch).
*   Onglet **Application** : Voir le stockage (Local Storage, Cookies).
