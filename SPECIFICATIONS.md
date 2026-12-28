# Cahier des charges : Forge

## 1. Contexte et objectif
Forge est un projet réalisé à IAI dans le cadre d'un projet scolaire qui nous permettra d'expérimenter la qualité de code et les tests automatisés notament avec `pytest`, `TDD`, `couverture de code `, `type hints` et `mypy`, `Ruff`, `pre-commit` .

## 2. Périmètre
**Inclus :**
- Gestion des produits (nom, prix, seuil d'alerte) 
- Gestion des mouvements de stock (entrées et sorties)
- Calcul du stock à partir des mouvements
- API REST (Django REST Framework)
- Test automatisés, rapport de couverture et chaines de vérification qualité (Ruff, mypy, pre-commit, CI)

**Exclus pour cette version :**
- Authentification et gestion des rôles
- Multi-entrepôts
- Paiements et facturation 
- Tableau de bord et graphiques

## 3. Utilisateurs
Le **gestionnaire de stock**, qui doit connaître à tout moment la quantité disponible de chaque produit, enregistrer ce qui entre et ce qui sort, et être preévenu quand un produit se fait rare.

## 4. Besoins fonctionnels
| Fonctionnalités | Priorité |
|---|---|
| Créer et lister les produits | **++++** |
| Enrégistrer une entrée de stock | **++++** |
| Enregistrer une sortie de stock | **++++** |
| Refuser une sortie supérieure au stock disponible | **++++** |
| Consulter le stock actuel d'un produit | **++++** |
| Exposer ces fonctions via une API REST | **++++** |
| Alerte quand le stock passe sous le seuil | **+++** |
| Interface web Next.js (liste des produits, formulaire de mouvement) | **+++** |
| Calcul de la valeur totale du stock | **+++** |
| Authentification des utilisateurs | **++** |

Le détail de chaque fonctionnalité (critères d'acceptation) est dans les issues GitHub qui forment le Product Backlog.



## 5. Besoins non fonctionnels

- **Qualité :** tests pytest, couverture de code minimale de 90 %, aucune erreur Ruff ni mypy
- **Fiabilité :** le stock d'un produit n'est jamais négatif, il est calculé à partir des mouvements et jamais saisi à la main
- **Sécurité :** aucun secret dans Git, configuration par variables d'environnement
- **Maintenabilité :** code typé (type hints), formaté automatiquement, historique Git lisible (un commit par modification, messages Conventional Commits)
- **Déploiement :** voir DEPLOIEMENT.md

## 6. Contraintes

- Backend Django, frontend Next.js
- Aucun code écrit ou généré par une IA
- Branche `main` protégée : aucun push direct, tout passe par une PR relue par un coéquipier
- Frontend sur Vercel, backend et base PostgreSQL sur Render (voir DEPLOIEMENT.md)
- Délai : démo prévue le [À COMPLÉTER]

## 7. Méthode de travail

Équipe de quatre personnes, méthode Scrum, sprints d'une semaine.

**Rôles.** Les rôles de Product Owner et de Scrum Master tournent à chaque sprint. Tous les membres sont Developers et participent au code, aux tests et aux relectures.

| Sprint | Product Owner | Scrum Master |
|---|---|---|
| 1 | Clark | Trésor |
| 2 | Trésor | Imma |
| 3 | Imma | Kevin |
| 4 | Kevin | Clark |

- Le Product Owner ordonne le Product Backlog, précise les critères d'acceptation et accepte ou refuse les stories à la Review.
- Le Scrum Master anime les cérémonies, tient le compte rendu de sprint, veille au respect de la Definition of Done et lève les blocages.
- Les Developers estiment, réalisent et relisent le travail.

**Cérémonies :** Sprint Planning en début de semaine, point quotidien de 15 minutes (ou message écrit), Sprint Review et Retrospective en fin de semaine. Un compte rendu par sprint est conservé dans `docs/sprints/`.

**Outils :** GitHub Projects (tableau), issues (user stories), PR (livraison).

**Definition of Done.** Une story est terminée quand :
- [ ] Les critères d'acceptation de l'issue sont remplis
- [ ] Les tests pytest sont écrits (de préférence avant le code) et passent
- [ ] La couverture n'est pas inférieure au seuil fixé
- [ ] Ruff et mypy ne signalent aucune erreur
- [ ] Le hook pre-commit passe
- [ ] La PR est relue et approuvée par un coéquipier
- [ ] Le code est mergé sur `main` et la branche supprimée

## 8. Livrables

- Dépôt GitHub (code, tests, configuration qualité, historique de commits)
- Rapport de couverture de code (HTML)
- Workflow CI GitHub Actions
- Documentation : README, CONTRIBUTING, DEPLOIEMENT, ce cahier des charges, comptes rendus de sprints
- Présentation du sujet n°13
- Démonstration en direct

## 9. Planning prévisionnel

Le travail avance fonctionnalité par fonctionnalité. Chaque fonctionnalité est livrée de bout en bout (modèle, règle métier, tests, API) et n'est terminée que si la Definition of Done est respectée. Le nombre de fonctionnalités par sprint est décidé à chaque Sprint Planning, d'après ce qui a réellement été livré au sprint précédent.

**Ordre prévu :**

0. Mise en place de la chaîne qualité (pytest, couverture, Ruff, mypy, pre-commit)
1. Créer et lister des produits
2. Enregistrer une entrée de stock et consulter le stock d'un produit
3. Enregistrer une sortie de stock, refusée si elle dépasse le stock disponible
4. Alerte quand le stock passe sous le seuil
5. CI GitHub Actions
6. Interface web Next.js et déploiement (si le temps le permet)

Le dernier sprint avant la démo est réservé à la répétition, à la présentation et aux imprévus : aucune nouvelle fonctionnalité n'y est engagée.

Le planning sera ajusté à chaque Sprint Planning en fonction de ce qui a réellement été livré.

## 10. Risques

| Risque | Plan B |
|---|---|
| Manque de temps pour le frontend | Le couper : le backend avec ses tests suffit pour la démo |
| Conflits Git entre quatre développeurs | PR petites, synchronisation fréquente avec `main` |
| Seuil de couverture trop ambitieux | Partir bas, relever en rétrospective |
| Base PostgreSQL gratuite qui expire sur Render | Recréer la base ou prévoir un export des données |
| Désaccord sur le contrat d'API entre front et back | Définir ensemble les endpoints et formats JSON avant de coder |

