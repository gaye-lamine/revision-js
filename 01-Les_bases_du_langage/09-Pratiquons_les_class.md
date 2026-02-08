# Pratiquons les classes

## Exercice : Bibliothèque
Créer un système de gestion de livres.

1.  Classe `Livre` (titre, auteur, pages).
2.  Classe `Bibliotheque` (tableau de livres).
3.  Méthodes pour ajouter un livre, chercher un livre.

```javascript
class Livre {
    constructor(titre, auteur, pages) {
        this.titre = titre;
        this.auteur = auteur;
        this.pages = pages;
    }
}

class Bibliotheque {
    constructor(nom) {
        this.nom = nom;
        this.livres = [];
    }

    ajouterLivre(livre) {
        this.livres.push(livre);
        console.log(`Livre "${livre.titre}" ajouté.`);
    }

    chercherLivre(titre) {
        const found = this.livres.find(l => l.titre === titre);
        if (found) {
            console.log(`Livre trouvé : ${found.titre} par ${found.auteur}`);
        } else {
            console.log("Livre introuvable.");
        }
    }
}

const maBiblio = new Bibliotheque("Biblio Municipale");
const livre1 = new Livre("Harry Potter", "JK Rowling", 400);
const livre2 = new Livre("Le Seigneur des Anneaux", "Tolkien", 1000);

maBiblio.ajouterLivre(livre1);
maBiblio.ajouterLivre(livre2);

maBiblio.chercherLivre("Harry Potter");
```
