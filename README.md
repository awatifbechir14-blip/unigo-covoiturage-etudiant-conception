# UniGo — conception fonctionnelle d'une application de covoiturage étudiant

Dossier d'architecture fonctionnelle de **UniGo**, application de covoiturage destinée aux étudiants de l'Université Sorbonne Paris Nord (campus de Villetaneuse). Projet réalisé en 2025-2026 dans le cadre du cours **MasterLab**, en groupe de 8 étudiants associant le Master BIDABI (équipe d'architecture, auteure de ce dossier) et le Master Conseil (cahier des charges).

> Ce dépôt contient de la **documentation de conception** : parcours, écrans, workflows, états, modèle de données et indicateurs. Il ne contient pas de code d'application.

## Contexte

Le campus de Villetaneuse accueille un grand nombre d'étudiants véhiculés, pour des places de stationnement limitées. UniGo propose de mettre en relation conducteurs et passagers étudiants pour partager les trajets vers le campus.

## Ce que couvre le dossier

| Partie | Contenu |
|---|---|
| Acteurs et parcours | Deux profils (passager, conducteur) et un parcours en trois phases : avant, pendant et après le trajet |
| Architecture de l'application | Diagramme de navigation et description des 7 écrans : accueil, recherche, détail d'un trajet, publication, « Mes trajets », messagerie, profil |
| Workflows | Un workflow passager et un workflow conducteur, avec décisions (acceptation ou refus) |
| Logique du système | États d'un trajet (publié, disponible, réservé, en cours, terminé) et d'une réservation (demandée, acceptée, refusée, annulée, terminée) ; événements déclencheurs et actions automatiques associées |
| Données | 4 tables (Utilisateurs, Trajets, Réservations, Évaluations) et leurs relations |
| Pilotage | 6 indicateurs (taux de remplissage, taux de match, taux d'annulation, fréquence d'utilisation, taux d'adhérence, note moyenne) reliés aux tables sources |

## Aperçu

### Parcours utilisateur global

![Parcours utilisateur](docs/images/02_parcours_utilisateur.png)

### Diagramme de navigation

![Diagramme de navigation](docs/images/03_diagramme_navigation.png)

### Workflows

| Passager | Conducteur |
|---|---|
| ![Workflow passager](docs/images/04_workflow_passager.png) | ![Workflow conducteur](docs/images/05_workflow_conducteur.png) |

### Modèle de données

![Relations entre les données](docs/images/06_modele_donnees_relations.png)

Un utilisateur (conducteur) publie plusieurs trajets, un trajet reçoit plusieurs réservations, un utilisateur (passager) effectue plusieurs réservations, et les évaluations relient un auteur et une cible parmi les utilisateurs.

## Structure du dépôt

```
├── docs/
│   ├── Architecture_fonctionnelle_UniGo.pdf   # dossier complet (24 pages)
│   └── images/                                # schémas extraits du dossier
├── diagrams/
│   ├── Navigation_UniGo.drawio                # diagramme de navigation (draw.io)
│   └── Relations_Donnees_UniGo.drawio         # relations entre les données (draw.io)
└── README.md
```

Les fichiers `.drawio` s'ouvrent avec [draw.io](https://app.diagrams.net).

## Contribution

Auteure de ce dépôt : **Awatif Bechir Youssouf** (Master BIDABI) — conception et dossier d'architecture fonctionnelle, réalisés avec l'équipe d'architecture BIDABI du projet.
