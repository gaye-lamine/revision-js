# Installer NodeJS avec Volta

Volta est un gestionnaire de version de Node.js ultra-rapide et simple. Il permet de changer de version de Node instantanément par projet.

## Installation (Mac/Linux)

```bash
curl https://get.volta.sh | bash
```

## Installation (Windows)
Télécharger l'installeur sur [volta.sh](https://volta.sh).

## Utilisation

1.  **Installer une version de Node** :
    ```bash
    volta install node@20
    ```

2.  **Fixer une version pour un projet** :
    Dans le dossier de votre projet :
    ```bash
    volta pin node@18
    ```
    Cela va modifier le `package.json` pour dire "Ce projet utilise Node 18".
    Quiconque utilise Volta et va dans ce dossier basculera *automatiquement* sur Node 18. Magique !

3.  **Lister les outils** :
    ```bash
    volta list
    ```
