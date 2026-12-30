# Partie logicielle

## Objet

Cette section est destinée au code embarqué du système de surveillance thermique et à ses outils de test.

Le logiciel doit être exécuté sur l'ESP32 en C/C++, dans une boucle principale non bloquante. Les fonctions essentielles d'acquisition, de décision et de commande doivent rester embarquées ; le PC intervient uniquement pour la programmation, la visualisation et la supervision.

## Fonctions prévues

- acquisition périodique des quatre températures RTD ;
- estimation des températures internes à partir du modèle thermique ;
- détection des seuils `Tnorm`, `Talerte`, `Tcritique` et `Tmax` ;
- détection des capteurs débranchés ou en court-circuit ;
- commande de trois LED, de la sonnerie et du ventilateur ;
- commande du relais ou du contacteur de coupure ;
- régulation PI avec consigne égale à `Tnorm` ;
- gel de l'action intégrale en zone normale ou en saturation ;
- arrêt avec réarmement contrôlé à partir de `Tcritique` ;
- réglage automatique des gains PI si cette procédure est retenue ;
- notification à l'opérateur ;
- journalisation des températures, décisions et temps de réponse.

## Comportement de la régulation

Le ventilateur reste arrêté tant que la température retenue ne dépasse pas `Tnorm`. Au-delà de cette consigne, un régulateur PI augmente progressivement la commande. À proximité de `Tnorm`, une hystérésis doit être mise en œuvre pour limiter les démarrages répétés.

À partir de `Tcritique`, la priorité absolue est la coupure du transformateur, avec maintien du ventilateur en marche. La remise sous tension ne doit être possible qu'après :

1. retour de la température sous `Talerte` ;
2. disparition des défauts détectés ;
3. acquittement explicite par l'opérateur.

## Architecture logicielle recommandée

La structure finale doit séparer, si possible, les modules suivants :

- acquisition et conditionnement des mesures ;
- estimation thermique ;
- machine d'état ;
- régulateur PI ;
- pilotage des sorties ;
- notifications et journalisation ;
- configuration des seuils et des gains ;
- tests unitaires ou simulations des fonctions critiques.

## Validation logicielle

Les essais devront couvrir au minimum :

- simulation des quatre zones thermiques ;
- changement normal, alerte et critique ;
- démarrage et arrêt de la ventilation ;
- gel et remise à zéro de l'intégrale ;
- détection des capteurs défaillants ;
- coupure d'urgence ;
- retour sous le seuil d'alerte et acquittement ;
- réception de la notification ;
- comportement de la régulation sans dépassement excessif ;
- latence de coupure et d'alerte.

## Compilation et exécution

À ce jour, aucun code source, fichier de projet PlatformIO/Arduino/ESP-IDF ou procédure de compilation n'est présent dans le dépôt. Cette documentation sera complétée lorsque l'environnement de développement et les dépendances auront été finalisés.

