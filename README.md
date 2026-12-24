# Plateforme de traduction sécurisée : backend

API qui traduit un texte du français vers l'anglais et inversement, réservée aux utilisateurs connectés.

Interface associée : [frontend Next.js](https://github.com/manalfarouq/Plateforme-de-Traduction-Securisee-Frontend).

## Vue d'ensemble

```mermaid
flowchart LR
  U[Client] -->|texte et jeton JWT| A[API FastAPI]
  A -->|comptes et rôles| D[(PostgreSQL)]
  A -->|texte| H[Hugging Face<br/>opus-mt-fr-en et opus-mt-en-fr]
```

Les mots de passe sont hachés avec bcrypt. Le jeton contient le nom et le rôle (`user` ou `admin`) et expire après 24 heures.

## Démarrage

Il faut un jeton [Hugging Face](https://huggingface.co/settings/tokens) et Docker.

```bash
git clone https://github.com/manalfarouq/Plateforme-de-Traduction-Securisee-Backend.git
cd Plateforme-de-Traduction-Securisee-Backend
cp .env.example .env        # renseigner le jeton, la clé JWT et la base
docker compose up -d --build
docker compose exec -T db sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB"' < init.sql
```

`DB_USER` doit valoir `traduction_user`, l'utilisateur prévu dans `init.sql`. Une clé JWT se génère avec `openssl rand -hex 32`. Documentation interactive : `http://localhost:8000/docs`.

<details>
<summary>Sans Docker</summary>

Python 3.11 et PostgreSQL 15. Créer la base et l'utilisateur, exécuter `init.sql`, puis :

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
```

</details>

## API

Le jeton se passe dans l'en-tête `token`.

| Route | Rôle | Accès |
|---|---|---|
| `POST /register/register` | créer un compte | libre |
| `POST /login/login` | obtenir un jeton | libre |
| `POST /traduction/traduire/fr-en` | français vers anglais | connecté |
| `POST /traduction/traduire/en-fr` | anglais vers français | connecté |
| `GET /admin/users` | liste des comptes | admin |
| `GET /data/TestJWT` | vérifier un jeton | connecté |

```bash
curl -X POST http://localhost:8000/traduction/traduire/fr-en \
  -H "token: <jeton>" -H "Content-Type: application/json" \
  -d '{"text": "Bonjour le monde"}'
```

## Tests

Deux tests (`pytest tests/ -v`) vérifient la connexion et le refus d'une route protégée sans jeton. Ils demandent une base PostgreSQL, que GitHub Actions démarre à chaque push.

## Limites

- Le code qui permet de créer un compte admin est écrit dans le code source : à remplacer par une variable d'environnement avant tout usage réel.
- Le texte est envoyé à Hugging Face : la plateforme protège l'accès, pas la confidentialité des documents.
- Toutes les origines CORS sont acceptées, et la traduction elle-même n'est pas testée.
