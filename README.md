# Haier Local ESPHome

Rétro-ingénierie des interfaces série de deux appareils Haier et intégration locale à Home Assistant via ESPHome, sans cloud constructeur.

## Appareils testés

| Modèle | Module Wi-Fi | Interface | Fonctionnement | Configuration |
| --- | --- | --- | --- | --- |
| HWD100-B14979-FR | HEWRQU1 (récupération Thermor Nagano) | CN2 / CN6 | Écoute passive | [2.2.0-rc34](haier-lave-linge.yaml) |
| H3F-320WSAAU1 | MK-QTWIFI-12 d'origine | Haier E++ 2.17 | Lecture / commande | [1.0.0](haier-congelateur.yaml) |

## Documentation

- [Montage et mise en service](MONTAGE.md) : matériel, brochages, schémas électriques, adaptation à d'autres modèles.
- [Protocoles](PROTOCOLES.md) : structure des trames, registres, offsets, conversions et exemples.
- [Programmation des modules](FLASH.md) : accès ROM, sauvegarde, flash.
- [Photographies des cartes](photos/README.md).
- Carte électronique expérimentale : PCB en cours de fabrication.
- [Exemples de trames et captures Home Assistant](captures/README.md).

## Aperçu dans Home Assistant

**Lave-linge HWD100-B14979-FR**

![Suivi du cycle de lavage](https://raw.githubusercontent.com/Quentin90000/Haier-Local-ESPHome/main/captures/home-assistant-lave-linge-cycle-01.png)

**Congélateur H3F-320WSAAU1**

![Commandes et état du congélateur](https://raw.githubusercontent.com/Quentin90000/Haier-Local-ESPHome/main/captures/home-assistant-congelateur-01.webp)

D’autres vues et les journaux ESPHome sont disponibles dans [les captures](captures/README.md).

## HWD100-B14979-FR — lave-linge séchant

| Identification | Référence |
| --- | --- |
| Code produit | 31011208 |
| Carte de commande / bandeau | 0021800238CA (SAV 49129732) |
| Marquages PCB | V98538, HZN V13783, VER E |
| Configuration SAV | EAH0 |
| Version affichée | 2603 |
| Module ajouté | HEWRQU1 — RTL8710BN, Flash 2 Mio |

J’ai récupéré le HEWRQU1 d’une climatisation Thermor Nagano que j’avais passée en local avec un ESP8266. Ses deux UART permettent d’écouter CN2 et CN6, et le module est alimenté directement par le 5 V de CN6. Les fils du faisceau sont soudés sur les vias de la carte. CN7 est précâblé, mais je ne l’utilise pas encore.

| Bus | GPIO RX | Débit (bauds) | Format | Adaptation |
| --- | --- | --- | --- | --- |
| CN6 (télémétrie) | PA18 | 9600 | 8N1 non inversé | Directe |
| CN2 (bus interne) | PA29 | 4800 | 8N1 non inversé | Diviseur 6,6 kΩ / 2,2 kΩ |

Aucune émission série vers le lave-linge. Le logger UART est désactivé (`baud_rate: 0`).

### Données disponibles

- Programme, température de consigne, rinçages, temps restant, phase, options identifiées.
- Température de l'eau et températures d'air de séchage.
- Vitesse réelle et demandée du tambour, sens, accélération, balourd.
- Verrouillage du hublot, électrovannes, vidange, chauffages et ventilation.
- Compteurs internes, puissance et énergie estimées, bilan de cycle.
- Surveillance des communications et capture brute CN2/CN6.

Certaines options sont reconnues en comparant les durées et les réglages transmis en début de cycle. L’énergie est estimée à partir des données de la machine, et non mesurée directement.

## H3F-320WSAAU1 — congélateur

La version publique 1.0.0 reprend la V13.1.1 de développement : mêmes échanges E++, commandes et surveillance, avec des entités de diagnostic simplifiées. L’uptime est affiché en mois de 30 jours et la dernière version du firmware est mémorisée pour reconnaître les changements de version.

Le congélateur était déjà connecté à l’origine. J’ai uniquement reflashé son module Wi-Fi MK-QTWIFI-12 (RTL8710BN, Flash 2 Mio), PCB HAIER_UPlug_8710BN 6V1. Il se trouve sous le cache de la charnière supérieure, fixé par deux vis cruciformes. Son antenne Wi-Fi est intégrée directement au PCB. Le faisceau et la carte frigorifique d’origine sont conservés.

| Protocole | RX | TX | Débit (bauds) | Format |
| --- | --- | --- | --- | --- |
| Haier E++ 2.17 | PA18 | PA23 | 9600 | 8N1 |

### Données et commandes

| Fonction | Données et commandes disponibles |
| --- | --- |
| Températures | Sondes ambiante, réfrigération, congélation, dégivrage et compartiment convertible (°C) |
| Réglages | Consigne de température (°C), S.Frz (super congélation), Fresher Zone ; lecture du mode Eco |
| Compresseur | État de fonctionnement et fréquence (Hz) |
| Ventilation | État de fonctionnement et niveau du ventilateur (0–10) |
| Autres états | Porte, éclairage, résistance chauffante |
| Alarmes | État, détail des alarmes et acquittement manuel |
| Diagnostic | Surveillance des communications E++ |

La régulation du compresseur reste assurée par le contrôleur d'origine.

## PCB "Test"

**Non approuvé - En cours de test**

Un PCB dédié au projet est en cours de fabrication. Il est actuellement en commande et son fonctionnement n’a pas encore été vérifié sur un exemplaire assemblé. La conception est donc expérimentale et ne doit pas être considérée comme validée.

## Matériel de programmation

- Adaptateur USB-TTL FT232RL utilisé pour la sauvegarde et le flash des modules RTL8710BN : [référence sur Amazon](https://www.amazon.fr/dp/B07LH54QHM/ref=nosim?tag=haierlocal-21) (lien rémunéré par Amazon).
- Résistance 1 kΩ et fils de raccordement pour le banc de programmation du HEWRQU1.

En tant que Partenaire Amazon, je réalise un bénéfice sur les achats remplissant les conditions requises.

Voir le [guide de programmation](FLASH.md) pour le montage.

## Compilation et installation

| Prérequis | Référence |
| --- | --- |
| Framework | ESPHome / LibreTiny 1.14.0 |
| Cible | generic-rtl8710bn-2mb-788k |
| Fork vérifié sur les deux appareils | [AllstarGER/libretiny — commit db96cd9](https://github.com/AllstarGER/libretiny/tree/db96cd9d3af823f7f6c15f0cb68ed981287576f6) |
| Correctif UART | [Patch local](libretiny-haier-uart-rx.patch) (PR étudiées : [#429](https://github.com/libretiny-eu/libretiny/pull/429), [#432](https://github.com/libretiny-eu/libretiny/pull/432)) |
| Chemin local du framework | /config/libretiny-haier-v121 |
| Configuration réseau et API | [secrets.example.yaml](secrets.example.yaml) |

1. Préparer le fork et son correctif en suivant [FLASH.md](FLASH.md#compilation-et-image-esphome).
2. Configurer les secrets, puis compiler le YAML correspondant à l'appareil.
3. Sauvegarder le firmware d'origine avant de programmer le module (voir [FLASH.md](FLASH.md)).

Les fichiers intermédiaires historiques du flash du congélateur restent à publier.

## Rétro-ingénierie

Sources étudiées : manuels SAV, brevets Haier, APK hOn, firmwares Renesas RL78 R5F100FGA de modèles apparentés (familles 979 et 959, décompilation Ghidra), captures sur les appareils et firmware Wi-Fi d'origine du congélateur. Le firmware exact 2603 de la machine n'a pas été récupéré.

Projets et ressources de référence :

- [Haier Climate — ESPHome](https://esphome.io/components/climate/haier/)
- [HaierProtocol — paveldn](https://github.com/paveldn/HaierProtocol)
- [LibreTiny](https://github.com/libretiny-eu/libretiny) · [ltchiptool](https://github.com/libretiny-eu/ltchiptool)
- [Ghidra](https://github.com/NationalSecurityAgency/ghidra)

Les tables de décodage correspondent aux modèles testés. Pour adapter le projet à un autre appareil, il faut relever son modèle, la référence de sa carte et de son module Wi-Fi, puis identifier le brochage, les niveaux électriques et le débit du bus. Le principe reste le même : enregistrer les trames en changeant un seul réglage à la fois. Voir la [méthode d’adaptation](MONTAGE.md#9-adapter-un-autre-modèle).

## Travaux en cours

- Fin différée : durée exacte sélectionnée.
- Défauts constructeur : transport exact des codes.
- Séchage hors Coton et traitements des taches Mixte/Synthétique.
- Pilotage du lave-linge (TX).
- Finition du montage, boîtier 3D et présentation Home Assistant.

## Sécurité et responsabilité

Les cartes peuvent être référencées au secteur, y compris via leur masse logique. Débrancher l'appareil, vérifier l'absence de tension résiduelle et programmer les modules sur banc séparé. Aucun raccordement de PC ou d'instrument relié à la terre sur une carte machine alimentée. Voir [précautions électriques](MONTAGE.md#précautions-indispensables).

Ce projet est personnel, indépendant de Haier et fourni en l'état, sans garantie de fonctionnement, de compatibilité ou d'absence de dommages. Toute reproduction, adaptation, installation ou utilisation s'effectue sous la responsabilité de la personne qui la réalise, à ses risques et périls.

Dans les limites autorisées par la législation applicable, je décline toute responsabilité concernant les dommages matériels ou corporels, les pannes et les autres préjudices résultant de l'utilisation du code, des schémas ou de leur adaptation. Une modification peut également affecter la garantie constructeur. Il appartient à chacun de vérifier la compatibilité de son matériel, de respecter les consignes de sécurité et de faire appel à une personne qualifiée si nécessaire.

## Licence

Copyright © 2026 Quentin90000.

Le code et la documentation originaux de Haier Local ESPHome sont publiés sous [GNU General Public License v3.0 (GPL-3.0)](LICENSE). Les composants et ressources de tiers restent soumis à leurs licences et droits respectifs. Le projet est fourni sans garantie ; voir les précautions ci-dessus.
