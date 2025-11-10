# 📘 Documentation des Endpoints de l'API ProjetAPI

Ce guide explique comment utiliser les endpoints de l’API pour gérer les projets étudiants.  
Il inclut des instructions pas-à-pas pour Postman et des exemples curl pour la ligne de commande.



## ⚙️ Préparer l’environnement

### Installer Postman
1. Télécharger Postman : [https://www.postman.com/downloads/](https://www.postman.com/downloads/)  
2. Installer l’application sur ton ordinateur.

### Démarrer l’API
Dans le terminal, à la racine du projet :
```bash
npm install
npm run dev
```

### Utiliser Postman

Ouvrir Postman.

Cliquer sur `+ New Tab`.

Choisir la méthode `HTTP (GET, POST, PUT, DELETE)`.

Entrer l’URL complète de l’endpoint : 
```bash
- http://localhost:3000/projects. (Pour la liste des projets soumis)
- http://localhost:3000/api/projects/<id-du-projet>/grade. (Permettre à un professeur de noter un projet)
- http://localhost:3000/api/projects/course/<nom-du-cours>. (Filtre par nom de cours)
```

Cliquer sur Send.

Observer la réponse JSON dans la fenêtre en bas
