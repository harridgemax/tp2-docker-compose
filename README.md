# TP2 — Docker Compose : stack multi-services

**DevOps · Bachelor 3 Développement · 2025/2026**

---

## Contexte

Une application découpée en 3 services déjà containerisés (API Node.js, Frontend Nginx, PostgreSQL). Les Dockerfiles sont fournis. L'objectif est d'écrire le `docker-compose.yml` qui fait fonctionner tous les services ensemble, persiste les données PostgreSQL, et ajoute Adminer pour administrer la base.

---

## Structure du projet

```
SujetTP2/
├── api/
│   ├── index.js          # API Node.js (lecture/écriture PostgreSQL)
│   ├── package.json
│   └── Dockerfile
├── frontend/
│   ├── index.html        # Interface web
│   └── Dockerfile
├── docker-compose.yml    # Configuration de la stack
├── .env                  # Variables d'environnement (ne pas commiter)
└── README.md             # Ce fichier
```

---

## Services

| Service | Image | Port | Rôle |
|---------|-------|------|------|
| `frontend` | nginx:alpine (build local) | 8080 | Interface web |
| `api` | node:18-alpine (build local) | 3000 | API REST Node.js |
| `database` | postgres:15-alpine | aucun (interne) | Base de données PostgreSQL |
| `adminer` | adminer | 8081 | Interface d'administration BDD |

---

## Prérequis

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installé et lancé

---

## Lancer le projet

### 1. Créer le fichier `.env`

À la racine du projet, crée un fichier `.env` avec le contenu suivant :

```env
DB_PASSWORD=tp2password
```

> Ce fichier contient le mot de passe de la base de données. Il ne doit jamais être commité.

### 2. Lancer la stack

```bash
docker compose up --build
```

Attends que tous les services soient démarrés. Tu dois voir :

```
✔ Container sujettp2-database-1  Started
✔ Container sujettp2-frontend-1  Started
✔ Container sujettp2-api-1       Started
✔ Container sujettp2-adminer-1   Started
```

### 3. Accéder aux services

| Service | URL |
|---------|-----|
| Frontend | http://localhost:8080 |
| API (health) | http://localhost:3000/health |
| Adminer | http://localhost:8081 |

---

## Utiliser l'application

1. Ouvre **http://localhost:8080**
2. Tape un message dans le champ et clique **Envoyer**
3. Le message s'affiche dans la liste — il est stocké dans PostgreSQL

---

## Adminer (interface base de données)

1. Ouvre **http://localhost:8081**
2. Connecte-toi avec :
   - Système : `PostgreSQL`
   - Serveur : `database`
   - Utilisateur : `tp2user`
   - Mot de passe : `tp2password`
   - Base : `tp2db`
3. La table `messages` est visible avec toutes les données

---

## Arrêter la stack

```bash
docker compose down
```

> Les données sont **conservées** grâce au volume nommé `db_data`. Relancer avec `docker compose up -d` restaure tous les messages.

Pour tout supprimer (y compris les données) :

```bash
docker compose down -v
```

---

## Variables d'environnement

| Variable | Valeur par défaut | Description |
|----------|-------------------|-------------|
| `DB_PASSWORD` | à définir dans `.env` | Mot de passe PostgreSQL |
| `DB_HOST` | `database` | Nom du service BDD dans Compose |
| `DB_PORT` | `5432` | Port PostgreSQL |
| `DB_NAME` | `tp2db` | Nom de la base |
| `DB_USER` | `tp2user` | Utilisateur PostgreSQL |
| `PORT` | `3000` | Port de l'API |

---

## Critères de réussite

| Critère | Vérification |
|---------|-------------|
| Frontend accessible | http://localhost:8080 affiche la page |
| API accessible | http://localhost:3000/health → `{"status":"ok"}` |
| Communication API - BDD | Envoyer un message depuis le frontend : il s'affiche |
| BDD non exposée | Aucun port publié pour le service `database` |
| Adminer accessible | http://localhost:8081 affiche l'interface |
| Données persistantes | Messages survivent à `docker compose down` puis `docker compose up -d` |
| Pas de secrets en dur | `findstr /i "password" docker-compose.yml` → uniquement `${DB_PASSWORD}` |
