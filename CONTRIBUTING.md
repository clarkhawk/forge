# Contribuer

Repo : https://github.com/clarkhawk/forge

## Règles absolues

1. **Ne jamais pusher directement sur `main`.** Tout passe par une branche et une Pull Request (PR).
2. **Ne jamais utiliser `git add .` ni `git add -A`.** On ajoute chaque fichier ou dossier modifié explicitement, avec un commit dédié qui décrit clairement la modification.
3. **Aucun code écrit ou généré par une IA** (ChatGPT, Copilot, Claude, agents, etc.) dans le projet. Toute PR contenant du code généré par IA sera refusée.

## Structure du projet

```
forge/
├── backend/     Django (API REST) : manage.py, config/, apps, .venv/ (local, non versionné)
├── frontend/    Next.js (React, TypeScript, Tailwind)
├── .pre-commit-config.yaml
└── CONTRIBUTING.md
```

## Prérequis

- Accès en écriture au repo (invitation de `clarkhawk` à accepter) et une [clé SSH ajoutée à GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)
- Python 3 et `pip`
- Node.js (version récente) et `npm`, voir les [prérequis Next.js](https://nextjs.org/docs/app/getting-started/installation)

## Workflow Git

Cloner le repo (une seule fois) :

```bash
git clone git@github.com:clarkhawk/forge.git
```

```bash
cd forge
```

Avant chaque nouvelle tâche, se synchroniser avec `main` :

```bash
git checkout main
```

```bash
git pull origin main
```

Créer sa branche :

```bash
git checkout -b feature/nom-de-la-feature
```

Après avoir travaillé, voir les fichiers modifiés :

```bash
git status
```

Relire les changements d'un fichier avant de l'ajouter :

```bash
git diff chemin/du/fichier.py
```

Ajouter UN fichier (ou UN dossier) puis le commit avec un message précis :

```bash
git add chemin/du/fichier.py
```

```bash
git commit -m "feat(backend): ajout de la vue de liste des produits"
```

Répéter ces deux commandes pour chaque fichier ou dossier modifié, puis pusher la branche :

```bash
git push -u origin feature/nom-de-la-feature
```

Ouvrir une PR vers `main` : https://github.com/clarkhawk/forge/pulls

Après le merge de la PR, nettoyer en local :

```bash
git checkout main
```

```bash
git pull origin main
```

```bash
git branch -d feature/nom-de-la-feature
```

## Lancer le backend (Django)

Depuis la racine du repo :

```bash
cd backend
```

Créer et activer l'environnement virtuel :

```bash
python3 -m venv .venv
```

```bash
source .venv/bin/activate
```

Installer les dépendances (application et outils de qualité) :

```bash
pip install -r requirements-dev.txt
```

Installer le hook pre-commit (une seule fois par clone, il lance les vérifications avant chaque commit) :

```bash
pre-commit install
```

Appliquer les migrations :

```bash
python manage.py migrate
```

Lancer le serveur (http://127.0.0.1:8000) :

```bash
python manage.py runserver
```

Si vous avez un ancien `.venv` à la racine du repo (créé avant le déplacement dans `backend/`), vous pouvez le supprimer : il ne sert plus.

## Lancer le frontend (Next.js)

Dans un autre terminal, depuis la racine du repo :

```bash
cd frontend
```

Installer les dépendances :

```bash
npm install
```

Lancer le serveur (http://localhost:3000) :

```bash
npm run dev
```

## Conventions

- Nom de branche : `feature/...`, `fix/...`, `docs/...`, `chore/...`, `refactor/...`
- Un commit = un fichier ou un dossier + une modification clairement décrite
- Messages de commit : [Conventional Commits](https://www.conventionalcommits.org/fr/v1.0.0/) (`feat(portée):`, `fix(portée):`, `docs:`, `refactor:`, `chore:`), le message dit QUOI a changé et OÙ (portée : `backend`, `frontend`, ou le nom de l'app)
- Une PR = un sujet, petite et lisible
- Au moins une review d'un coéquipier avant merge
- Ne jamais committer `.env`, `db.sqlite3`, `.venv/`, `node_modules/`, `.next/` ni de secrets
- Dépendances backend : ajouter la ligne à la main (avec sa version) dans `backend/requirements.txt` si l'application en a besoin, ou dans `backend/requirements-dev.txt` si c'est un outil de développement. Ne jamais faire `pip freeze > requirements.txt`
- Frontend : committer `package.json` et `package-lock.json` si une dépendance est ajoutée
- Avant d'ouvrir une PR, depuis `backend/` avec le `.venv` actif : `pytest`, `ruff check .`, `ruff format --check .` et `mypy .` (ou `pre-commit run --all-files`). Depuis `frontend/` : `npm run lint` et `npm run build`