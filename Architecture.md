# Architecture technique — Clair'Eau

## 1. Vue d'ensemble

```
┌──────────────┐   HTTP/JSON   ┌────────────┐   SQL   ┌────────────────────┐
│ React (Vite) │ ◀───────────▶ │  FastAPI   │ ──────▶ │ PostgreSQL+PostGIS │  (cache des données publiques)
│   :5173      │               │   :8000    │         └────────────────────┘
└──────────────┘               └─────┬──────┘
                                     │ HTTPS (USE_MOCK_DATA=false)
                 ┌───────────────────┼────────────────────┐
                 ▼                   ▼                    ▼
             Hub'Eau              VigiEau          geo.api.gouv.fr
      (eau potable, hydro,     (restrictions)        (communes)
         piézométrie)
```

### Points d'attention

- Les tables sont un **cache** : la source de vérité reste l'API publique.
- Les fonctions de `app/services/` sont pures (pas de réseau, pas de base) et testées par doctests ; les appels HTTP sont isolés et testés avec des réponses enregistrées.

## 2. Modèle de données

| Table | Colonnes principales |
|---|---|
| `communes` | insee (clé), name, postcode, department, population, lat, lon — géométrie PostGIS : EAU-026 |
| `water_samples` | id, insee, network_name (UDI), sampled_at, parameter_code (SANDRE), parameter_label, value, unit, limit_value, source_url |

## 3. Arborescence

```
backend/app/
  core/        config, base de données
  routers/     communes, water (eau potable), restrictions, health
  services/    quality.py (statut, verdict, explications), hubeau.py (requêtes et réponses Hub'Eau)
  mock_data.py communes et paramètres factices
  seed.py      données de démo
frontend/src/
  pages/       Accueil, Fiche commune, Comprendre, Les données
  components/  Header, SearchBox, VerdictCard, StatTile, MockDataNotice
  lib/         http.ts (appels + repli factice), api.ts, mockData.ts
```

## 4. API REST

| Méthode | Route | Description |
|---|---|---|
| GET | `/health` | État de l'API et de la base |
| GET | `/api/communes?q=ren` | Recherche de communes |
| GET | `/api/communes/{insee}` | Détail d'une commune |
| GET | `/api/communes/{insee}/eau-potable` | Dernière analyse et verdict |
| GET | `/api/communes/{insee}/eau-potable/historique?parameter=1340` | Historique (EAU-009) |
| GET | `/api/communes/{insee}/restrictions` | Restrictions sécheresse |

## 5. Configuration

`.env.example` : base, JWT, `USE_MOCK_DATA` (données factices ou API réelles).

## 6. Stratégie de tests

- **Doctests** dans `app/services/` ; **tests d'API** dans `backend/tests/`.
- Jamais d'appel réseau dans les tests : réponses JSON enregistrées dans `backend/tests/fixtures/`.
- Un test lié à un ticket non fait est marqué `@pytest.mark.skip(reason="EAU-0XX")`.
