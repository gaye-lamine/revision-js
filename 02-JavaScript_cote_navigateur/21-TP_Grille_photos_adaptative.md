# TP : Grille Photos Adaptative

Objectif : Créer une galerie style ""Pinterest"" (Masonry Layout) ou une grille responsive qui s'adapte à la taille des images.

## Méthode CSS Grid (Simple)

```css
.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); /* Magie ! */
    gap: 10px;
}
.gallery img {
    width: 100%;
    height: auto;
    object-fit: cover;
}
```

## Méthode JavaScript (Masonry)
Si les images ont des hauteurs très variables et qu'on veut "combler les trous" verticalement (ce que CSS Grid fait mal par défaut sans `grid-Auto-flow: dense` qui change l'ordre), il faut du JS.

Algorithme simplifié :
1.  Avoir X colonnes.
2.  Prendre une image.
3.  Chercher la colonne la plus "courte" (hauteur totale la plus faible).
4.  Ajouter l'image dans cette colonne.
5.  Mettre à jour la hauteur de la colonne.
6.  Répéter.

C'est un excellent exercice d'algorithmique appliqué au DOM !
