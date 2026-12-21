# Haier Local ESPHome

Deux projets DIY pour intégrer des appareils Haier dans Home Assistant, sans passer par le cloud. Le matériel utilisé est un module Wi-Fi HEWRQU1 de récupération (Realtek RTL8710BN).

## Appareils

| Appareil | Modèle testé | Version |
| --- | --- | --- |
| Lave-linge séchant | HWD100-B14979-FR | [2.2.0-rc34](haier-lave-linge.yaml) |
| Congélateur | H3F-320WSAAU1 | [13.0.0](haier-congelateur.yaml) |

Le lave-linge utilise les bus CN2 et CN6 en réception uniquement. Le congélateur, connecté à l'origine, utilise son interface série E++ et dispose également de fonctions de communication active.

## Lave-linge

Suivi des programmes, phases, températures, tambour, verrouillage, électrovannes, vidange, chauffage et séchage. Estimation de l'énergie consommée, à partir des données internes et des mesures de référence. Certaines options sont reconnues par signatures temporelles : les niveaux hors Coton restent à valider sur la machine. Pas de pilotage du lave-linge à ce stade.

## Congélateur

Suivi des températures, consigne, porte, compresseur, ventilateur et alarmes selon les données disponibles sur le modèle testé.

## Installation

Ce dépôt est une première publication de travail, pas une distribution prête à flasher. Les deux configurations utilisent ESPHome et un fork local de LibreTiny 1.14.0, référencé par `/config/libretiny-haier-v121`. Ce fork et les instructions de compilation seront documentés séparément ; il n'est pas fourni ici. Ne pas remplacer le framework au hasard.

Renseigner les clés de `secrets.example.yaml` dans le fichier `secrets.yaml` de votre installation ESPHome. Ne pas publier ce dernier. Le congélateur utilise par défaut un OTA chiffré, sans autorisation de chargement en clair.

Les cartes des appareils peuvent comporter des circuits reliés au secteur. Toute intervention matérielle doit être effectuée hors tension, avec les précautions adaptées. Les niveaux électriques et le brochage doivent être vérifiés avant raccordement, y compris selon la révision de carte. Aucun contournement des sécurités de la machine n'est prévu.

## État du projet

Le projet évolue encore : documentation, schémas de câblage, nettoyage des entités, identification des dernières options et codes défaut du lave-linge, futur pilotage et boîtier imprimé en 3D. Les deux fichiers sont des configurations de développement ; leur compilation complète avec le framework particulier reste à vérifier avant toute installation.

Projet présenté pour le concours HACF Noël Vert 2026.
