Welcome to the b3-api-projet-gitflow wiki!
# 📘 ProjetAPI – Gestion des Soumissions Étudiantes

Bienvenue dans la documentation du ProjetAPI.

## 🎯 Objectif du projet
Ce projet a pour but de construire une API REST simple pour gérer les soumissions de projets étudiants dans le cadre du module Versionning avec Git et Github

L'objectif principal est d'apprendre à :
- Travailler en équipe sur GitHub en suivant le modèle Git Flow ;
- Utiliser des Git Hooks pour garantir la qualité du code avant chaque commit ;
- Gérer les Pull Requests, Revues de code, et Conflits de merge ;
- Mettre en place une intégration continue (CI) avec GitHub Actions ;
- Intégrer une revue automatique par IA (LLM) ;
- Publier des releases de version.

---

## 👥 Équipe
Chaque groupe est composé de 5 étudiants, avec un Lead / Maintainer responsable :
- de la création du dépôt,
- des merges finaux,
- et de la configuration GitHub (branches, CI/CD, etc.).

---

## 💻 Technologies
Deux choix possibles pour le backend :
- Option A : Node.js + Express.js + Zod  
 

Les données sont enregistrées dans un fichier `db.json` situé à la racine du projet.

---

## 🧩 Fonctionnalités
| Endpoint | Description |
|-----------|--------------|
| POST /projects | Ajouter un projet étudiant |
| GET /projects | Lister tous les projets |
| GET /projects/:id | Récupérer un projet par ID |
| PUT /projects/:id/grade | Noter un projet |
| DELETE /projects/:id | Supprimer une soumission |
| GET /projects/course/:courseName | Lister les projets d’un cours |

## 🗂️ Structure du Wiki

1. [Installation](Installation)  
2. [Structure du Projet](Structure_du_Projet)  
3. [Utilisation de l’API](Utilisation_API)  
4. [Workflow DevOps](Workflow_DevOps)  
5. [Collaboration GitHub](Collaboration_GitHub)  
6. [Release](Release)  
7. [Annexes](Annexes)