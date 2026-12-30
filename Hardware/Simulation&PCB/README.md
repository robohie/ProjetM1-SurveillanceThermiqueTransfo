# Simulation et conception de PCB

## Objet

Ce répertoire est destiné aux modèles électriques et thermiques, aux fichiers de simulation et aux fichiers de conception du circuit imprimé.

## Outils envisagés

Le cahier des charges propose notamment :

- LTspice pour l'étude électrique et l'analogie thermique ;
- Python pour certains calculs et traitements ;
- MATLAB/Simulink, LTspice ou Proteus pour les simulations du système ;
- KiCad, Proteus ou Altium pour la conception du PCB.

Le choix final des outils doit rester cohérent avec les moyens disponibles au laboratoire.

## Études attendues

### Modèle électrique du transformateur

- essais à vide et en court-circuit ;
- détermination du rapport de transformation ;
- estimation des impédances ;
- calcul des pertes dans les enroulements primaire et secondaire ;
- détermination des pertes dans le noyau magnétique.

### Modèle thermique

- établissement d'un circuit thermique équivalent ;
- prise en compte des résistances thermiques des enroulements, du noyau, de l'isolant et de l'air ;
- différenciation de la convection naturelle et de la convection forcée ;
- étude des régimes permanent et transitoire ;
- intégration du ventilateur dans le modèle global ;
- comparaison des températures simulées avec les mesures expérimentales.

### Conception électronique

- étude du conditionnement des RTD ;
- dimensionnement de l'alimentation auxiliaire ;
- sélection de l'étage de commande du ventilateur ;
- étude du circuit de coupure ;
- vérification des contraintes d'isolation ;
- génération et vérification du PCB.

## Livrables prévus

- schémas de simulation ;
- résultats des essais et courbes comparatives ;
- modèles électriques, thermiques et logiciels documentés ;
- fichiers sources du PCB ;
- vues de fabrication et de routage ;
- nomenclature ;
- compte rendu des écarts entre simulation et essais.

## État actuel

À ce jour, aucun fichier LTspice, modèle Python, projet MATLAB/Simulink ou fichier de PCB n'est enregistré dans ce dépôt. Les simulations et les conceptions réalisées doivent être ajoutées avec leurs paramètres, hypothèses et résultats reproductibles.

