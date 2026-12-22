# Guide de montage et de mise en service

[Accueil](README.md) · [Programmation des modules](FLASH.md) · [Protocoles et décodage](PROTOCOLES.md) · [Photos du matériel](photos/README.md)

## Avertissement et responsabilité

Ce projet est personnel, indépendant de Haier et fourni en l'état, sans garantie de fonctionnement, de compatibilité ou d'absence de dommages. Toute reproduction, adaptation, installation ou utilisation s'effectue sous la responsabilité de la personne qui la réalise, à ses risques et périls.

Dans les limites autorisées par la législation applicable, je décline toute responsabilité concernant les dommages matériels ou corporels, les pannes et les autres préjudices résultant de l'utilisation du code, des schémas ou de leur adaptation. Une modification peut également affecter la garantie constructeur. Il appartient à chacun de vérifier la compatibilité de son matériel, de respecter les consignes de sécurité et de faire appel à une personne qualifiée si nécessaire.

## Sommaire

1. [Choisir son montage](#1-choisir-son-montage)
2. [Matériel nécessaire](#2-matériel-nécessaire)
3. [Repérer les fils et les broches](#3-repérer-les-fils-et-les-broches)
4. [Programmer le module sur banc](#4-programmer-le-module-sur-banc)
5. [Lave-linge : câblage complet](#5-lave-linge--câblage-complet)
6. [Congélateur : remontage du module](#6-congélateur--remontage-du-module)
7. [Configuration ESPHome et Home Assistant](#7-configuration-esphome-et-home-assistant)
8. [Première mise en service](#8-première-mise-en-service)
9. [Adapter un autre modèle](#9-adapter-un-autre-modèle)
10. [Dépannage](#10-dépannage)

## 1. Choisir son montage

| Situation | Solution |
| --- | --- |
| Lave-linge Haier HWD100-B14979-FR non connecté | Ajouter un module Wi-Fi HEWRQU1, écouter CN6 et CN2. |
| Congélateur H3F-320WSAAU1 déjà connecté | Reflasher uniquement son module Wi-Fi MK-QTWIFI-12 d'origine. Aucun ajout de matériel en fonctionnement. |

Pour un autre appareil, voir la [méthode d'adaptation](#9-adapter-un-autre-modèle) : ajout d'un module Wi-Fi sur un appareil non connecté ou réutilisation du module d'origine sur un appareil connecté.

### Précautions indispensables

**Risque électrique :** la masse logique peut être référencée au secteur. Débrancher l’appareil, contrôler l’absence de tension résiduelle avant démontage et soudure. Les mesures sur carte alimentée sont réservées aux personnes qualifiées.

- Ne pas connecter de PC, FT232RL, oscilloscope relié à la terre ou alimentation de banc au montage relié à la carte machine en fonctionnement.

- Le pont diviseur n’assure aucune isolation galvanique. Isoler et fixer le montage dans un boîtier adapté avant remise sous tension.

## 2. Matériel nécessaire

| Quantité | Élément | Utilisation |
| --- | --- | --- |
| 1 | Module HEWRQU1, Realtek RTL8710BN (Flash 2 Mio) | Lave-linge seulement ; récupération d'une clim Thermor Nagano |
| 1 | Module MK-QTWIFI-12 d'origine | Congélateur seulement ; déjà présent |
| 1 | Adaptateur USB-UART FT232RL, logique 3,3 V | Programmer les modules sur banc |
| 1 | Alimentation de banc 5 V isolée, régulée | Alimenter VIN du module déposé, pas les entrées UART |
| 1 | Résistance 6,6 kΩ (6600 Ω au total) | R1, CN2 sur le lave-linge |
| 1 | Résistance 2,2 kΩ (2200 Ω) | R2, CN2 sur le lave-linge |
| 1 | Résistance 1 kΩ (1000 Ω) | Pont temporaire ROM du HEWRQU1 uniquement |
| 1 | Faisceau 8 conducteurs (RJ45) | Liaison entre la carte du lave-linge et le module |
| 1 | Multimètre | Contrôles sur banc isolé, hors appareil |
| Selon montage | Fils, soudure, gaines isolantes, boîtier adapté | Raccordement définitif et protection |

R1 peut être constituée de trois résistances de 2,2 kΩ en série.

## 3. Repérer les fils et les broches

Les deux modules (HEWRQU1 et MK-QTWIFI-12) possèdent une antenne Wi-Fi intégrée au module, sans antenne externe à raccorder.

Voici le brochage du HEWRQU1 que j’utilise :

| Marquage / signal | GPIO | Broche relevée | Programmation | Fonctionnement du lave-linge |
| --- | --- | --- | --- | --- |
| LOG_RX | PA29 | 13 | RX depuis le FT232RL | RX CN2, 4800 bauds |
| LOG_TX | PA30 | 12 | TX vers le FT232RL | Non raccordée |
| RXD / RXD1 | PA18 | Repérer la sérigraphie | Non raccordée | RX CN6, 9600 bauds |
| TXD / TXD1 | PA23 | Repérer la sérigraphie | Non raccordée | Non raccordée |
| GND | — | 14 | GND banc | GND machine |
| VIN | — | 15 | +5 V banc | +5 V CN6 |

Pour PA18 et PA23, se fier aux marquages RXD et TXD du module. Je n’ai pas établi leur numéro de broche physique.

| HEWRQU1 : côté composants | HEWRQU1 : côté sérigraphies |
| --- | --- |
| <img src="photos/HEWRQU1-recto.jpg" width="320" alt="HEWRQU1 recto"> | <img src="photos/HEWRQU1-verso.webp" width="320" alt="HEWRQU1 verso"> |

## 4. Programmer le module sur banc

Avant de programmer le module sur banc, déconnecter tous les fils qui le relient à l’appareil.

### 4.1 Schéma du banc HEWRQU1

~~~text
                  BANC DE PROGRAMMATION ISOLÉ

 PC / USB       FT232RL (logique 3,3 V)        HEWRQU1
               ┌───────────────────┐        ┌────────────────────┐
     USB ──────┤                   │        │                    │
               │ TXD ───────────────────────► LOG_RX PA29 (13)   │
               │ RXD ◄─────────────────────── LOG_TX PA30 (12)   │
               │ GND ────────────────┐      │                    │
               │ VCC : non raccordé  │      │                    │
               └───────────────────┘ │      │                    │
                                      ├─────── GND (14)           │
  Alimentation 5 V                    │      │                    │
      - / GND ───────────────────────┘      │                    │
      + / 5 V ─────────────────────────────── VIN (15)            │
                                             └────────────────────┘

     LOG_TX / PA30 ──────[ 1 kΩ ]────── GND
     Pont ROM temporaire, retiré avant la communication série.
~~~

### 4.2 Mode téléchargement du HEWRQU1

1. Débrancher l'USB du FT232RL et couper le 5 V.
2. Mettre la résistance de 1 kΩ entre LOG_TX (PA30, broche 12) et GND.
3. Rétablir uniquement le 5 V de banc.
4. Retirer la résistance temporaire, puis rebrancher l'USB du FT232RL.
5. Lancer ltchiptool dans le dossier préparé, en utilisant le port COM de votre adaptateur.

### 4.3 Sauvegarde et flash

Voir [FLASH.md](FLASH.md) pour les commandes, les versions de ltchiptool et la sauvegarde : deux dumps identiques de 2 097 152 octets (SHA-256 et comparaison binaire).

MK-QTWIFI-12 : l’entrée ROM diffère du HEWRQU1 (écart entre le repérage V11 et TX2 dans LibreTiny). Voir [FLASH.md](FLASH.md).

**Prérequis de compilation :** LibreTiny 1.14.0 avec le correctif UART publié dans le dépôt. Voir [FLASH.md](FLASH.md) pour récupérer et préparer le framework exact. Les images et helpers OTA1 historiques du congélateur ne sont pas fournis.

## 5. Lave-linge : câblage complet

Modèle testé : HWD100-B14979-FR (code produit `31011208`), configuration SAV EAH0, version affichée 2603. Carte électronique utilisée : `0021800238CA` (référence SAV `49129732`, module d'affichage selon le catalogue de pièces). Seuls CN2 et CN6 sont utilisés. Ne pas déplacer ni couper les liaisons d'origine de l'appareil au profit du module.

Marquages de la carte : `V98538`, `HZN V13783`, `VER E`. Photos prises avant le raccordement des fils.

| Côté composants et connecteurs | Côté sélecteur et étiquette |
| --- | --- |
| <img src="photos/carte-0021800238CA-recto.webp" width="320" alt="Carte 0021800238CA côté composants"> | <img src="photos/carte-0021800238CA-verso.jpg" width="320" alt="Carte 0021800238CA côté sélecteur"> |

**[Photos annotées : points de raccordement CN2, CN6 et CN7](photos/README.md#repérage-des-points-de-raccordement)**

### 5.1 Schéma général en fonctionnement

~~~text
        CARTE PRINCIPALE HAIER                    HEWRQU1 (ESPHome)
  ┌─────────────────────────────┐              ┌──────────────────────┐
  │ CN6 : interface Wi-Fi       │              │                      │
  │                             │              │                      │
  │  VIN +5 V ────────────────────────────────── VIN (15)             │
  │  GND ───────────────────────────┬─────────── GND (14)             │
  │  TX1 ──────────────────────────────────────► RXD PA18 (9600)      │
  │  RX1       NON RACCORDÉ     │   │          │ TXD PA23 : NC        │
  │                             │   │          │                      │
  │ CN2 : bus interne           │   │          │                      │
  │  BUS ───[ R1 6,6 kΩ ]───●─────────────────► LOG_RX PA29 (4800)   │
  │                         │   │   │          │                      │
  │                         R2  │   │          │ LOG_TX PA30 : NC     │
  │                       2,2 kΩ│   │          │                      │
  │                         │   │   │          │                      │
  │  GND ───────────────────●───────┘          └──────────┬───────────┘
  │  +12 V, +5 V, WL : NC       │                         │ Wi-Fi
  │                             │                         ▼
  │ CN7 : non utilisé           │                   Home Assistant
  └─────────────────────────────┘

  NC = non connecté. Seuls les signaux indiqués sont reliés au module.
  Les deux flèches série entrent dans le module : aucun TX n'est relié.
~~~

Sur ma carte, CN2 et CN6 partagent la même masse (GND). Cette masse n’est pas la terre de protection.

### 5.2 Liste des fils à raccorder

| Signal côté carte | Destination côté module | Intermédiaire |
| --- | --- | --- |
| CN6 VIN +5 V | VIN, broche 15 | Aucun |
| CN6 GND | GND, broche 14 | Aucun |
| CN6 TX1 | PA18 / RXD | Aucun, sur la carte testée |
| CN2 BUS | PA29 / LOG_RX, 13 | R1 et R2, voir détail ci-dessous |
| CN2 GND | Masse commune GND | Bas de R2 |

### 5.3 Détail du pont diviseur CN2

~~~text
                        R1 = 6600 Ω
 CN2 BUS ─────────────[ 6,6 kΩ ]─────────●──── PA29 (LOG_RX)
                                         │
                                     [ 2,2 kΩ ] R2 = 2200 Ω
                                         │
 CN2 GND ────────────────────────────────●──── GND du module
~~~

Les résistances divisent la tension CN2 par quatre : Vout = Vin × 2,2 / (6,6 + 2,2) = Vin / 4.

| Tension d'entrée | Tension de sortie | Vérification |
| --- | --- | --- |
| 12 V | 3 V | Calcul théorique |
| 5 V | 1,25 V | Mesuré sur le diviseur seul, sur banc isolé |

Ce test vérifie le rapport des résistances, pas les caractéristiques du signal CN2 ni son isolation. Sur mon montage HEWRQU1, CN6 ne nécessite pas de diviseur supplémentaire.

### 5.4 Préparer et vérifier le raccordement

Ces interventions se font appareil hors tension. Si vous débutez, confiez-les à une personne qualifiée en sécurité électrique :

1. Repérer les vias CN2 et CN6 à partir des sérigraphies et des photos : CN2 (GND, WL, +5V, GND, BUS, +12V) ; CN6 (VIN, GND, RX1, TX1).
2. Souder le faisceau sur les vias identifiés, sans modifier les liaisons d’origine. CN7 précâblé mais inutilisé.
3. Vérifier la continuité des fils, l’absence de court-circuit, le pont diviseur et l’absence de raccordement des sorties TX du module.
4. Isoler et fixer le faisceau à distance des parties mobiles, chaudes et secteur.
5. Fixer le module et le diviseur dans un boîtier et remonter les protections.

## 6. Congélateur : remontage du module

Modèle H3F-320WSAAU1, module MK-QTWIFI-12, carte du module HAIER_UPlug_8710BN 6V1 (22/08/2020). L'accès au module se fait par le cache de la charnière supérieure, fixé par deux vis cruciformes, sur mon modèle. L'antenne Wi-Fi est intégrée directement au PCB du module. L'appareil doit être débranché du secteur.

| MK-QTWIFI-12 : côté composants | MK-QTWIFI-12 : côté étiquette et broches |
| --- | --- |
| <img src="photos/MK-QTWIFI-12-recto.webp" width="320" alt="MK-QTWIFI-12 recto"> | <img src="photos/MK-QTWIFI-12-verso.webp" width="320" alt="MK-QTWIFI-12 verso"> |

### 6.1 Faisceau d'origine

~~~text
  CARTE DE COMMANDE         FAISCEAU D'ORIGINE          MK-QTWIFI-12
  ┌─────────────────┐                                 ┌────────────────┐
  │ Alim. 5 V       ├────── rose ──────────────────────┤ VIN            │
  │ GND             ├────── noir ──────────────────────┤ GND            │
  │ TX appareil    ├────── vert ─────────────────────►│ RXD1 / PA18    │
  │ RX appareil    │◄───── blanc ──────────────────────┤ TXD1 / PA23    │
  └─────────────────┘                                 │ Antenne PCB    │
                                                       └────────────────┘
                                                              ⋮ Wi-Fi
                                                              ▼
                                                         Home Assistant
~~~

| Couleur relevée sur mon faisceau | Signal sur le module | Fonction |
| --- | --- | --- |
| Rose | VIN | Alimentation 5 V |
| Noir | GND | Masse |
| Vert | RXD1 / PA18 | Réception depuis le congélateur |
| Blanc | TXD1 / PA23 | Émission vers le congélateur |

Ces couleurs correspondent à mon faisceau ; elles peuvent différer sur un autre modèle.

### 6.2 Montage

1. Une fois le congélateur débranché et mis en sécurité, retirer les deux vis du cache de la charnière supérieure. Photographier les connecteurs et le passage des câbles avant de déposer le module.
2. Déconnecter le module du faisceau sans tirer sur les fils.
3. Sauvegarder puis flasher le module sur banc en suivant [FLASH.md](FLASH.md). Aucun fil de la carte frigorifique ne doit rester raccordé pendant la programmation.
4. Après le flash, couper l’alimentation du banc, puis débrancher le FT232RL et l’alimentation externe.
5. Rebrancher le faisceau d’origine, remettre le module et le cache en place. Sur ce congélateur, aucune modification supplémentaire n’est nécessaire.

## 7. Configuration ESPHome et Home Assistant

### 7.1 Préparer les fichiers

Dans votre installation ESPHome, récupérer le YAML correspondant à votre appareil et secrets.example.yaml. Reporter ses clés dans votre propre secrets.yaml, sans écraser un fichier existant :

~~~yaml
wifi_ssid: "VOTRE_SSID"
wifi_password: "VOTRE_MOT_DE_PASSE"
haier_lave_linge_api_key: "VOTRE_CLE_API_BASE64"
haier_congelateur_api_key: "VOTRE_AUTRE_CLE_API_BASE64"
~~~

Créer une clé API distincte pour chaque module, par exemple avec Python sur votre ordinateur (à lancer deux fois pour deux clés) :

~~~sh
python -c "import base64,secrets; print(base64.b64encode(secrets.token_bytes(32)).decode())"
~~~

Avant de compiler :

- **RTL8710BN :** installer le fork exact de LibreTiny et son correctif UART (voir [FLASH.md](FLASH.md)). Vérifier le chemin framework.source dans le YAML.
- **Autre microcontrôleur (ESP32, etc.) :** adapter la plateforme, la carte et les GPIO, puis vérifier la compilation. Le YAML fourni n'est pas directement flashable sur ESP32.
- Ne jamais publier secrets.yaml, les dumps d'origine ou les journaux contenant des identifiants.

### 7.2 Paramétrage des UART

| Appareil | UART | RX | TX | Bauds | Format |
| --- | --- | --- | --- | --- | --- |
| Lave-linge | CN2 | PA29 | Aucun | 4800 | 8N1 |
| Lave-linge | CN6 | PA18 | Aucun | 9600 | 8N1 |
| Congélateur | E++ | PA18 | PA23 | 9600 | 8N1 |

### 7.3 Compiler et installer

Dans le dossier de configuration ESPHome, si les prérequis sont disponibles :

~~~sh
esphome config haier-lave-linge.yaml
esphome compile haier-lave-linge.yaml
# OU, pour le congélateur :
esphome config haier-congelateur.yaml
esphome compile haier-congelateur.yaml
~~~

La première installation se fait par UART selon FLASH.md. Après le premier démarrage réussi, les mises à jour se font par Wi-Fi (OTA) avec le module opérationnel et la cible inchangée. Ne pas lancer un flash pendant un cycle de lavage.

## 8. Première mise en service

Une fois le montage contrôlé, isolé et les protections remontées, utiliser les commandes normales de l'appareil. Aucun câble USB ou instrument de mesure ne doit rester relié au montage.

**Connexion à Home Assistant**

1. Vérifier que le module est en ligne dans ESPHome Device Builder.
2. Dans Home Assistant : Paramètres → Appareils et services → ajouter l'intégration ESPHome.
3. Renseigner l'adresse du module si nécessaire et sa clé API.
4. Ouvrir les journaux via Wi-Fi.

**Contrôles par appareil**

| Lave-linge | Congélateur |
| --- | --- |
| Allumer le bandeau avec le bouton normal et sélectionner un programme. | Vérifier l'activation de la session XOR et la reconnaissance du TypeID dans les logs. |
| Comparer programme, température et temps restant avec l'affichage. Aucun envoi de commande série. | Comparer les températures et l'état de la porte avec l'appareil. |
| Si nécessaire, activer Capture UART CN2 et CN6, puis la désactiver après les essais. CN6 : en-tête 55 AA 3C ; CN2 : CRC-16/ARC. | Attendre les rapports détaillés (environ 75 s dans mes captures). Les rapports courts sont interrogés régulièrement. |
| Le bus peut être silencieux lorsque le bandeau est éteint. | Si le TypeID ne correspond pas, les commandes doivent rester bloquées. |

Tester uniquement les commandes normales de l'appareil. Ne pas provoquer volontairement de défaut, bloquer le moteur, shunter un verrou ou commander directement un actionneur. Les valeurs d'énergie du lave-linge sont des estimations, pas des mesures certifiées.

Pour enregistrer les logs depuis une console disposant d'ESPHome :

~~~sh
esphome logs haier-lave-linge.yaml --device ADRESSE_IP_DU_MODULE
~~~

Voir [PROTOCOLES.md](PROTOCOLES.md) pour les formats de trames.

## 9. Adapter un autre modèle

1. Relever le modèle de l’appareil, les références des cartes électroniques, le profil SAV et les connecteurs disponibles.
   - Appareil non connecté : rechercher une interface de communication interne et choisir un module compatible pour récupérer les données.
   - Appareil déjà connecté : relever la référence du module Wi-Fi et de son microcontrôleur. S’appuyer sur la documentation du fabricant (fiche technique, brochage, procédure de programmation), puis vérifier sa compatibilité avec ESPHome ou LibreTiny. Google est votre ami !
2. Identifier le brochage, les niveaux électriques, l’isolation, le type de bus et le sens des échanges avec une personne qualifiée.
3. Adapter l’interface aux niveaux électriques du bus et commencer par écouter les communications (RX uniquement).
4. Configurer les UART dans ESPHome et libérer les ports série utilisés par le logger. Pour la capture : `debug.direction: RX`, `dummy_receiver: true`.
5. Enregistrer les trames en changeant un seul réglage à la fois : programme, température, essorage ou option. Noter les réglages associés à chaque capture.
6. Comparer les captures pour retrouver la structure des trames, leur éventuel CRC et la position des champs (offsets). N’intégrer que les données identifiées.

Si vous souhaitez partager vos essais, indiquez le modèle, la carte, le module, le débit du bus et les réglages utilisés. Joignez les photos et les captures brutes.

## 10. Dépannage

| Symptôme | Vérification à effectuer |
| --- | --- |
| Impossible de lire la Flash sur banc | Port COM, logique FT232RL 3,3 V, liaison TX vers RX, masse, alimentation de banc, entrée ROM ; latence FTDI 2 ms pour le MK-QTWIFI-12. |
| Deux dumps différents | Arrêter avant toute écriture. Vérifier les raccordements et refaire des sauvegardes indépendantes sur banc. |
| ESPHome ne compile pas le YAML | Vérifier le framework exact, la cible, le chemin du fork et les clés secrets ; voir la procédure de compilation dans FLASH.md. |
| Module absent du réseau | Vérifier la configuration Wi-Fi sur banc et le démarrage du module, sans le relier à l'appareil alimenté. |
| Wi-Fi fonctionne, mais aucune trame lave-linge | Vérifier que le bandeau est allumé, le mode capture, les vitesses 4800/9600 et le raccordement réception seul. Si une correction physique est nécessaire, remettre hors tension d'abord. |
| Trames illisibles / CRC invalides | Vérifier débit, format, inversion et adéquation électrique par une personne compétente ; ne pas augmenter la tension ou supprimer un diviseur au hasard. |
| Programme identifié mais valeur incohérente sur un autre modèle | Conserver la capture ; ne pas corriger le champ par intuition. Le profil de la carte et les offsets peuvent être différents. |
| Congélateur communique mais pilotage indisponible | Vérifier le TypeID, la session XOR et la fraîcheur des rapports. Ne pas désactiver le watchdog de communication ni les contrôles de compatibilité. |
| Appareil présente un comportement anormal | Arrêter la machine par les commandes normales si possible, la débrancher et faire vérifier le montage. Ne pas continuer les essais en présence d'un défaut. |

### Références

- [Guide de programmation RTL8710BN/BX — LibreTiny](https://docs.libretiny.eu/docs/platform/realtek-ambz/)
- [ltchiptool — GitHub](https://github.com/libretiny-eu/ltchiptool)
- [Configuration UART ESPHome](https://esphome.io/components/uart/)
- [INRS — Travailler en sécurité face au risque électrique](https://www.inrs.fr/dam/inrs/CataloguePapier/ED/TI-ED-6177.pdf)

Montage définitif et boîtier 3D en cours.
