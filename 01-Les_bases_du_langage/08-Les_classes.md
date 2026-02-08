# Les Classes

Les classes en JavaScript sont du "sucre syntaxique" sur le prototypage. Elles permettent de créer des "moules" (templates) pour créer des objets.

## Syntaxe de base

```javascript
class Personne {
    // Le constructeur est appelé lors du `new`
    constructor(nom, age) {
        this.nom = nom;
        this.age = age;
    }

    // Méthode
    sePresenter() {
        console.log(`Bonjour, je m'appelle ${this.nom} et j'ai ${this.age} ans.`);
    }
}

// Instanciation
const alice = new Personne("Alice", 30);
alice.sePresenter(); // Bonjour, je m'appelle Alice et j'ai 30 ans.
```

## Héritage (`extends`)
Permet de créer une classe basée sur une autre.

```javascript
class Etudiant extends Personne {
    constructor(nom, age, ecole) {
        // Appelle le constructeur parent
        super(nom, age); 
        this.ecole = ecole;
    }

    etudier() {
        console.log(`${this.nom} étudie à ${this.ecole}.`);
    }
}

const bob = new Etudiant("Bob", 20, "La Sorbonne");
bob.sePresenter(); // Hérité de Personne
bob.etudier(); // Propre à Etudiant
```

## Getters et Setters
Pour contrôler l'accès aux propriétés.

```javascript
class Banque {
    constructor(solde) {
        this._solde = solde; // Convention: _ pour "privé"
    }

    get solde() {
        return `$$$ ${this._solde}`;
    }

    set solde(montant) {
        if (montant < 0) {
            console.error("Solde ne peut être négatif");
        } else {
            this._solde = montant;
        }
    }
}

const compte = new Banque(100);
compte.solde = -50; // Erreur
console.log(compte.solde); // $$$ 100
```
