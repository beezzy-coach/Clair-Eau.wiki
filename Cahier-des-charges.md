# Cahier des charges fonctionnel — Clair'Eau

## 1. Contexte

Les données sur l'eau en France sont publiques et de bonne qualité, mais éparpillées et difficiles à lire : codes SANDRE, unités, limites réglementaires, arrêtés préfectoraux. Résultat : la plupart des habitants ne savent pas ce que contient l'eau de leur robinet, ni si des restrictions s'appliquent chez eux.

Clair'Eau rassemble ces données par commune et les explique en langage clair, sans alarmisme ni minimisation.

### Objectifs

- Répondre en 5 secondes à « L'eau de ma commune est-elle bonne ? ».
- Expliquer chaque paramètre et chaque limite sans jargon.
- Montrer le contexte : rivières, nappes, sécheresse.
- Citer systématiquement la source et la date des données.

## 2. Personas

| Persona | Besoin principal |
|---|---|
| **Julie, jeune parent** | Savoir si l'eau convient à son bébé (nitrates) |
| **Bernard, retraité jardinier** | Connaître les restrictions d'arrosage en vigueur |
| **Amina, agricultrice** | Suivre le niveau de la nappe pour anticiper l'irrigation |
| **Thomas, enseignant** | Travailler avec ses élèves sur des données réelles |
| **Claire, journaliste locale** | Repérer les communes à problème et les tendances |

## 3. Périmètre

### Inclus dans le MVP

- Recherche d'une commune ; fiche avec le verdict de l'eau du robinet et le détail de la dernière analyse.
- Restrictions sécheresse en cours.
- Page pédagogique « Comprendre les analyses ».

### Hors MVP (évolutions)

- Rivières, nappes, cartes ; historique et tendances.
- Alertes par e-mail et notifications ; signalements citoyens ; espace écoles ; eaux de baignade.

## 4. Règles métier

| Règle | Description |
|---|---|
| **R-01** | Toute donnée affichée cite sa **source** et sa **date** de prélèvement ou de publication. |
| **R-02** | Un paramètre est **non conforme** si sa valeur dépasse la limite de qualité réglementaire. Sans limite (chlore, dureté), il est « sans limite ». |
| **R-03** | Verdict de la commune, sur le **dernier prélèvement** : « non conforme » si un paramètre dépasse sa limite ; « à surveiller » si un paramètre dépasse 75 % de sa limite ; « bonne » sinon. |
| **R-04** | Sans prélèvement depuis plus de 365 jours, le verdict est « inconnue ». |
| **R-05** | Clair'Eau n'est pas un service officiel : en cas de non-conformité, renvoyer vers les consignes de la mairie et de l'ARS. Jamais de conseil médical. |
| **R-06** | Restrictions : quand plusieurs zones couvrent une commune, on retient le niveau le plus restrictif. |

## 5. Exigences non fonctionnelles

- Fiche commune affichée en moins de 2 secondes (cache local des données publiques).
- Accessible (RGAA) : verdicts lisibles sans la couleur.
- Aucun traceur publicitaire ; statistiques de consultation anonymes uniquement.
- Respect des conditions d'utilisation et des limites de débit de chaque API publique.

## 6. Glossaire

| Terme | Définition |
|---|---|
| **ARS** | Agence régionale de santé : réalise le contrôle sanitaire de l'eau potable. |
| **UDI** | Unité de distribution : réseau qui dessert une même eau (une commune peut en avoir plusieurs). |
| **Code INSEE** | Identifiant officiel d'une commune (≠ code postal). |
| **SANDRE** | Référentiel national des données sur l'eau (codes des paramètres). |
| **Limite de qualité** | Valeur réglementaire à ne pas dépasser. |
| **Hydrométrie** | Mesure de la hauteur et du débit des cours d'eau. |
| **Piézomètre** | Forage qui mesure le niveau d'une nappe souterraine. |
| **Étiage** | Période de plus basses eaux d'un cours d'eau. |
