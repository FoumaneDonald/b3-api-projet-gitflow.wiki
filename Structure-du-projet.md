# 🧱 Structure du Projet et Git Flow

## 📂 Arborescence type

### Option TypeScript :
ProjetAPI/
├── src/
│ ├── routes/
│ │ └── projects.ts
│ ├── utils/
│ └── server.ts
│
├── db.json
├── package.json
├── tsconfig.json
└── .github/
└── workflows/
├── ci.yml
└── llm-review.yml

## 🌿 Git Flow – Organisation des branches

| Branche | Rôle |
|----------|------|
| `main` | Contient les versions stables |
| `develop` | Branche de développement |
| `feature/*` | Branche de fonctionnalités |

## 🔀 Workflow de Développement

1. Se placer sur `develop` via les commandes : 
```bash
   git switch develop
   git pull origin develop
```

2. Créer une branche pour une nouvelle fonctionnalité : 
```bash
   git switch -c feature/add-post-project
``` 
3. Coder la fonctionnalité en question 
4. Effectuer un commit avec un message clair : 
```bash
   git commit -m "Feat: POST /projects(fixes #1)"
```

5. Pousser et ouvrir une Pull Request vers la branche de base `develop`
6. Pour chaque Pull Request, choisir deux reviewers dans le groupe 
7. Merge via Squash & Merge

## ⚔️ Gestion des Conflits

Utiliser les commandes suivantes pour gérer les conflits : 
```bash
   git fetch origin
   git merge develop
```

# Résoudre les conflits
Les suivantes pour résoudre ces conflits :
```bash
   git add .
   git commit
   git push
```