# Installation de l'environnement de développement

Cette page décrit l'installation des logiciels nécessaires au projet, avec les liens utiles et la preuve de la bonne installation.

| Logiciel | Version | Rôle |
|---|---|---|
| Git SCM | 2.51.0 ou ultérieure | VCS - Version Control System |
| VS Code | Dernière version stable | IDE - Integrated Development Environment |
| Node.js | 22.18.0 ou ultérieure | Environnement d'exécution JavaScript |
| npm | 11.5.2 ou ultérieure | Gestion des dépendances JavaScript |

---

## Git SCM

Git est le système de gestion de versions utilisé pour suivre l'historique du code et le synchroniser avec GitHub.

**Installation :**
1. Télécharger l'installeur Windows sur [git-scm.com/downloads/win](https://git-scm.com/downloads/win).
2. Lancer l'installeur et garder les options par défaut.
3. Configurer son identité :
```shell
   git config --global user.name "Prénom Nom"
   git config --global user.email "adresse@eduvaud.ch"
```

**Preuve de l'installation :**
```shell
git --version
git version 2.51.0.windows.2
```

**Mise à jour si déjà installé**
```shell
winget upgrade Git.Git
```
---

## Visual Studio Code

VS Code est l'éditeur de code utilisé pour développer le projet.

**Installation :**
1. Télécharger l'installeur sur [code.visualstudio.com](https://code.visualstudio.com/).
2. Pendant l'installation, cocher « Ajouter à PATH » pour pouvoir lancer `code` depuis le terminal.

**Preuve de l'installation :**
```
code --version
```

**Mise à jour si déjà installé**
```shell
winget upgrade Microsoft.VisualStudioCode
```
---

## Node.js

Node.js permet d'exécuter du JavaScript en dehors du navigateur. Il est nécessaire pour lancer le projet et ses outils.

**Installation :**
- Option 1 : télécharger la version LTS sur [nodejs.org](https://nodejs.org/) et lancer l'installeur.
- Option 2 : en ligne de commande avec winget :
```
  winget install OpenJS.NodeJS.LTS
```

**Preuve de l'installation :**
```
node -v
v26.13.0
```

---

## npm

npm est le gestionnaire de paquets de Node.js. Il sert à installer les dépendances du projet (`npm install`). Il est installé automatiquement avec Node.js.

**Mise à jour (si nécessaire) :**
```
npm install -g npm@latest
```

Documentation : [docs.npmjs.com](https://docs.npmjs.com/)

**Preuve de l'installation :**
```
npm -v
11.x.x
```
