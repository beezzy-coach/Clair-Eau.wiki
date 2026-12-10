# Backlog Clair'Eau

Chaque User Story correspond à une **issue GitHub** suivie sur le kanban du projet. Le niveau est donné par la pastille : 🟢 débutant · 🟡 intermédiaire · 🔴 avancé. Une story qui dépend d'une autre reste dans la colonne **Backlog** du kanban tant que la première n'est pas terminée.

> Ajoutez ici toute nouvelle story (même format), puis créez l'issue correspondante.

## 🟢 Débutant

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| EAU-001 | Créer une page 404 personnalisée | frontend | — |
| EAU-002 | Recherche de commune sans accents ni tirets | backend, base de données | — |
| EAU-003 | Recherche : anti-rebond et navigation au clavier | frontend, ux/ui | — |
| EAU-004 | Paramètres inconnus : lien et journalisation | backend | — |
| EAU-005 | Rédiger la page « Comprendre les analyses » | documentation, analyse fonctionnelle | — |
| EAU-006 | Verdict « à surveiller » | backend, data | — |
| EAU-007 | Rendre l'interface responsive (menu burger, tableau) | ux/ui, frontend | — |
| EAU-008 | Partager la fiche d'une commune | frontend | — |
| EAU-011 | Tests de l'API communes et eau potable | tests & qualité, backend | — |
| EAU-013 | Limites à double borne (pH) | backend | — |
| EAU-014 | Afficher les nombres à la française | frontend | — |
| EAU-021 | Afficher la fraîcheur de chaque source | frontend, backend | — |
| EAU-025 | Détail des usages interdits et autorisés | frontend, ux/ui | EAU-024 |
| EAU-032 | Audit d'accessibilité RGAA | ux/ui, tests & qualité | — |
| EAU-033 | Maquettes graphiques de la fiche commune | ux/ui | — |
| EAU-037 | Export CSV des analyses | backend | — |
| EAU-042 | Glossaire et cahier des charges : relecture | documentation, analyse fonctionnelle | — |
| EAU-046 | Version anglaise de l'interface | frontend | — |
| EAU-048 | Animer le kanban et la définition de « terminé » | gestion de projet | — |

## 🟡 Intermédiaire

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| EAU-009 | Historique d'un paramètre sur 12 mois | backend, frontend, data | — |
| EAU-010 | Calculer la tendance d'un paramètre | data, backend | EAU-009 |
| EAU-012 | Rechercher toutes les communes avec l'API Géo | api & intégration, backend | — |
| EAU-015 | Comparer deux communes | frontend, ux/ui | — |
| EAU-016 | Carte de la commune | frontend, géomatique | — |
| EAU-017 | Hauteur des rivières proches (hydrométrie) | api & intégration, backend, géomatique | EAU-026 |
| EAU-018 | Encart « Rivières et nappes » sur la fiche commune | frontend, ux/ui | EAU-017 |
| EAU-020 | Brancher les vraies analyses Hub'Eau | api & intégration, backend | — |
| EAU-023 | S'abonner aux alertes de ma commune | backend, frontend | EAU-022 |
| EAU-024 | Brancher les restrictions VigiEau | api & intégration, backend | — |
| EAU-026 | Géométries PostGIS des communes | base de données, géomatique | — |
| EAU-028 | Intégration continue GitHub Actions | devops, tests & qualité | — |
| EAU-029 | Tests de bout en bout Playwright | tests & qualité, frontend | EAU-028 |
| EAU-030 | API — Comptes « alertes » et préférences | backend, cybersécurité | EAU-023 |
| EAU-031 | Frontend — Espace « Mes communes » | frontend | EAU-030 |
| EAU-034 | Application installable (PWA) | mobile, frontend | EAU-007 |
| EAU-035 | Notifications push des alertes | mobile, backend | EAU-034 |
| EAU-036 | API ouverte et documentée | backend, documentation | — |
| EAU-038 | Espace pédagogique pour les écoles | documentation, frontend, ux/ui | — |
| EAU-040 | Signalement citoyen | backend, frontend | EAU-030 |
| EAU-041 | Interface de modération | frontend, backend, cybersécurité | EAU-040 |
| EAU-043 | Images Docker de production | devops, cloud | EAU-028 |
| EAU-044 | Cache HTTP et performances | backend, architecture | — |
| EAU-045 | Types TypeScript générés depuis l'OpenAPI | frontend, devops | EAU-028 |
| EAU-049 | Sécurité : en-têtes, CORS et dépendances | cybersécurité, devops | EAU-028 |
| EAU-050 | Tableau de bord de suivi (statistiques anonymes) | data, frontend | — |

## 🔴 Avancé

| Ticket | Titre | Compétences | Dépend de |
|---|---|---|---|
| EAU-019 | Niveau des nappes comparé aux années passées | data, api & intégration | EAU-026 |
| EAU-022 | Synchronisation nocturne des données | backend, devops | EAU-020 |
| EAU-027 | Contours des communes et carte de France | géomatique, frontend, data | EAU-026 |
| EAU-039 | Prévision du niveau des nappes | data, ia | EAU-019 |
| EAU-047 | Qualité des eaux de baignade | api & intégration, backend, frontend | EAU-026 |

## Détail des stories

### 🟢 EAU-001 — Créer une page 404 personnalisée

**Niveau :** 🟢 débutant

**User Story**
> En tant que **visiteur**, je veux voir une page claire quand je me trompe d'URL, afin de retrouver mon chemin.

**Critères d'acceptation**
- [ ] Une URL inexistante affiche « Fuite détectée ! 💧 Cette page n'existe pas. »
- [ ] Champ de recherche de commune directement sur la page 404.
- [ ] Lisible à 360 px, Header et pied de page visibles.

**Fichiers concernés :** `frontend/src/pages/NotFoundPage.tsx` (à créer), `frontend/src/App.tsx`
**💡 Indices :** route `path="*"` ; réutilisez `SearchBox`.


### 🟢 EAU-002 — Recherche de commune sans accents ni tirets

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant**, je veux trouver ma commune même si je tape « chateaudun » ou « saint etienne », afin de ne pas buter sur l'orthographe.

**Critères d'acceptation**
- [ ] La recherche ignore accents, majuscules, tirets et apostrophes.
- [ ] Tests avec « chateaudun », « st etienne », « l'isle ».

**Fichiers concernés :** `backend/app/routers/communes.py`, migration
**💡 Indices :** extension PostgreSQL `unaccent`, ou colonne normalisée calculée au seed.


### 🟢 EAU-003 — Recherche : anti-rebond et navigation au clavier

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant**, je veux choisir ma commune au clavier, afin d'aller vite et de pouvoir utiliser le site sans souris.

**Critères d'acceptation**
- [ ] Appel API au plus toutes les 300 ms pendant la frappe.
- [ ] Flèches ↑ ↓ pour se déplacer, Entrée pour choisir, Échap pour fermer.
- [ ] Rôles ARIA `combobox` / `listbox` / `option` corrects.

**Fichiers concernés :** `frontend/src/components/SearchBox.tsx`
**💡 Indices :** pattern « combobox » de l'ARIA Authoring Practices Guide.


### 🟢 EAU-004 — Paramètres inconnus : lien et journalisation

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant**, je veux une explication même pour les paramètres rares, afin de ne pas rester face à un code incompréhensible.

**Critères d'acceptation**
- [ ] Le texte générique renvoie vers la page « Comprendre les analyses ».
- [ ] Les codes inconnus sont journalisés une seule fois (niveau INFO) pour compléter le dictionnaire.

**Fichiers concernés :** `backend/app/services/quality.py`


### 🟢 EAU-005 — Rédiger la page « Comprendre les analyses »

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant**, je veux comprendre ce que signifie chaque paramètre et chaque limite, afin d'interpréter les résultats sans m'inquiéter à tort.

**Critères d'acceptation**
- [ ] Au moins 12 paramètres expliqués, avec la limite réglementaire et la source (ministère de la Santé, ARS).
- [ ] Une ancre par paramètre (`/comprendre#nitrates`) utilisée par la fiche commune.
- [ ] Relu par une autre personne de l'équipe.

**Fichiers concernés :** `frontend/src/pages/LearnPage.tsx`
**💡 Indices :** arrêté du 11 janvier 2007 relatif aux limites et références de qualité.


### 🟢 EAU-006 — Verdict « à surveiller »

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant**, je veux être prévenu quand un paramètre approche de sa limite, afin de suivre la situation de près.

**Critères d'acceptation**
- [ ] Règle R-03 : un paramètre au-delà de 75 % de sa limite donne le verdict « à surveiller » (si aucun dépassement).
- [ ] Le test `test_verdict_a_surveiller_above_vigilance_ratio` n'est plus ignoré et passe.
- [ ] Doctest ajouté.

**Fichiers concernés :** `backend/app/services/quality.py`, `backend/tests/test_quality.py`


### 🟢 EAU-007 — Rendre l'interface responsive (menu burger, tableau)

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant sur mobile**, je veux consulter Clair'Eau sur mon téléphone, afin de vérifier l'eau où que je sois.

**Critères d'acceptation**
- [ ] Menu burger sous 640 px, accessible au clavier.
- [ ] Le tableau des paramètres devient une liste de cartes sous 640 px.
- [ ] Aucun défilement horizontal à 360 px.

**Fichiers concernés :** `frontend/src/components/Header.tsx`, `frontend/src/styles.css`


### 🟢 EAU-008 — Partager la fiche d'une commune

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant**, je veux partager la fiche de ma commune, afin d'informer mes voisins.

**Critères d'acceptation**
- [ ] Bouton « Partager » : API Web Share sur mobile, copie du lien sinon (message « Lien copié »).
- [ ] Titre et description de page adaptés à la commune (balises meta).

**Fichiers concernés :** `frontend/src/pages/CommunePage.tsx`


### 🟡 EAU-009 — Historique d'un paramètre sur 12 mois

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **habitant**, je veux voir l'évolution des nitrates (ou d'un autre paramètre) sur un an, afin de savoir si la situation s'améliore.

**Critères d'acceptation**
- [ ] `GET /api/communes/{insee}/eau-potable/historique?parameter=1340` renvoie `[{ sampled_at, value }]`.
- [ ] Clic sur une ligne du tableau : courbe SVG avec la limite en pointillés.
- [ ] Tests API (paramètre inconnu → liste vide).

**Fichiers concernés :** `backend/app/routers/water.py`, `frontend/src/components/ParameterChart.tsx` (à créer)


### 🟡 EAU-010 — Calculer la tendance d'un paramètre

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-009

**User Story**
> En tant que **habitant**, je veux savoir si un paramètre est en hausse ou en baisse, afin d'anticiper un éventuel problème.

**Critères d'acceptation**
- [ ] `trend()` implémentée (régression linéaire simple, sans numpy) ; seuil de pente dans le Cahier des charges.
- [ ] Le test `test_trend_rising` n'est plus ignoré ; flèche ↗ ↘ → affichée à côté de chaque paramètre.

**Fichiers concernés :** `backend/app/services/quality.py`
**💡 Indices :** les nitrates de Châteaudun (données de démo) sont en hausse.


### 🟢 EAU-011 — Tests de l'API communes et eau potable

**Niveau :** 🟢 débutant

**User Story**
> En tant que **équipe**, je veux que les routes principales soient couvertes par des tests, afin de modifier le code sans crainte.

**Critères d'acceptation**
- [ ] Tests de recherche (2 caractères minimum, 10 résultats maximum), commune inconnue (404), verdict.
- [ ] Base de test isolée (fixture pytest).

**Fichiers concernés :** `backend/tests/` 


### 🟡 EAU-012 — Rechercher toutes les communes avec l'API Géo

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **habitant**, je veux trouver n'importe quelle commune de France, afin de ne pas être limité aux communes de démo.

**Critères d'acceptation**
- [ ] Avec `USE_MOCK_DATA=false`, la recherche interroge `geo.api.gouv.fr/communes?nom=…&fields=…&boost=population`.
- [ ] Les communes trouvées sont mises en cache dans la table `communes`.
- [ ] Test avec une réponse enregistrée (pas d'appel réseau).

**Fichiers concernés :** `backend/app/routers/communes.py`, `backend/app/services/geo.py` (à créer)
**💡 Indices :** lisez la page wiki « Données publiques ».


### 🟢 EAU-013 — Limites à double borne (pH)

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant**, je veux que le pH soit jugé correctement, afin de ne pas voir de fausse alerte.

**Critères d'acceptation**
- [ ] `parse_limit` gère « >=6,5 et <=9 » et renvoie un intervalle ; `status` en tient compte.
- [ ] Doctests ajoutés.

**Fichiers concernés :** `backend/app/services/hubeau.py`, `backend/app/services/quality.py`


### 🟢 EAU-014 — Afficher les nombres à la française

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant**, je veux lire « 0,25 mg/L » et non « 0.25 mg/L », afin de lire les valeurs naturellement.

**Critères d'acceptation**
- [ ] Toutes les valeurs passent par une fonction `formatNumber` (`Intl.NumberFormat('fr-FR')`).
- [ ] Tests unitaires de la fonction.

**Fichiers concernés :** `frontend/src/lib/format.ts` (à créer)


### 🟡 EAU-015 — Comparer deux communes

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **futur habitant**, je veux comparer l'eau de deux communes, afin de m'aider à choisir où m'installer.

**Critères d'acceptation**
- [ ] Page `/comparer?a=35238&b=28088` : verdicts et paramètres côte à côte.
- [ ] Bouton « Comparer avec… » sur la fiche commune.

**Fichiers concernés :** `frontend/src/pages/ComparePage.tsx` (à créer)


### 🟡 EAU-016 — Carte de la commune

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **habitant**, je veux voir ma commune sur une carte, afin de situer les points de mesure.

**Critères d'acceptation**
- [ ] Carte Leaflet + tuiles OpenStreetMap (attribution affichée) centrée sur la commune.
- [ ] Marqueurs des stations hydrométriques proches (après EAU-018).
- [ ] La carte n'empêche pas la navigation clavier.

**Fichiers concernés :** `frontend/src/components/CommuneMap.tsx` (à créer)
**💡 Indices :** `react-leaflet` ; respectez la politique d'usage des tuiles OSM.


### 🟡 EAU-017 — Hauteur des rivières proches (hydrométrie)

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-026

**User Story**
> En tant que **habitant**, je veux connaître la hauteur et le débit des rivières près de chez moi, afin d'anticiper une crue ou un étiage.

**Critères d'acceptation**
- [ ] Stations dans un rayon de 20 km (API Hub'Eau Hydrométrie, référentiel des stations).
- [ ] Dernière observation et variation sur 24 h ; cache 15 min.
- [ ] Test avec réponse enregistrée.

**Fichiers concernés :** `backend/app/services/hydrometry.py` (à créer), `backend/app/routers/`


### 🟡 EAU-018 — Encart « Rivières et nappes » sur la fiche commune

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-017

**User Story**
> En tant que **habitant**, je veux voir d'un coup d'œil l'état des rivières et des nappes, afin de comprendre le contexte de la sécheresse.

**Critères d'acceptation**
- [ ] Encart avec la station la plus proche, la hauteur actuelle et une mini-courbe 7 jours.
- [ ] Niveau de la nappe : « bas / normal / haut » par rapport aux années passées (EAU-019).

**Fichiers concernés :** `frontend/src/pages/CommunePage.tsx`


### 🔴 EAU-019 — Niveau des nappes comparé aux années passées

**Niveau :** 🔴 avancé · **Dépend de :** EAU-026

**User Story**
> En tant que **agriculteur**, je veux savoir si la nappe est basse pour la saison, afin d'anticiper l'irrigation.

**Critères d'acceptation**
- [ ] Chroniques piézométriques (API Hub'Eau Piézométrie) sur 10 ans pour le piézomètre le plus proche.
- [ ] Indicateur : percentile du niveau actuel parmi les mêmes jours des années passées.
- [ ] Méthode documentée et discutée en Discussions avant développement.

**Fichiers concernés :** `backend/app/services/groundwater.py` (à créer)


### 🟡 EAU-020 — Brancher les vraies analyses Hub'Eau

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **habitant**, je veux voir les vraies analyses de ma commune, afin d'avoir une information fiable.

**Critères d'acceptation**
- [ ] Avec `USE_MOCK_DATA=false`, le cache est rafraîchi depuis Hub'Eau si sa dernière mise à jour a plus de 24 h.
- [ ] Pagination de l'API gérée ; erreurs réseau → données en cache + message.
- [ ] Tests avec réponses enregistrées.

**Fichiers concernés :** `backend/app/routers/water.py`, `backend/app/services/hubeau.py`
**💡 Indices :** `drinking_water_url` et `parse_results` existent déjà.


### 🟢 EAU-021 — Afficher la fraîcheur de chaque source

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant**, je veux savoir de quand datent les données, afin de juger de leur fiabilité.

**Critères d'acceptation**
- [ ] `GET /api/sources` : date de dernière mise à jour par source.
- [ ] La page « Les données » les affiche.

**Fichiers concernés :** `frontend/src/pages/AboutPage.tsx`, `backend/app/routers/`


### 🔴 EAU-022 — Synchronisation nocturne des données

**Niveau :** 🔴 avancé · **Dépend de :** EAU-020

**User Story**
> En tant que **administrateur**, je veux que les données soient à jour sans attendre une visite, afin que les pages restent rapides.

**Critères d'acceptation**
- [ ] Tâche planifiée la nuit : rafraîchit les communes consultées dans les 30 derniers jours.
- [ ] Respect des limites de l'API (pause entre les appels) ; journal de synchronisation en base.

**Fichiers concernés :** `backend/app/sync.py` (à créer), `docker-compose.yml`


### 🟡 EAU-023 — S'abonner aux alertes de ma commune

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-022

**User Story**
> En tant que **habitant**, je veux recevoir un e-mail si l'eau de ma commune devient non conforme ou si une restriction tombe, afin d'être prévenu.

**Critères d'acceptation**
- [ ] Formulaire e-mail + commune ; double opt-in (lien de confirmation).
- [ ] Désinscription en un clic dans chaque e-mail.
- [ ] Service SMTP de développement (Mailpit) dans docker-compose.

**Fichiers concernés :** `backend/app/routers/alerts.py` (à créer), `frontend/`
**💡 Indices :** pas de compte nécessaire : un jeton suffit.


### 🟡 EAU-024 — Brancher les restrictions VigiEau

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **habitant**, je veux connaître les restrictions réelles en vigueur, afin de respecter les règles.

**Critères d'acceptation**
- [ ] Avec `USE_MOCK_DATA=false`, appel VigiEau avec les coordonnées de la commune ; niveau le plus restrictif retenu.
- [ ] Cache 6 h ; test avec réponse enregistrée.

**Fichiers concernés :** `backend/app/routers/restrictions.py`
**💡 Indices :** lisez la documentation de l'API VigiEau.


### 🟢 EAU-025 — Détail des usages interdits et autorisés

**Niveau :** 🟢 débutant · **Dépend de :** EAU-024

**User Story**
> En tant que **habitant**, je veux savoir concrètement si je peux arroser ou remplir ma piscine, afin d'agir sans chercher l'arrêté.

**Critères d'acceptation**
- [ ] Liste « Autorisé / Interdit / Limité » par usage (arrosage, piscine, voiture, potager).
- [ ] Lien vers l'arrêté officiel quand il est disponible.

**Fichiers concernés :** `frontend/src/components/RestrictionDetail.tsx` (à créer)


### 🟡 EAU-026 — Géométries PostGIS des communes

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **développeur**, je veux pouvoir chercher les stations proches d'une commune en SQL, afin d'éviter les calculs en Python.

**Critères d'acceptation**
- [ ] Migration : extension `postgis`, colonne `geom geography(Point, 4326)` + index GiST.
- [ ] Fonction `nearest_stations(insee, radius_km)` testée.

**Fichiers concernés :** `backend/app/models.py`, migration
**💡 Indices :** `ST_DWithin` sur des `geography` travaille en mètres.


### 🔴 EAU-027 — Contours des communes et carte de France

**Niveau :** 🔴 avancé · **Dépend de :** EAU-026

**User Story**
> En tant que **journaliste**, je veux voir une carte de France colorée selon le verdict, afin de repérer les zones à problème.

**Critères d'acceptation**
- [ ] Contours simplifiés (API Géo ou fichier IGN Admin Express) servis en GeoJSON.
- [ ] Carte choroplèthe par département au départ, par commune au zoom.
- [ ] Temps de chargement < 2 s.

**Fichiers concernés :** `backend/`, `frontend/src/pages/MapPage.tsx` (à créer)
**💡 Indices :** simplifiez les géométries (`ST_SimplifyPreserveTopology`).


### 🟡 EAU-028 — Intégration continue GitHub Actions

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **équipe**, je veux que chaque PR soit vérifiée automatiquement, afin de ne jamais casser `main`.

**Critères d'acceptation**
- [ ] `ruff`, `mypy`, `pytest` (avec PostGIS en service) et `npm run build` sur chaque PR.
- [ ] Badge dans le README.

**Fichiers concernés :** `.github/workflows/ci.yml` (à créer)


### 🟡 EAU-029 — Tests de bout en bout Playwright

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-028

**User Story**
> En tant que **équipe**, je veux que le parcours « chercher une commune → lire le verdict » soit testé, afin d'éviter les régressions.

**Critères d'acceptation**
- [ ] Scénarios : recherche, fiche commune, page Comprendre, 404 ; exécutés en mode démo dans la CI.

**Fichiers concernés :** `frontend/e2e/` (à créer)


### 🟡 EAU-030 — API — Comptes « alertes » et préférences

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-023

**User Story**
> En tant que **habitant**, je veux gérer mes abonnements depuis un espace sécurisé, afin de suivre plusieurs communes.

**Critères d'acceptation**
- [ ] Connexion par lien magique (e-mail), jeton JWT court.
- [ ] Une personne ne voit et ne modifie que ses propres abonnements (tests 403).

**Fichiers concernés :** `backend/app/routers/auth.py` (à créer), `backend/app/core/auth.py` (à créer)


### 🟡 EAU-031 — Frontend — Espace « Mes communes »

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-030

**User Story**
> En tant que **habitant**, je veux retrouver mes communes suivies, afin de consulter leur état en un coup d'œil.

**Critères d'acceptation**
- [ ] Page `/mes-communes` protégée ; liste des communes suivies avec verdict.
- [ ] Header `Authorization` ajouté dans `lib/http.ts`.

**Fichiers concernés :** `frontend/src/pages/MyCommunesPage.tsx` (à créer), `frontend/src/lib/http.ts`


### 🟢 EAU-032 — Audit d'accessibilité RGAA

**Niveau :** 🟢 débutant

**User Story**
> En tant que **personne malvoyante**, je veux utiliser Clair'Eau au lecteur d'écran, afin d'accéder à une information de santé publique.

**Critères d'acceptation**
- [ ] Audit des 4 pages, résultats dans le wiki ; corrections bloquantes faites.
- [ ] Verdicts compréhensibles sans la couleur (icône + texte).

**Fichiers concernés :** `frontend/src/`


### 🟢 EAU-033 — Maquettes graphiques de la fiche commune

**Niveau :** 🟢 débutant

**User Story**
> En tant que **habitant**, je veux une fiche commune claire et rassurante, afin de comprendre en 5 secondes.

**Critères d'acceptation**
- [ ] Maquettes (Figma ou Penpot) mobile et desktop dans le wiki.
- [ ] Test rapide auprès de 3 personnes hors équipe, retours notés.

**Fichiers concernés :** wiki, page Maquettes


### 🟡 EAU-034 — Application installable (PWA)

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-007

**User Story**
> En tant que **habitant**, je veux installer Clair'Eau sur mon téléphone, afin d'y accéder en un geste.

**Critères d'acceptation**
- [ ] Manifeste, icônes, service worker ; dernière fiche consultée disponible hors ligne.

**Fichiers concernés :** `frontend/`


### 🟡 EAU-035 — Notifications push des alertes

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-034

**User Story**
> En tant que **habitant**, je veux recevoir une notification sur mon téléphone, afin d'être prévenu même sans lire mes e-mails.

**Critères d'acceptation**
- [ ] Web Push (clés VAPID dans `.env`) ; abonnement depuis la PWA.
- [ ] Envoi lors d'un changement de verdict ou de restriction.

**Fichiers concernés :** `backend/`, `frontend/`


### 🟡 EAU-036 — API ouverte et documentée

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **développeur externe**, je veux réutiliser les verdicts de Clair'Eau, afin de les intégrer à mon application.

**Critères d'acceptation**
- [ ] Description OpenAPI soignée (exemples, descriptions en français).
- [ ] Limitation de débit par IP ; page wiki « Réutiliser l'API ».

**Fichiers concernés :** `backend/app/main.py`, `backend/app/routers/`


### 🟢 EAU-037 — Export CSV des analyses

**Niveau :** 🟢 débutant

**User Story**
> En tant que **chercheur**, je veux télécharger l'historique des analyses d'une commune, afin de les étudier dans un tableur.

**Critères d'acceptation**
- [ ] `GET /api/communes/{insee}/eau-potable.csv` (séparateur `;`, décimales à la française, source en en-tête).

**Fichiers concernés :** `backend/app/routers/water.py`


### 🟡 EAU-038 — Espace pédagogique pour les écoles

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **enseignant**, je veux des fiches et activités sur le cycle de l'eau, afin de travailler avec mes élèves sur des données réelles.

**Critères d'acceptation**
- [ ] 3 fiches (cycle de l'eau, potabilisation, sécheresse) adaptées au cycle 3.
- [ ] Activité « enquête sur l'eau de ma commune » utilisant la fiche commune.

**Fichiers concernés :** `frontend/src/pages/SchoolPage.tsx` (à créer)


### 🔴 EAU-039 — Prévision du niveau des nappes

**Niveau :** 🔴 avancé · **Dépend de :** EAU-019

**User Story**
> En tant que **agriculteur**, je veux une prévision du niveau de la nappe à 3 mois, afin d'organiser la saison.

**Critères d'acceptation**
- [ ] Modèle simple (saisonnalité + pluviométrie) comparé à une référence naïve.
- [ ] Erreur de prévision mesurée et affichée ; notebook et méthode dans le wiki.

**Fichiers concernés :** `backend/app/services/forecast.py` (à créer), `notebooks/`


### 🟡 EAU-040 — Signalement citoyen

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-030

**User Story**
> En tant que **habitant**, je veux signaler une eau trouble ou un goût anormal, afin d'alerter les autres habitants et la mairie.

**Critères d'acceptation**
- [ ] Formulaire (type, date, commune, commentaire) ; modération avant publication.
- [ ] Mention claire : un signalement n'est pas une analyse officielle.

**Fichiers concernés :** `backend/`, `frontend/`


### 🟡 EAU-041 — Interface de modération

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-040

**User Story**
> En tant que **modérateur**, je veux valider ou refuser les signalements, afin d'éviter les fausses informations.

**Critères d'acceptation**
- [ ] Rôle « modérateur » ; file d'attente des signalements ; motif de refus.
- [ ] Journal des actions de modération.

**Fichiers concernés :** `backend/`, `frontend/`


### 🟢 EAU-042 — Glossaire et cahier des charges : relecture

**Niveau :** 🟢 débutant

**User Story**
> En tant que **nouvel arrivant**, je veux comprendre le vocabulaire de l'eau (UDI, ARS, piézomètre, étiage), afin de prendre des tickets métier.

**Critères d'acceptation**
- [ ] Glossaire d'au moins 20 termes dans le Cahier des charges.
- [ ] Chaque règle R-0x a un exemple.

**Fichiers concernés :** wiki, page Cahier des charges


### 🟡 EAU-043 — Images Docker de production

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-028

**User Story**
> En tant que **administrateur**, je veux déployer Clair'Eau sur un serveur, afin de l'ouvrir au public.

**Critères d'acceptation**
- [ ] Dockerfiles multi-étapes ; `docker-compose.prod.yml` ; images publiées sur GitHub Container Registry à chaque tag.

**Fichiers concernés :** `backend/Dockerfile`, `frontend/Dockerfile`, `.github/workflows/`


### 🟡 EAU-044 — Cache HTTP et performances

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **habitant**, je veux que les fiches s'affichent instantanément, afin de ne pas attendre.

**Critères d'acceptation**
- [ ] En-têtes `Cache-Control` et `ETag` sur les routes de lecture.
- [ ] Mesure avant/après (temps de réponse moyen) dans la PR.

**Fichiers concernés :** `backend/app/routers/`


### 🟡 EAU-045 — Types TypeScript générés depuis l'OpenAPI

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-028

**User Story**
> En tant que **développeur**, je veux que les types du front suivent automatiquement l'API, afin d'éviter les décalages.

**Critères d'acceptation**
- [ ] Script `npm run gen:api` (openapi-typescript) ; la CI vérifie que le fichier est à jour.

**Fichiers concernés :** `frontend/package.json`, `frontend/src/types/`


### 🟢 EAU-046 — Version anglaise de l'interface

**Niveau :** 🟢 débutant

**User Story**
> En tant que **touriste**, je veux lire Clair'Eau en anglais, afin de comprendre l'eau du lieu où je séjourne.

**Critères d'acceptation**
- [ ] Bibliothèque i18n légère ; textes extraits dans `fr.json` et `en.json`.
- [ ] Sélecteur de langue dans le pied de page.

**Fichiers concernés :** `frontend/src/`


### 🔴 EAU-047 — Qualité des eaux de baignade

**Niveau :** 🔴 avancé · **Dépend de :** EAU-026

**User Story**
> En tant que **vacancier**, je veux connaître la qualité des eaux de baignade près d'une commune, afin de choisir où me baigner.

**Critères d'acceptation**
- [ ] Source : données publiques des eaux de baignade (ministère de la Santé) ; classement par site.
- [ ] Encart sur la fiche commune pendant la saison balnéaire.

**Fichiers concernés :** `backend/app/services/`, `frontend/src/pages/CommunePage.tsx`
**💡 Indices :** vérifiez la disponibilité et la licence des données avant de commencer.


### 🟢 EAU-048 — Animer le kanban et la définition de « terminé »

**Niveau :** 🟢 débutant

**User Story**
> En tant que **équipe**, je veux des règles de fonctionnement claires, afin de travailler ensemble sans friction.

**Critères d'acceptation**
- [ ] Définitions de « prêt » et « terminé » dans le wiki.
- [ ] Revue du backlog (priorités, dépendances) ; premier point hebdo dans Discussions.

**Fichiers concernés :** wiki, kanban


### 🟡 EAU-049 — Sécurité : en-têtes, CORS et dépendances

**Niveau :** 🟡 intermédiaire · **Dépend de :** EAU-028

**User Story**
> En tant que **administrateur**, je veux que le site public résiste aux attaques courantes, afin de protéger les visiteurs.

**Critères d'acceptation**
- [ ] En-têtes de sécurité (CSP, HSTS…), CORS strict, `pip-audit` et `npm audit` dans la CI.
- [ ] Checklist OWASP dans le wiki.

**Fichiers concernés :** `backend/app/main.py`, `.github/workflows/`


### 🟡 EAU-050 — Tableau de bord de suivi (statistiques anonymes)

**Niveau :** 🟡 intermédiaire

**User Story**
> En tant que **équipe**, je veux connaître les communes les plus consultées, afin de prioriser la qualité des données.

**Critères d'acceptation**
- [ ] Compteur anonyme de consultations par commune (sans cookie ni adresse IP stockée).
- [ ] Page interne des 20 communes les plus vues.

**Fichiers concernés :** `backend/`, `frontend/`

