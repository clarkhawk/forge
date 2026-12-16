# Contribuer

Repo : https://github.com/clarkhawk/forge

## Règles absolues

1. **Ne jamais pusher directement sur `main`.** Tout passe par une branche et une Pull Request (PR).
2. **Ne jamais utiliser `git add .` ni `git add -A`.** On ajoute chaque fichier ou dossier modifié explicitement, avec un commit dédié qui décrit clairement la modification.
3. **Aucun code écrit ou généré par une IA** (ChatGPT, Copilot, Claude, agents, etc.) dans le projet. Toute PR contenant du code généré par IA sera refusée.

## Cas A : sans accès en écriture au repo (fork)

Forker le repo depuis https://github.com/clarkhawk/forge (bouton **Fork**), puis cloner VOTRE fork (remplacer `VOTRE_USER` par votre pseudo GitHub) :

```bash
git clone git@github.com:VOTRE_USER/forge.git
```

```bash
cd forge
```

Ajouter le repo d'origine comme `upstream` :

```bash
git remote add upstream git@github.com:clarkhawk/forge.git
```

Se synchroniser avant chaque nouvelle branche :

```bash
git checkout main
```

```bash
git pull upstream main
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
git commit -m "feat(app): ajout de la vue de liste des projets"
```

Répéter ces deux commandes pour chaque fichier ou dossier modifié, puis pusher sur son fork :

```bash
git push origin feature/nom-de-la-feature
```

Ouvrir ensuite une PR depuis votre fork vers `main` : https://github.com/clarkhawk/forge/pulls

## Cas B : avec invitation (accès en écriture)

```bash
git clone git@github.com:clarkhawk/forge.git
```

```bash
cd forge
```

```bash
git checkout main
```

```bash
git pull origin main
```

```bash
git checkout -b feature/nom-de-la-feature
```

Après avoir travaillé, pour chaque fichier ou dossier modifié :

```bash
git add chemin/du/fichier.py
```

```bash
git commit -m "fix(models): correction de la contrainte unique sur Projet.nom"
```

Puis pusher la branche :

```bash
git push origin feature/nom-de-la-feature
```

Ouvrir une PR vers `main` : https://github.com/clarkhawk/forge/pulls

## Lancer le projet en local

```bash
python3 -m venv .venv
```

```bash
source .venv/bin/activate
```

```bash
pip install -r requirements.txt
```

```bash
python manage.py migrate
```

```bash
python manage.py runserver
```

## Conventions

- Nom de branche : `feature/...`, `fix/...`, `docs/...`
- Un commit = un fichier ou un dossier + une modification clairement décrite
- Messages de commit : [Conventional Commits](https://www.conventionalcommits.org/fr/v1.0.0/) (`feat(portée):`, `fix(portée):`, `docs:`, `refactor:`), le message dit QUOI a changé et OÙ
- Une PR = un sujet, petite et lisible
- Au moins une review d'un coéquipier avant merge
- Ne jamais committer `.env`, `db.sqlite3`, `.venv/` ni de secrets
- Mettre à jour `requirements.txt` si une dépendance est ajoutée
- Lancer `python manage.py test` avant d'ouvrir une PR