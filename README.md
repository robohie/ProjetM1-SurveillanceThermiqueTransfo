# Surveillance thermique d'un transformateur électrique

## Présentation

Ce dépôt contient les travaux préparatoires du projet de Master 1 **« Conception et réalisation d'un système embarqué de surveillance et de régulation de la température d'un transformateur »**, réalisé à la Faculté Polytechnique de l'Université de Kinshasa (UNIKIN).

L'objectif est de concevoir un dispositif basé sur un ESP32 permettant de :

- mesurer les températures des enroulements primaire et secondaire, du noyau magnétique et de l'air ambiant ;
- estimer les températures internes à partir d'un modèle thermique ;
- comparer les températures à plusieurs seuils ;
- commander un système de ventilation ;
- alerter l'opérateur et couper le transformateur en situation critique ;
- documenter les essais, les mesures et les performances du prototype.

Le système est prévu pour le transformateur monophasé pro-POWER **CTFC50-6** : 50 VA, primaire 230 V, secondaire 12 V dans le montage prévu pour le prototype.

> **État du dépôt :** les documents d'avant-projet, les fiches techniques et les références sont présents. La conception du matériel, les fichiers de simulation/PCB et le code source restent à intégrer selon l'avancement du projet.

## Équipe du projet

- **BOSOLINDO EDHIENGENE Roger** — Électronique
- **KANYINDA Melchi** — Électro-énergétique
- **TSHIMANGA Cris-Boaz** — Électro-énergétique

**Encadrement :** Professeur Karl MBUKANI

## Fonctionnement prévu

Le prototype doit effectuer une acquisition périodique des températures, puis sélectionner la température thermique la plus élevée. Quatre zones sont envisagées :

| Zone | Principe de fonctionnement |
|---|---|
| Normale | Surveillance active ; ventilateur arrêté |
| Régulation | Régulation proportionnelle-intégrale à partir de la consigne normale |
| Alerte | Maintien de la régulation et signalement à l'opérateur |
| Critique | Arrêt du transformateur, ventilation maintenue et alarme |

Les seuils `Tnorm`, `Talerte`, `Tcritique` et `Tmax` doivent être définis et validés expérimentalement. La température maximale de l'enroulement indiquée dans la documentation du transformateur est de **55 °C** ; elle doit être confirmée avant les essais.

## Structure du dépôt

```text
.
├── Hardware/
│   ├── README.md
│   └── Simulation&PCB/
│       └── README.md
├── Software/
│   └── README.md
├── documentation/
│   ├── Datasheets/
│   └── rapports/
└── README.md
```

## Documentation disponible

- [`documentation/rapports/cahier_des_charges_surveillance_transformateur.pdf`](documentation/rapports/cahier_des_charges_surveillance_transformateur.pdf) — cahier des charges, objectifs, architecture, contraintes et livrables ;
- [`documentation/rapports/planning_surveillance_thermique.pdf`](documentation/rapports/planning_surveillance_thermique.pdf) — première partie du projet et planning hebdomadaire ;
- [`documentation/rapports/Projets_Master1_Microcontroleurs.docx.pdf`](documentation/rapports/Projets_Master1_Microcontroleurs.docx.pdf) — contexte général des projets de Master 1 ;
- [`documentation/Datasheets/`](documentation/Datasheets/) — fiche CTFC, documentation ESP32 et application technique sur les méthodes de mesure RTD ;
- [`documentation/`](documentation/) — manuel ESP32, étude thermique et thèse de référence.

## Critères de validation

Les essais devront viser les critères suivants, sous réserve de validation finale dans le cahier des charges :

- mesure des températures de 0 à 150 °C, avec une précision proche de 1 °C et une fréquence d'acquisition d'une seconde ;
- écart maximal d'environ 5 °C entre la température estimée des enroulements et une mesure de référence ;
- maintien de la température autour de `Tnorm` avec un écart d'environ 2 °C en régime établi ;
- coupure du transformateur en 2 secondes ou moins à partir de `Tcritique` ;
- notification de l'opérateur dans un délai compatible avec le cahier des charges ;
- consignation des résultats dans un compte rendu d'essais.

## Sécurité

Les essais sur le réseau doivent être réalisés uniquement sur banc sécurisé, par du personnel qualifié et avec des protections adaptées. La coupure électrique, l'alimentation auxiliaire, les fusibles, les isolations galvaniques et les dispositifs de protection indépendants du logiciel doivent être validés avant toute mise sous tension.

Le logiciel ne doit jamais se substituer à un thermostat ou à un dispositif de sécurité indépendant. Les essais initiaux doivent être effectués à très basse tension et avec des seuils abaissés.
