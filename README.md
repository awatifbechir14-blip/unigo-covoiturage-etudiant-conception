# UniGo — application de covoiturage étudiant (projet MasterLab, groupe 1)

**UniGo** est une application de covoiturage réservée aux étudiants de l'Université Sorbonne Paris Nord (campus de Villetaneuse). Ce dépôt rassemble les livrables de conception du **groupe 1** du projet **MasterLab** (année 2025-2026) : un cahier des charges rédigé par l'équipe du Master Conseil et un livrable technique rédigé par l'équipe du Master BIDABI.

> Ce dépôt contient de la **documentation de conception** (parcours, écrans, workflows, états, modèle de données, flux d'automatisation, tableau de bord). Il ne contient pas de code d'application.

## L'équipe — groupe 1

Groupe de 8 étudiants, composé de deux équipes. Les rôles sont ceux du tableau de répartition des groupes MasterLab.

| Nom | Master | Rôle |
|---|---|---|
| **Awatif Bechir Youssouf** | BIDABI | Architecte solution |
| **Karissy Cissé** | BIDABI | Architecte solution |
| **Tasnime Hakimi** | BIDABI | Architecte solution |
| **Jinene Hamrouni** | BIDABI | Tech lead |
| **Celina Oumerabet** | Conseil | Business analyst |
| **Christ-Alexandra Silué-Kouma** | Conseil | Business analyst |
| **Elizaveta Voropaeva** | Conseil | Business analyst |
| **François Joubert** | Conseil | Chef de projet |

## Contexte

Le campus de Villetaneuse accueille un grand nombre d'étudiants véhiculés, pour des places de stationnement limitées. UniGo propose de mettre en relation conducteurs et passagers étudiants, authentifiés par leur identifiant ENT, pour partager les trajets vers le campus (partage de frais, sans but lucratif).

## Livrables

| Document | Rédigé par | Contenu |
|---|---|---|
| [Cahier des charges](docs/Cahier_des_charges_UniGo_Master_Conseil.pdf) (36 pages) | Équipe Master Conseil : F. Joubert, C. Oumerabet, C. Silué-Kouma, E. Voropaeva (page de garde) | Cadrage stratégique, spécifications fonctionnelles et parcours utilisateur, sécurité et données (RGPD), design de l'application, pilotage, matrice RACI et planning |
| [Livrable technique](docs/Livrable_technique_UniGo_Master_BIDABI.pdf) (48 pages) | Équipe Master BIDABI : J. Hamrouni, A. Bechir Youssouf, K. Cissé, T. Hakimi (page de garde) | Partie II : interface utilisateur et parcours de covoiturage ; partie III : automatisation et sécurité ; partie IV : tableau de bord et analyse des données |
| [Architecture fonctionnelle](docs/Architecture_fonctionnelle_UniGo.pdf) (24 pages) | Équipe Master BIDABI | Extrait de la partie II du livrable technique : acteurs, parcours, écrans, workflows, états, données, KPI |

## Ce que couvre la conception

| Thème | Contenu |
|---|---|
| Acteurs et parcours | Deux profils (passager, conducteur) et un parcours en trois phases : avant, pendant et après le trajet |
| Application | Diagramme de navigation et description des 7 écrans : accueil, recherche, détail d'un trajet, publication, « Mes trajets », messagerie, profil |
| Workflows | Un workflow passager et un workflow conducteur, avec décisions (acceptation ou refus) |
| Logique du système | États d'un trajet (publié, disponible, réservé, en cours, terminé) et d'une réservation (demandée, acceptée, refusée, annulée, terminée) ; événements déclencheurs et actions automatiques |
| Automatisation et sécurité | Cinq flux spécifiés : scan du QR code et démarrage du trajet, demande de réservation, annulation, fin de trajet et paiement automatique, évaluation mutuelle |
| Données | 4 tables (Utilisateurs, Trajets, Réservations, Évaluations) et leurs relations |
| Pilotage | 6 indicateurs (taux de remplissage, taux de match, taux d'annulation, fréquence d'utilisation, taux d'adhérence, note moyenne) et un tableau de bord prévu en 3 pages : vue d'ensemble, analyse des trajets, qualité |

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
│   ├── Cahier_des_charges_UniGo_Master_Conseil.pdf
│   ├── Livrable_technique_UniGo_Master_BIDABI.pdf
│   ├── Architecture_fonctionnelle_UniGo.pdf
│   └── images/                                # schémas extraits des documents
├── diagrams/
│   ├── Navigation_UniGo.drawio                # diagramme de navigation (draw.io)
│   └── Relations_Donnees_UniGo.drawio         # relations entre les données (draw.io)
└── README.md
```

Les fichiers `.drawio` s'ouvrent avec [draw.io](https://app.diagrams.net).
