# Déploiement (décisions et pense-bête)

## Décision

| Partie | Plateforme | Dossier |
|---|---|---|
| Frontend (Next.js) | [Vercel](https://vercel.com/docs) | `frontend/` (Root Directory) |
| Backend (Django, API) | [Render](https://render.com/docs/deploy-django) (web service) | `backend/` |
| Base de données | PostgreSQL sur Render | |

Deux applications distinctes qui communiquent en HTTPS : le navigateur charge Next.js, qui appelle l'API Django en JSON.

## À faire dès le développement

- Aucune valeur en dur : tout ce qui change selon l'environnement passe par des variables d'environnement.
- Jamais de secret dans Git. Le `.env` est ignoré, et on commite un `.env.example` avec les noms des variables sans leurs valeurs.

### Variables backend (Django)

- `SECRET_KEY` (en générer une nouvelle pour la production, celle du dépôt est publique)
- `DEBUG` (`False` en production)
- `ALLOWED_HOSTS`
- `DATABASE_URL`
- `CORS_ALLOWED_ORIGINS` et `CSRF_TRUSTED_ORIGINS` (URL du frontend déployé)

### Variables frontend (Next.js)

- `NEXT_PUBLIC_API_URL` (URL de l'API Django)

## Checklist avant mise en ligne (backend)

- [ ] `DEBUG = False`
- [ ] Nouvelle `SECRET_KEY` en variable d'environnement
- [ ] `ALLOWED_HOSTS`, `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS` renseignés
- [ ] PostgreSQL à la place de SQLite (`dj-database-url` + `psycopg`)
- [ ] `gunicorn` et `whitenoise` dans `requirements.txt`
- [ ] `python manage.py collectstatic` et `python manage.py migrate` au déploiement
- [ ] `python manage.py check --deploy` sans avertissement

Référence : [checklist officielle Django](https://docs.djangoproject.com/en/stable/howto/deployment/checklist/)

## Limites connues du plan gratuit (à revérifier avant de déployer)

- Render : le service se met en veille après une période d'inactivité, le premier chargement est lent (ouvrir l'URL avant une démo).
- Render : le système de fichiers est éphémère, donc SQLite ne survit pas en production.
- Render : la base PostgreSQL gratuite a une durée de vie limitée, prévoir un plan B (base payante, hébergement ailleurs, ou export/réimport des données).
- Vérifier les conditions d'usage du plan gratuit de Vercel.

Pages à consulter : [Render free](https://render.com/docs/free), [Render pricing](https://render.com/pricing).