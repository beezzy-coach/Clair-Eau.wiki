# Données publiques

⚠️ **À lire avant tout ticket « api & intégration ».**

## 1. Hub'Eau — qualité de l'eau potable

- Documentation : https://hubeau.eaufrance.fr/page/api-qualite-eau-potable
- Route utilisée : `GET /api/v1/qualite_eau_potable/resultats_dis?code_commune=<INSEE>&size=…`
- Champs lus : `code_parametre`, `libelle_parametre`, `resultat_numerique`, `limite_qualite_parametre`, `date_prelevement`, `nom_distributeur` / UDI.
- Fonctions prêtes : `drinking_water_url` et `parse_results` dans `backend/app/services/hubeau.py`.

## 2. Hub'Eau — hydrométrie et piézométrie

- Hydrométrie (hauteur et débit des rivières) : https://hubeau.eaufrance.fr/page/api-hydrometrie
- Piézométrie (niveau des nappes) : https://hubeau.eaufrance.fr/page/api-piezometrie

## 3. VigiEau — restrictions sécheresse

- Site : https://vigieau.gouv.fr/ — l'API renvoie les zones d'alerte et le niveau de restriction pour un point (longitude, latitude).
- Niveaux : vigilance, alerte, alerte renforcée, crise.

## 4. API Géo — communes

- Documentation : https://geo.api.gouv.fr/decoupage-administratif/communes
- Exemple : `https://geo.api.gouv.fr/communes?nom=chateaudun&fields=nom,code,codesPostaux,population,centre&boost=population&limit=10`

## 5. Règles d'utilisation

- **Respectez les limites de débit** : cache local obligatoire, pas d'appel à chaque affichage.
- **Citez la source et la date** sur chaque écran (règle R-01).
- **Pas d'appel réseau dans les tests** : enregistrez une réponse réelle dans `backend/tests/fixtures/` et testez dessus.
- Vérifiez la licence de chaque jeu de données avant de l'ajouter, et notez-la sur cette page.
