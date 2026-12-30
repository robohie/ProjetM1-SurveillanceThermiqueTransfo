# Partie matérielle

## Objet

Cette section regroupe la conception électronique et les documents nécessaires à la réalisation du dispositif de surveillance thermique.

L'architecture matérielle prévue comprend :

- un microcontrôleur ESP32 ;
- quatre capteurs RTD PT100 ou PT1000 ;
- des circuits de conditionnement pour les capteurs ;
- trois LED de signalisation ;
- une sonnerie d'alerte ;
- un étage de puissance commandé en PWM pour le ventilateur ;
- un relais ou un contacteur de coupure d'urgence ;
- une alimentation auxiliaire indépendante de l'alimentation secteur du transformateur ;
- les protections électriques indépendantes du logiciel.

## Instrumentation prévue

| Repère | Emplacement | Fonction |
|---|---|---|
| RTD1 | Enroulement primaire | Mesure de température |
| RTD2 | Enroulement secondaire | Mesure de température |
| RTD3 | Noyau magnétique | Mesure de température |
| RTD4 | Air ambiant | Mesure de la température de référence |

Les capteurs doivent être placés sur les surfaces accessibles sans entamer l'isolation du transformateur. Leur isolation électrique et celle de l'ESP32 par rapport au secteur sont des exigences de conception.

## Conception à produire

Les livrables matériels attendus sont :

1. schémas électriques et schéma fonctionnel ;
2. choix justifié des capteurs, de l'alimentation, du relais et de l'étage de puissance ;
3. diagramme d'interconnexion des blocs ;
4. PCB, avec routage et contraintes de sécurité documentés ;
5. nomenclature et estimation du coût ;
6. procédures de tests unitaires des entrées, sorties et protections ;
7. compte rendu d'essais et mesures de validation.

## Signalisation prévue

| Couleur | État | Signification |
|---|---|---|
| LED verte | Allumée | Zone normale |
| LED orange | Clignotante | Zone d'alerte |
| LED rouge | Allumée | Zone critique |

La correspondance exacte des sorties avec les zones doit être confirmée lors de la validation du cahier des charges.

## Ressources

Les références constructeur sont disponibles dans [`documentation/Datasheets`](../documentation/Datasheets/) et les documents techniques dans [`documentation`](../documentation/). Le cahier des charges fournit les contraintes détaillées et les critères de validation.

## Sécurité et état d'avancement

Aucune conception PCB, nomenclature finale ou circuit assemblé n'est actuellement versionné dans ce dépôt. Toute proposition de schéma doit intégrer une protection indépendante du microcontrôleur, notamment un thermostat et un fusible adaptés.

