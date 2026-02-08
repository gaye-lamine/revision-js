# Installer NodeJS sur Windows

## Méthode classique (Installeur)

1.  Aller sur [nodejs.org](https://nodejs.org).
2.  Télécharger la version **LTS** (Long Term Support). C'est la plus stable.
3.  Lancer l'installeur (.msi).
4.  Suivre les étapes ("Suivant", "Suivant"...).
5.  Cocher "Automatically install the necessary tools..." si demandé (installe Python/C++ build tools, parfois utile).

## Vérifier l'installation
Ouvrir un terminal (PowerShell ou CMD) et taper :

```bash
node -v
npm -v
```

Si des numéros de version s'affichent, c'est gagné !

## Mise à jour
Sur Windows avec l'installeur, il faut souvent télécharger la nouvelle version et la réinstaller par-dessus. C'est pour ça qu'on préfère souvent un gestionnaire de version comme **nvm-windows** ou **Volta**.
