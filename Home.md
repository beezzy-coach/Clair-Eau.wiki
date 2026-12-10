# 💧 Clair'Eau

> **L'eau de ma commune, en clair** : Clair'Eau rassemble les données publiques sur l'eau (qualité de l'eau du robinet, rivières, nappes, restrictions sécheresse) et les explique sans jargon, en quelques secondes.

**Clair'Eau est un projet open source** développé ticket après ticket, avec une revue de code systématique.

Le squelette fonctionne déjà de bout en bout (base → API → règles de lecture des analyses → interface). Les fonctionnalités manquantes sont marquées dans le code par :

```python
# TODO: À implémenter par le développeur (EAU-0XX)
```

… et chaque `EAU-0XX` correspond à une User Story détaillée dans le [Backlog](Backlog) et à une **issue GitHub** suivie sur le **kanban du projet**.

> 💡 **Pas besoin d'appeler les API publiques pour commencer.** Le seed injecte 8 communes et 12 mois d'analyses **factices** (`USE_MOCK_DATA=true`). Les tickets « api & intégration » branchent ensuite les vraies sources : Hub'Eau, VigiEau et l'API Géo.

---

## 🧱 Stack

| Couche | Techno |
|---|---|
| Frontend | React 18, TypeScript, Vite, React Router |
| Backend | Python 3.12, FastAPI, Pydantic v2 |
| Base de données | PostgreSQL 16 + PostGIS, SQLAlchemy 2, Alembic |
| Tests | pytest (+ doctests), TestClient FastAPI |
| Infra locale | Docker Compose |
| Sources de données | [Hub'Eau](https://hubeau.eaufrance.fr/) (eau potable, hydrométrie, piézométrie), [VigiEau](https://vigieau.gouv.fr/) (sécheresse), [API Géo](https://geo.api.gouv.fr/) (communes) |

## 🚀 Démarrage rapide

**Prérequis :** [Docker Desktop](https://www.docker.com/products/docker-desktop/) et Git. C'est tout.

```bash
git clone https://github.com/beezzy-coach/Clair-Eau.git
cd Clair-Eau
cp .env.example .env
docker compose up --build
```

Puis ouvrir :

| Service | URL |
|---|---|
| 🖥️ Application | http://localhost:5173 |
| 📘 API — doc interactive (Swagger) | http://localhost:8000/docs |
| 🔌 API — santé | http://localhost:8000/health |
| 💧 API — eau de Rennes | http://localhost:8000/api/communes/35238/eau-potable |
| 🗄️ Adminer (UI SQL) | http://localhost:8080 — système *PostgreSQL*, serveur `db`, utilisateur/mot de passe/base `claireau` |

Au démarrage, le backend applique les migrations et injecte les **données de démo** : 8 communes (Rennes, Lyon, Toulouse, Châteaudun…) avec une analyse par mois sur 12 mois. Châteaudun a des nitrates proches de la limite, Montluçon est en restriction « crise » : de quoi tester tous les cas.

### Sans Docker (optionnel)

```bash
# Terminal 1 — base de données seule
docker compose up db

# Terminal 2 — API
cd backend
python -m venv .venv && source .venv/bin/activate   # Windows : .venv\Scripts\activate
pip install -r requirements-dev.txt
alembic upgrade head && python -m app.seed
uvicorn app.main:app --reload

# Terminal 3 — frontend
cd frontend
npm install
npm run dev
```

> 💡 Si l'API n'est pas joignable, le frontend affiche des **données factices** (avec un bandeau d'avertissement) : vous pouvez travailler sur l'UI seule.

### Commandes utiles

```bash
cd backend && pytest                    # tests (dont les doctests de app/services)
cd backend && ruff check . && mypy app  # lint + typage
cd backend && alembic revision --autogenerate -m "..."   # nouvelle migration
cd frontend && npm run build            # build de production du front
docker compose down -v                  # tout arrêter ET effacer la base
```

## ✅ Ce qui est déjà fait / 🚧 ce qui reste à faire

| Fonctionnalité | État |
|---|---|
| Docker Compose (PostgreSQL + PostGIS, API, front, Adminer) | ✅ |
| Modèles `Commune`, `WaterSample` + migration + seed de 12 mois | ✅ |
| Lecture des analyses : statut par paramètre, verdict, explications | ✅ (verdict « à surveiller » : EAU-006) |
| Construction des requêtes Hub'Eau et lecture des réponses (sans réseau) | ✅ |
| `GET /api/communes`, `/eau-potable`, `/restrictions` (factices) | ✅ |
| Pages Accueil (recherche), Fiche commune, Comprendre, Les données | ✅ (partielles) |
| Vraies données : API Géo, Hub'Eau, VigiEau | 🚧 EAU-012, EAU-020, EAU-024 |
| Historique et tendances | 🚧 EAU-009, EAU-010 |
| Rivières, nappes, cartes (PostGIS, Leaflet) | 🚧 EAU-016 à EAU-019, EAU-026, EAU-027 |
| Alertes par e-mail et notifications | 🚧 EAU-023, EAU-035 |
| CI GitHub Actions, tests de bout en bout | 🚧 EAU-028, EAU-029 |

## 💬 Communication

L'équipe échange dans **[Discussions](https://github.com/beezzy-coach/Clair-Eau/discussions)** (annonces, questions techniques, entraide, idées, points hebdo, sondages). Commencez par le message de bienvenue épinglé et présentez-vous ! Les règles d'usage sont dans [Contribuer](Contribuer).

## 🤝 Contribuer

Lisez [Contribuer](Contribuer), choisissez un ticket 🟢 dans la colonne **À faire** du kanban et lancez-vous !

## 📄 Licence

MIT.
