# Maquettes (wireframes) — Clair'Eau

Maquettes texte de départ. Les maquettes graphiques sont à réaliser par l'équipe (ticket EAU-033) et à ajouter ici.

## 1. Accueil — `/`

```
┌──────────────────────────────────────────────────────────┐
│ 💧 Clair'Eau        Rechercher  Comprendre  Les données  │
├──────────────────────────────────────────────────────────┤
│          L'eau de ma commune, en clair.                  │
│    ┌──────────────────────────────────────────┐          │
│    │ Votre commune : [ Chât|              ]   │          │
│    │   Châteaudun (28200)                     │          │
│    └──────────────────────────────────────────┘          │
│  [🚰 L'eau du robinet] [🏞️ Rivières] [🌵 Sécheresse]     │
└──────────────────────────────────────────────────────────┘
```

## 2. Fiche commune — `/commune/:insee`

```
Châteaudun (28200)
┌ 🌵 Sécheresse — Alerte : arrosage et lavage de voiture limités ┐
┌──────────────────────────────────────────────────────────────┐
│ 💧 Eau de bonne qualité                                      │
│ L'eau respecte toutes les limites lors de la dernière analyse │
│ Réseau de Châteaudun · 02/12/2026 · Source : Hub'Eau          │
└──────────────────────────────────────────────────────────────┘
Détail : Paramètre (+ explication) | Résultat | Limite | Statut
[Carte] (EAU-016)     [Rivières et nappes] (EAU-018)
```

## 3. Comprendre les analyses — `/comprendre`

Une carte par paramètre : nom, limite réglementaire, explication, source. Ancre par paramètre (EAU-005).

## 4. Les données — `/a-propos`

Liste des sources, licences, date de mise à jour (EAU-021), avertissement « service non officiel ».

## 5. Page 404 (EAU-001)

« Fuite détectée ! 💧 » + champ de recherche.
