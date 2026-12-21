# Haier Local ESPHome

Intégration locale d'appareils Haier dans Home Assistant avec ESPHome, sans dépendance au cloud. Le but est de conserver les appareils existants, de récupérer leur télémétrie et, à terme, d'optimiser le lancement des cycles en fonction de la production photovoltaïque.

## Documentation

- [Protocoles CN2, CN6 et E++ 2.17 : formats, registres, offsets, conversions et exemples](PROTOCOLES.md)
- [Programmation des modules : mode ROM, double sauvegarde, flash et références](FLASH.md)

## Appareils

| Appareil | Modèle | Module Wi-Fi | Configuration ESPHome |
| --- | --- | --- | --- |
| Lave-linge séchant | HWD100-B14979-FR | HEWRQU1 de récupération (Thermor Nagano) | [2.2.0-rc34](haier-lave-linge.yaml) |
| Congélateur | H3F-320WSAAU1 | MK-QTWIFI-12 d'origine | [13.0.0](haier-congelateur.yaml) |

Les deux modules utilisent un Realtek RTL8710BN avec 2 Mio de Flash.

## Lave-linge séchant HWD100-B14979-FR

La machine n'était pas connectée à l'origine. Le module HEWRQU1 provient de mon ancienne interface Wi-Fi de climatisation Thermor Nagano, devenue inutile après le passage de la climatisation en local avec un ESP8266. Il dispose de deux UART et peut être alimenté en 5 V par la carte du lave-linge.

- Référence de la carte bandeau : 0021800238CA.
- Configuration SAV : EAH0.
- Version affichée dans le menu SAV : 2603.

### Matériel et câblage

- Module HEWRQU1 (Realtek RTL8710BN).
- Câble RJ45 utilisé uniquement comme faisceau de fils, pas comme interface Ethernet.
- Pont diviseur CN2 : 6,6 kΩ et 2,2 kΩ.
- Adaptateur USB-UART FT232RL configuré en logique 3,3 V pour la programmation du module sur banc.

Les fils du RJ45 sont soudés sur les vias de la carte électronique au niveau des connecteurs CN2, CN6 et CN7. Seuls CN2 et CN6 sont exploités à ce stade. CN7 (SDA, SCL, SDB, 5 V et GND) a été précâblé mais n'est pas raccordé au module : il n'est pas nécessaire au fonctionnement actuel.

| Signal côté machine | Raccordement HEWRQU1 | Remarque |
| --- | --- | --- |
| CN6 VIN 5 V | VIN, broche 15 | Alimentation du module |
| CN6 GND | GND, broche 14 | Masse commune |
| CN6 TX1 | PA18 / RXD | Liaison directe sur le montage testé |
| CN2 BUS | PA29 / LOG_RX, broche 13 | Via pont diviseur |
| CN2 GND | GND | Masse du diviseur |
| CN6 RX1 | Non raccordé | Pas d'émission |
| CN2 +12 V | Non raccordé | Ne pas alimenter le module avec cette tension |

Pont diviseur utilisé sur CN2 (rapport nominal 1/4) :

~~~text
CN2 BUS ----[ 6,6 kΩ ]----+---- PA29 / LOG_RX
                          |
                       [ 2,2 kΩ ]
                          |
CN2 GND ------------------+---- GND module
~~~

Le pont diviseur est propre au montage testé. Il ne constitue pas une isolation galvanique. Aucun pont diviseur n'est utilisé sur CN6 sur cette carte.

### Communications

| Bus | Paramètres | Utilisation |
| --- | --- | --- |
| CN2 | 4 800 bauds, 8N1 | Bus interne, requêtes/réponses avec CRC-16/ARC |
| CN6 | 9 600 bauds, 8N1 | Télémétrie, notamment trames de 60 octets débutant par 55 AA 3C |
| CN7 | Non utilisé | Liaison vers le bandeau |

Les deux UART du module sont configurées en réception uniquement. La régulation et les sécurités du lave-linge restent assurées par l'électronique d'origine.

### Fonctions principales

- Programme sélectionné, température de consigne, temps restant, phase du cycle et options identifiées.
- Température de l'eau et températures d'air de séchage.
- Vitesse réelle et demandée du tambour, sens de rotation, accélération et informations de balourd.
- État du verrouillage, commandes des électrovannes, vidange, chauffage et ventilation.
- Compteurs internes, estimation de la puissance et de l'énergie consommées, bilan de cycle et qualité de couverture des données.
- Surveillance des communications et mode de capture des trames pour poursuivre le décodage.

La consommation électrique reste une estimation et non une mesure certifiée. Certaines options sont identifiées à partir de signatures temporelles plutôt que d'un champ dédié.

## Congélateur H3F-320WSAAU1

Contrairement au lave-linge, le congélateur était déjà connecté à l'origine. Seul le module Wi-Fi d'origine MK-QTWIFI-12 (RTL8710BN) a été déposé, sauvegardé puis flashé avec ESPHome. La carte de commande, le faisceau et l'antenne d'origine sont conservés. Aucun module supplémentaire, pont diviseur ni modification de la carte frigorifique n'est nécessaire sur mon appareil.

La communication avec l'appareil se fait via le protocole série Haier E++ 2.17, en émission et réception : PA18 (RX), PA23 (TX), 9 600 bauds, 8N1. La régulation du compresseur reste entièrement gérée par le congélateur.

Fonctions principales : températures des sondes, consigne, mode Eco, état de la porte, fréquence du compresseur, niveau du ventilateur, alarmes et surveillance des communications.

## Rétro-ingénierie

Les configurations résultent de l'analyse des communications internes et de la comparaison des trames avec les réglages réellement sélectionnés sur les appareils.

Pour le lave-linge, les recherches s'appuient également sur les intégrations Haier existantes, les manuels SAV, les brevets, les données et APK hOn, ainsi que l'analyse et la décompilation sous Ghidra de firmwares Renesas RL78 (R5F100FGA) de modèles apparentés (familles 979 et 959). Le firmware exact 2603 n'a pas été récupéré. Les résultats issus des firmwares donneurs ne sont donc pas assimilés automatiquement à ceux de cette machine.

Pour le congélateur, l'analyse du firmware Wi-Fi d'origine et des échanges E++ a permis de remplacer la communication cloud par une communication locale. Une sauvegarde intégrale du firmware d'origine a été effectuée et vérifiée avant le flash.

## Programmation et installation

Les deux configurations utilisent ESPHome avec LibreTiny 1.14.0 et la cible `generic-rtl8710bn-2mb-788k`. Un fork local de LibreTiny est actuellement référencé par `/config/libretiny-haier-v121` ; il n'est pas encore fourni dans ce dépôt. La compilation complète des versions publiées reste à vérifier avec ce framework. Il ne s'agit pas encore d'une distribution prête à flasher.

Pour le HEWRQU1, le banc de programmation utilise LOG_RX / PA29 (broche 13) et LOG_TX / PA30 (broche 12), un FT232RL en logique 3,3 V et une alimentation 5 V indépendante sur VIN. Le pont temporaire de démarrage ROM utilisé sur ce module est une résistance de 1 kΩ entre LOG_TX et GND, retirée après mise sous tension du module séparé de la machine. La procédure de démarrage du MK-QTWIFI-12 d'origine est différente : ne pas transposer ce pont à ce dernier. Sauvegarder et vérifier le firmware d'origine avant de flasher. Les étapes de programmation et les commandes historiques sont détaillées dans [FLASH.md](FLASH.md). Le fork local reste à publier.

Renseigner les clés de `secrets.example.yaml` dans le fichier `secrets.yaml` de l'installation ESPHome. Ne pas publier ce dernier. Le congélateur utilise par défaut un OTA chiffré, sans autorisation de chargement en clair.

### Sécurité

Les cartes des appareils peuvent comporter des circuits reliés au secteur. Les interventions et la programmation sur banc se font appareil débranché, module séparé pour le flash, après vérification de l'absence de tension. La masse de la carte peut être référencée au secteur : ne pas brancher de PC, d'oscilloscope relié à la terre ou d'alimentation externe sur le montage pendant que l'appareil est alimenté. Vérifier les niveaux électriques et le brochage de chaque révision avant raccordement. Aucun contournement des sécurités de la machine n'est prévu.

## État du projet

Il reste à finaliser le décodage de la durée exacte de fin différée, du transport des codes défaut constructeur, de certains niveaux de séchage hors Coton et des options taches sur Mixte/Synthétique. Le pilotage du lave-linge n'est pas encore développé ; je souhaite terminer la partie lecture avant d'émettre sur les bus.

Côté matériel, le montage sur breadboard est provisoire. Il reste à réaliser un montage définitif, à concevoir un boîtier imprimé en 3D et à ajouter des photos. Les entités Home Assistant et leur présentation évolueront également.

L'objectif est notamment de libérer le Shelly 3EM utilisé pour le suivi des appareils afin de le réaffecter au suivi de ma production photovoltaïque, et de pouvoir par la suite privilégier les cycles lors des périodes de forte production solaire.

Projet présenté pour le concours HACF Noël Vert 2026.
