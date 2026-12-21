# Guide de montage et de mise en service

[Accueil](README.md) · [Programmation des modules](FLASH.md) · [Protocoles et décodage](PROTOCOLES.md) · [Photos du matériel](photos/README.md)

Ce guide explique comment raccorder le module, le programmer séparément et vérifier la réception des informations dans Home Assistant. Il décrit le matériel réellement utilisé sur les deux appareils testés, ainsi que la démarche à suivre pour un autre modèle.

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
| Autre modèle non connecté | Identifier le bus disponible, ses niveaux électriques et son débit. Adapter le câblage et le logiciel ; ne pas supposer que les noms des connecteurs suffisent. |
| Autre modèle déjà connecté | Identifier le module d'origine et son protocole. Réutiliser le module seulement si sa compatibilité est confirmée. |

### Précautions indispensables

La partie programmation sur banc se fait en très basse tension, module entièrement séparé de l'appareil. La partie qui concerne l'intérieur d'un appareil électroménager est différente : sa carte peut être reliée au secteur, y compris via sa masse logique. Si vous débutez, faites effectuer l'identification électrique, les mesures nécessaires et les soudures internes par une personne qualifiée. Les diagrammes documentent le montage testé ; ils ne prouvent pas que la carte est isolée du secteur.

- Débrancher l'appareil avant tout démontage ; faire vérifier l'absence de tension résiduelle avant intervention. Ne jamais travailler sur la carte lorsque l'appareil est alimenté.
- Ne pas connecter de PC, FT232RL, oscilloscope relié à la terre ou alimentation de banc au montage relié à la carte machine en fonctionnement.
- Les vérifications nécessitant des mesures sur une carte sous tension sont réservées à une personne qualifiée disposant du matériel de mesure approprié. Un multimètre en mode tension continue ne suffit pas pour qualifier les niveaux d'un UART ni son isolation.
- Le pont diviseur réduit un niveau de tension ; il n'isole pas galvaniquement. Les fils et le module doivent être isolés, maintenus mécaniquement et placés dans un boîtier adapté avant de remettre l'appareil sous tension. Ne laisser aucun montage volant accessible derrière la machine.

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
| 1 | Faisceau RJ45 de récupération, repérage des fils | Liaison entre la carte du lave-linge et le module |
| 1 | Multimètre | Contrôles sur banc isolé, hors appareil |
| Selon montage | Fils, soudure, gaines isolantes, boîtier adapté | Raccordement définitif et protection |

Une résistance totale de 6,6 kΩ peut aussi être obtenue avec trois résistances de 2,2 kΩ montées en série. Vérifier les valeurs au multimètre hors tension si elles ne sont pas identifiées. Une breadboard peut servir à préparer le circuit sur banc ; mon montage provisoire n'est pas un modèle à reproduire comme installation définitive.

## 3. Repérer les fils et les broches

Quelques termes : VIN = entrée d'alimentation du module ; GND = référence électrique commune du circuit ; TX = émission ; RX = réception ; UART = interface série. TX et RX sont nommés du point de vue de chaque appareil : TX de la machine va vers RX du module, jamais TX vers TX.

Sur le HEWRQU1, les références suivantes sont celles du module utilisé :

| Marquage / signal | GPIO | Broche relevée | Programmation | Fonctionnement du lave-linge |
| --- | --- | --- | --- | --- |
| LOG_RX | PA29 | 13 | RX depuis le FT232RL | RX CN2, 4800 bauds |
| LOG_TX | PA30 | 12 | TX vers le FT232RL | Non raccordée |
| RXD / RXD1 | PA18 | Repérer la sérigraphie | Non raccordée | RX CN6, 9600 bauds |
| TXD / TXD1 | PA23 | Repérer la sérigraphie | Non raccordée | Non raccordée |
| GND | — | 14 | GND banc | GND machine |
| VIN | — | 15 | +5 V banc | +5 V CN6 |

Les numéros de broches ne donnent pas à eux seuls l'orientation physique du module. Repérer le marquage et le sens des broches sur la carte réelle ; les photos recto-verso du HEWRQU1 sont disponibles ci-dessous. Aucune numérotation physique n'est attribuée ici aux signaux PA18 et PA23 faute de repère confirmé.

| HEWRQU1 : côté composants | HEWRQU1 : côté sérigraphies |
| --- | --- |
| <img src="photos/HEWRQU1-recto.jpg" width="320" alt="HEWRQU1 recto"> | <img src="photos/HEWRQU1-verso.webp" width="320" alt="HEWRQU1 verso"> |

## 4. Programmer le module sur banc

Le module doit être déconnecté de tous les fils provenant de la machine avant de suivre cette partie.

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
5. Lancer ltchiptool dans le dossier préparé avec le port COM réel.

Ne pas confondre cette résistance de 1 kΩ avec les deux résistances du pont diviseur CN2, qui ne servent pas à la programmation.

### 4.3 Sauvegarde et flash

Le [guide FLASH.md](FLASH.md) contient les commandes exactes de préparation Windows, les versions de ltchiptool, la double lecture de la Flash et les commandes de flash. Lire cette procédure avant toute écriture. Les deux sauvegardes doivent avoir chacune 2 097 152 octets et être identiques (comparaison binaire et SHA-256).

Pour le MK-QTWIFI-12, le câblage de programmation PA29/PA30 et l'alimentation VIN/GND suivent le même principe, mais le point de démarrage ROM de la carte doit être vérifié : le repérage historique V11 diffère du point TX2 indiqué par LibreTiny. Ne pas appliquer arbitrairement le pont HEWRQU1. Le guide de flash contient également la latence FTDI 2 ms et la méthode OTA1 historique.

**Point bloquant pour une première installation reproduite depuis ce dépôt :** le fork LibreTiny 1.14.0 utilisé chez moi est fonctionnel et référencé dans les YAML sous /config/libretiny-haier-v121, mais n'est pas encore distribué ici. Les images et helpers de la procédure OTA1 historique du congélateur ne sont pas publiés. Tant que les prérequis nécessaires à votre module ne sont pas disponibles, ne pas flasher une image quelconque en espérant qu'elle fonctionne. Vous pouvez toutefois utiliser la partie banc pour sauvegarder le firmware d'origine.

## 5. Lave-linge : câblage complet

Modèle testé : HWD100-B14979-FR (code produit `31011208`), configuration SAV EAH0, version affichée 2603. Carte électronique utilisée : `0021800238CA` (référence SAV `49129732`, module d'affichage selon le catalogue de pièces). Seuls CN2 et CN6 sont utilisés. Ne pas déplacer ni couper les liaisons d'origine de l'appareil au profit du module.

Marquages de la carte : `V98538`, `HZN V13783`, `VER E`. Photos prises avant le raccordement des fils.

| Côté composants et connecteurs | Côté sélecteur et étiquette |
| --- | --- |
| <img src="photos/carte-0021800238CA-recto.webp" width="320" alt="Carte 0021800238CA côté composants"> | <img src="photos/carte-0021800238CA-verso.jpg" width="320" alt="Carte 0021800238CA côté sélecteur"> |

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

Le schéma représente les connexions électriques, pas l'emplacement des broches sur le connecteur. La masse de référence CN2 et CN6 est commune dans mon montage. Ne pas utiliser de conducteur de protection (terre) à la place du GND du circuit.

### 5.2 Liste des fils à raccorder

| N° de repère à donner au fil | Signal côté carte | Destination côté module | Intermédiaire |
| --- | --- | --- | --- |
| 1 | CN6 VIN +5 V | VIN, broche 15 | Aucun |
| 2 | CN6 GND | GND, broche 14 | Aucun |
| 3 | CN6 TX1 | PA18 / RXD | Aucun, sur la carte testée |
| 4 | CN2 BUS | PA29 / LOG_RX, 13 | R1 et R2, voir détail ci-dessous |
| 5 | CN2 GND | Masse commune GND | Bas de R2 |

Cette numérotation est un exemple de repérage, pas le brochage Ethernet T568A/B ni les couleurs historiques du RJ45. Étiqueter les extrémités selon les conducteurs réellement utilisés. Le RJ45 n'est pas une prise Ethernet : ne jamais le brancher à un switch, un routeur ou un injecteur PoE.

### 5.3 Détail du pont diviseur CN2

~~~text
                        R1 = 6600 Ω
 CN2 BUS ─────────────[ 6,6 kΩ ]─────────●──── PA29 (LOG_RX)
                                         │
                                     [ 2,2 kΩ ] R2 = 2200 Ω
                                         │
 CN2 GND ────────────────────────────────●──── GND du module
~~~

R1 est placée en série entre BUS et l'entrée du module. R2 relie le point commun entre R1 et PA29 à GND. Les résistances n'ont pas de sens de montage. Ne pas inverser R1 et R2 : le rapport de division changerait.

Calcul théorique : Vout = Vin × R2 / (R1 + R2) = Vin / 4. Pour 12 V en entrée, le calcul donne 3 V en sortie. Il s'agit du rapport du diviseur, pas d'une affirmation que le bus sort toujours 12 V. Sur CN6, aucun diviseur supplémentaire n'est utilisé sur mon appareil.

Vérification simple du diviseur avant connexion à la machine ou au module : sur banc isolé, une alimentation 5 V appliquée à l'entrée du diviseur seul doit donner environ 1,25 V au point commun par rapport à GND. Couper ensuite l'alimentation. Ce test contrôle la disposition des résistances ; il ne valide pas les niveaux électriques réels du bus ni son isolation.

### 5.4 Préparer et vérifier le raccordement

Le travail interne suivant doit être réalisé hors tension et par une personne compétente en sécurité électrique si vous débutez :

1. Repérer les connecteurs et vérifier les sérigraphies avec la documentation de la carte. Photographier avant démontage. CN2 a notamment les marquages GND, WL, +5V, GND, BUS, +12V ; CN6 VIN, GND, RX1, TX1. Ce sont des noms relevés, pas un ordre de broches à reproduire sur une autre révision.
2. Utiliser uniquement les vias/pastilles identifiés pour le faisceau en conservant toutes les connexions d'origine. Ne pas ajouter de fil CN7 si l'objectif est seulement CN2/CN6.
3. Vérifier la continuité de chaque conducteur repéré et l'absence de court-circuit ou de pont de soudure, carte hors tension. Vérifier aussi le diviseur et l'absence de liaison TX du module vers la machine.
4. Isoler séparément les fils non utilisés et maintenir le faisceau à distance des pièces mobiles, chaudes et des parties secteur ; ne pas le pincer sous un capot.
5. Enfermer et fixer le module et le diviseur dans un boîtier adapté. Ne pas laisser la breadboard de développement exposée lors de la mise en service. Remonter les protections de la machine.

Contrôle avant mise en service : VIN sur 5 V CN6 (jamais +12 V), GND commun, TX1 CN6 sur PA18, BUS CN2 sur R1 puis PA29, R2 du point commun vers GND, aucun TX module raccordé, aucun FT232RL ou alimentation de banc raccordé.

## 6. Congélateur : remontage du module

Modèle H3F-320WSAAU1, module MK-QTWIFI-12, carte du module HAIER_UPlug_8710BN 6V1 (22/08/2020). L'accès au module et à son antenne se fait par le cache de la charnière supérieure, fixé par deux vis cruciformes, sur mon modèle. L'appareil doit être débranché.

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
  └─────────────────┘                                 └───────┬────────┘
                                                              │ Antenne d'origine
                                                              ▼ Wi-Fi
                                                         Home Assistant
~~~

| Couleur relevée sur mon faisceau | Signal sur le module | Fonction |
| --- | --- | --- |
| Rose | VIN | Alimentation 5 V |
| Noir | GND | Masse |
| Vert | RXD1 / PA18 | Réception depuis le congélateur |
| Blanc | TXD1 / PA23 | Émission vers le congélateur |

Ne pas prendre ces couleurs pour une norme Haier. Sur un autre faisceau, vérifier la référence et les connexions. Les 5 V sur VIN ne prouvent pas que PA18 accepte un signal UART de 5 V sur n'importe quel autre module. Le MK-QTWIFI-12 conserve son interface d'origine.

### 6.2 Montage

1. Après débranchement et mise en sécurité de l'appareil, retirer les deux vis du cache plastique de la charnière supérieure et accéder au module/antenne. Photographier les connecteurs et le cheminement des câbles.
2. Déconnecter le module du faisceau sans tirer sur les fils. Conserver l'antenne et son câble.
3. Sauvegarder et programmer le module sur le banc séparé en suivant FLASH.md ; aucun fil de la carte frigorifique ne doit être raccordé pendant le flash.
4. Une fois la programmation terminée, couper le banc et retirer le FT232RL et l'alimentation externe.
5. Rebrancher le connecteur d'origine tel qu'il était ; remettre l'antenne, le module et le cache en place. Ne rien modifier sur la carte frigorifique et ne pas ajouter de résistance.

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

Ne jamais publier secrets.yaml, les dumps d'origine ou les journaux contenant des identifiants. Pour le RTL8710BN, installer le fork exact utilisé par le projet avant compilation ; le chemin framework.source dans les YAML doit pointer vers sa vraie localisation. Ce fork fonctionne chez moi mais reste à publier. Si vous utilisez un ESP32, vous devez adapter la plateforme, la carte, les GPIO et vérifier la compilation ; le YAML n'est pas directement flashable sur un ESP32.

### 7.2 Paramétrage des UART

| Appareil | UART | RX | TX | Bauds | Format |
| --- | --- | --- | --- | --- | --- |
| Lave-linge | CN2 | PA29 | Aucun | 4800 | 8N1 |
| Lave-linge | CN6 | PA18 | Aucun | 9600 | 8N1 |
| Congélateur | E++ | PA18 | PA23 | 9600 | 8N1 |

8N1 signifie 8 bits de données, aucune parité, 1 bit d'arrêt. Ne pas confondre ces débits avec 115200 bauds pour le journal de démarrage du module ou avec le débit ROM de programmation.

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

1. Vérifier dans ESPHome Device Builder que le module est en ligne sur le réseau Wi-Fi. Dans Home Assistant : Paramètres → Appareils et services → ajouter l'intégration ESPHome, renseigner l'adresse du module si nécessaire et sa clé API.
2. Ouvrir les journaux via Wi-Fi. Le lave-linge peut être silencieux lorsque le bandeau est éteint ; allumer via le bouton normal puis sélectionner un programme. Vérifier que la température, le programme et le temps restant correspondent à l'affichage, sans envoyer de commande série.
3. Pour le lave-linge, activer temporairement l'entité de diagnostic Capture UART CN2 et CN6 si une capture est nécessaire. Le format CN6 attendu commence notamment par 55 AA 3C ; CN2 utilise un CRC-16/ARC. Désactiver la capture après les essais.
4. Pour le congélateur, vérifier dans les logs l'activation de la session XOR et la reconnaissance du TypeID. Les rapports d'état courts sont interrogés régulièrement ; les rapports détaillés ne sont pas nécessairement immédiats (environ 75 s dans mes captures). Vérifier que les températures et la porte sont cohérentes. Si le TypeID ne correspond pas, les commandes doivent rester bloquées.
5. Tester uniquement des actions normales et sûres au bandeau. Ne pas provoquer volontairement de défaut, bloquer le moteur, shunter un verrou ou commander directement un actionneur. Les valeurs d'énergie du lave-linge sont des estimations, pas des mesures certifiées.

Pour enregistrer les logs depuis une console disposant d'ESPHome :

~~~sh
esphome logs haier-lave-linge.yaml --device ADRESSE_IP_DU_MODULE
~~~

Remplacer le nom YAML si nécessaire, et ADRESSE_IP_DU_MODULE par l'adresse réelle. On peut aussi utiliser le bouton Logs du Device Builder. Comparer les messages avec [PROTOCOLES.md](PROTOCOLES.md).

## 9. Adapter un autre modèle

Ne pas recopier le schéma électrique du HWD100-B14979-FR sur une carte dont les caractéristiques n'ont pas été vérifiées. Procéder dans cet ordre :

1. Identifier le modèle, la référence de la carte, la configuration SAV éventuelle, le module Wi-Fi présent ou le connecteur prévu pour lui. Rechercher la documentation technique.
2. Faire déterminer le brochage, l'isolation électrique, les niveaux logiques haut/bas, la direction et la nature de l'interface par une personne qualifiée. Un bus peut être à un seul fil, bidirectionnel, différentiel ou ne pas être un UART TTL. Un ESPHome RX direct n'est pas universel.
3. Choisir le matériel d'écoute adapté et un module disposant des UART nécessaires. Pour une première écoute sur un bus UART compatible, ne raccorder que la réception et l'alimentation/référence validées. Prévoir une adaptation électrique ou une isolation appropriée si nécessaire, dimensionnée d'après le signal mesuré. Aucun TX sur un protocole inconnu.
4. Sur banc, configurer ESPHome avec les GPIO propres à votre module, le débit et un logger qui n'occupe pas l'UART d'écoute. Pour une capture de développement, la documentation ESPHome décrit le bloc UART debug direction RX avec dummy_receiver: true. Utiliser le logiciel en réception uniquement sur la machine, une fois le montage sécurisé. CN6 à 9600 bauds est un point de départ pour le modèle testé, pas une valeur universelle.
5. Capturer séparément quelques réglages normaux : programme, température, essorage, options. Modifier un seul paramètre à la fois. Noter le réglage de départ, chaque changement et les heures, conserver les journaux complets et vérifier la reproductibilité. Ne pas interpréter une valeur sur une seule trame.
6. Comparer les en-têtes, longueurs, CRC éventuels et offsets avec PROTOCOLES.md. Adapter les tables de programmes et les capteurs seulement lorsque le champ est identifié. Laisser les données inconnues en brut ou indisponibles.

Une contribution utile sur GitHub contient le modèle exact, les références des cartes et du module, les photos du connecteur hors tension, le débit UART, la capture brute et les réglages réellement sélectionnés. Masquer les données privées.

## 10. Dépannage

| Symptôme | Vérification à effectuer |
| --- | --- |
| Impossible de lire la Flash sur banc | Port COM, logique FT232RL 3,3 V, liaison TX vers RX, masse, alimentation de banc, entrée ROM ; latence FTDI 2 ms pour le MK-QTWIFI-12. |
| Deux dumps différents | Arrêter avant toute écriture. Vérifier les raccordements et refaire des sauvegardes indépendantes sur banc. |
| ESPHome ne compile pas le YAML | Vérifier le framework exact, la cible, le chemin du fork et les clés secrets ; le fork local n'est pas encore distribué. |
| Module absent du réseau | Vérifier la configuration Wi-Fi sur banc et le démarrage du module, sans le relier à l'appareil alimenté. |
| Wi-Fi fonctionne, mais aucune trame lave-linge | Vérifier que le bandeau est allumé, le mode capture, les vitesses 4800/9600 et le raccordement réception seul. Si une correction physique est nécessaire, remettre hors tension d'abord. |
| Trames illisibles / CRC invalides | Vérifier débit, format, inversion et adéquation électrique par une personne compétente ; ne pas augmenter la tension ou supprimer un diviseur au hasard. |
| Programme identifié mais valeur incohérente sur un autre modèle | Conserver la capture ; ne pas corriger le champ par intuition. Le profil de la carte et les offsets peuvent être différents. |
| Congélateur communique mais pilotage indisponible | Vérifier le TypeID, la session XOR et la fraîcheur des rapports ; ne pas désactiver les garde-fous du YAML. |
| Appareil présente un comportement anormal | Arrêter la machine par les commandes normales si possible, la débrancher et faire vérifier le montage. Ne pas continuer les essais en présence d'un défaut. |

### Références

- [Guide de programmation RTL8710BN/BX — LibreTiny](https://docs.libretiny.eu/docs/platform/realtek-ambz/)
- [ltchiptool — GitHub](https://github.com/libretiny-eu/ltchiptool)
- [Configuration UART ESPHome](https://esphome.io/components/uart/)
- [INRS — Travailler en sécurité face au risque électrique](https://www.inrs.fr/dam/inrs/CataloguePapier/ED/TI-ED-6177.pdf)

Les schémas sont fonctionnels et non des plans d'implantation physique. Ils reprennent les notes de montage et les références réellement relevées. Les photos du câblage définitif et la réalisation du boîtier sont à ajouter lors de la finalisation matérielle.
