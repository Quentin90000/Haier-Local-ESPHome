# Programmation RTL8710BN (AmebaZ)

[Retour au README](README.md) | [Protocoles et cartographie](PROTOCOLES.md)

Procédure issue des essais HEWRQU1 (Thermor Nagano), dossier maître R8.63, et MK-QTWIFI-12 (congélateur H3F-320WSAAU1), dossier RE V11 du 11 décembre 2026. Les deux modules ont 2 Mio de Flash ; leurs méthodes de première installation ne sont pas interchangeables.

## Banc de programmation

FT232RL en logique 3,3 V, alimentation 5 V indépendante sur VIN du module, fils courts, multimètre et résistance 1 kΩ pour le HEWRQU1. Le FT232RL supporte la liaison ROM à 1,5 Mbaud. Ne pas confondre alimentation VIN du module et logique du microcontrôleur.

Déposer et isoler complètement le module de l'appareil secteur avant de le programmer. Ne pas connecter le PC à la carte machine alimentée, ne pas utiliser deux alimentations simultanément, vérifier les tensions et les points de test.

| FT232RL / alimentation | HEWRQU1 | MK-QTWIFI-12 |
| --- | --- | --- |
| TXD (3,3 V) | PA29 / LOG_RX, 13 | PA29 / LOG_U_IN |
| RXD (3,3 V) | PA30 / LOG_TX, 12 | PA30 / LOG_U_OUT |
| GND | GND, 14 | GND |
| Alimentation +5 V indépendante | VIN, 15 | VIN |
| VCC FT232RL | Non raccordé | Non raccordé |

Le port LOG_UART sert à la programmation, pas aux échanges E++ (PA18/PA23 à 9600 bauds). Le démarrage normal peut être observé à 115200 bauds sur LOG_UART. Sur le lave-linge PA29 est ensuite réaffectée à CN2, avec logger série désactivé.

## Mode téléchargement ROM

### HEWRQU1

Séquence validée sur banc :

1. Couper le 5 V, débrancher l'USB du FT232RL.
2. Mettre la résistance de 1 kΩ entre LOG_TX (PA30, broche 12) et GND.
3. Rétablir le 5 V.
4. Retirer le pont temporaire de 1 kΩ.
5. Rebrancher l'USB du FT232RL et lancer la commande de programmation.

EN n'a pas permis l'entrée ROM lors des essais. Cette méthode par coupure d'alimentation correspond au principe de la documentation LibreTiny pour AmebaZ.

### MK-QTWIFI-12

Seul le module Wi-Fi d'origine du congélateur a été flashé. Sur ce modèle, il est accessible sous le cache de la charnière supérieure, démontable avec deux vis cruciformes. Conserver la carte principale, le faisceau et l'antenne d'origine.

Le dossier V11 indique un pont temporaire au démarrage sur le point repéré LOG_U_IN / RX de programmation, ensuite retiré. Attention : cette désignation diffère du point TX2 / PA30 décrit dans la documentation officielle RTL8710BN. Le repérage mérite donc une vérification physique avant de reproduire le pont ; ne pas court-circuiter une sortie TX activement pilotée. Ne pas transposer ce repérage à un autre module. Le mode ROM se reconnaît aux NAK 0x15 émis par le chargeur. Voir la documentation LibreTiny pour le principe général de reset avec TX2 maintenu bas.

### Latence FTDI sous Windows

Gestionnaire de périphériques → Ports COM → USB Serial Port → Propriétés → Paramètres du port → Avancé → Latency Timer : 2 ms au lieu de 16 ms. Fermer puis rouvrir le port. Ce changement a débloqué la lecture du MK-QTWIFI-12 avec ltchiptool 4.7.0. Son journal normal à 115200 bauds indique RTL8710BN, uplugSDK 1.2.1.100.70995, firmware e_3.1.11, hardware R_4.1.00, build 2019-03-01.

## Double sauvegarde de la Flash

Commandes Windows cmd.exe. Utiliser un dossier de travail vide et adapter le numéro COM. Ne jamais écraser une sauvegarde d'origine.

### HEWRQU1 — ltchiptool 4.15.0

~~~bat
mkdir Haier_HEWRQU1
cd Haier_HEWRQU1
py -m venv .venv
.venv\Scripts\python.exe -m pip install ltchiptool==4.15.0 pyserial
.venv\Scripts\python.exe -m serial.tools.list_ports -v
.venv\Scripts\python.exe -m ltchiptool list families
.venv\Scripts\python.exe -m ltchiptool flash read --help
set "HAIER_COM=COM7"
.venv\Scripts\python.exe -m ltchiptool flash read -d %HAIER_COM% ambz dump_A.bin
~~~

Repasser en mode ROM pour une seconde lecture indépendante :

~~~bat
.venv\Scripts\python.exe -m ltchiptool flash read -d %HAIER_COM% ambz dump_B.bin
dir dump_A.bin dump_B.bin
fc /b dump_A.bin dump_B.bin
certutil -hashfile dump_A.bin SHA256
certutil -hashfile dump_B.bin SHA256
~~~

Critères : 2 097 152 octets pour chaque dump, comparaison binaire identique et SHA-256 identiques. Les commandes de lecture sont reconstruites d'après le dossier maître et la documentation ltchiptool ; les images et commandes exactes de première écriture HEWRQU1 ne sont pas archivées dans le dossier.

### MK-QTWIFI-12 — ltchiptool 4.7.0

~~~bat
mkdir Haier_MK_QTWIFI_12
cd Haier_MK_QTWIFI_12
py -m venv .venv
.venv\Scripts\python.exe -m pip install pyserial ltchiptool==4.7.0
.venv\Scripts\python.exe -m serial.tools.list_ports -v
set "HAIER_COM=COM7"
.venv\Scripts\python.exe -m ltchiptool -v flash read ambz dump_A.bin -d %HAIER_COM%
~~~

Nouvelle entrée ROM indépendante, puis :

~~~bat
.venv\Scripts\python.exe -m ltchiptool -v flash read ambz dump_B.bin -d %HAIER_COM%
dir dump_A.bin dump_B.bin
fc /b dump_A.bin dump_B.bin
certutil -hashfile dump_A.bin SHA256
certutil -hashfile dump_B.bin SHA256
~~~

En cas de lecture instable, vérifier la latence FTDI et l'alimentation. Le lecteur personnalisé haier_dump_safe_v2.py du dossier V11 a réalisé deux acquisitions à 460800 et 230400 bauds et vérifié la totalité des 2 Mio. Il dialoguait avec la ROM initialement à 1500000 bauds, négociait le débit, lisait par fenêtres de 32 Kio et blocs de 1024 octets. Les scripts historiques ne sont pas actuellement disponibles dans le dépôt. La méthode ltchiptool ci-dessus permet des lectures intégrales indépendantes. En cas de divergence ou lecture incomplète, ne rien écrire.

## Compilation et image ESPHome

Le YAML utilise la cible generic-rtl8710bn-2mb-788k, framework LibreTiny 1.14.0. Le fork local fonctionnel que j’utilise sur mes appareils est référencé par les deux YAML sous /config/libretiny-haier-v121. Il reste à publier pour permettre aux autres utilisateurs de reproduire la compilation. Le dossier V11 documente un précédent point de départ : [AllstarGER/libretiny, commit db96cd9](https://github.com/AllstarGER/libretiny/tree/db96cd9d3af823f7f6c15f0cb68ed981287576f6). Ce point de départ n'est pas garanti identique au fork local actuel ; ne pas remplacer celui-ci à l'aveugle.

Dans l'environnement ESPHome où le framework exact est installé, renseigner secrets.yaml localement puis valider et compiler le fichier de l'appareil :

~~~sh
esphome config haier-lave-linge.yaml
esphome compile haier-lave-linge.yaml
# ou
esphome config haier-congelateur.yaml
esphome compile haier-congelateur.yaml
~~~

Pour le format UF2, la méthode standard de LibreTiny consiste à laisser ltchiptool identifier le fichier. Exemple avec l'image compatible réellement compilée, depuis le poste Windows et après sauvegarde :

~~~bat
.venv\Scripts\python.exe -m ltchiptool flash file firmware.uf2
.venv\Scripts\python.exe -m ltchiptool flash write --help
.venv\Scripts\python.exe -m ltchiptool flash write firmware.uf2 -d %HAIER_COM%
~~~

La méthode UF2 standard est issue de LibreTiny, non une transcription certifiée du premier flash HEWRQU1. Ne pas utiliser cette commande sur une image non reconnue ou un format/partitionnement non vérifié. Sur le congélateur, la migration initiale a été réalisée par écritures ciblées décrites ci-dessous plutôt que par effacement global.

## Migration historique du MK-QTWIFI-12 : OTA1

Sur le module examiné, la sauvegarde et l'analyse ont établi :

| Zone | Adresse physique |
| --- | --- |
| Secteur système de sélection OTA | 0x9000–0x9FFF |
| Image OTA1 ESPHome | 0xB000 |
| Image OTA2 Haier d'origine | 0x105000 |
| Fin exclusive Flash | 0x200000 |

La procédure V11 préserve OTA2 et le reste du secteur système. Le premier binaire OTA1 était de 397312 octets. Les écritures ci-dessous sont **les commandes historiques documentées, pas une recette universelle**. Les images et helpers nécessaires ne sont pas fournis actuellement ; ne pas créer un secteur système en improvisant des adresses ou en recopiant les mots d'un autre dump. Valider le partitionnement, les empreintes des fichiers et la lecture intégrale avant chaque écriture. Si les préconditions diffèrent, arrêter.

~~~bat
py -m ltchiptool -v flash write haier-esphome-ota1.bin -d %HAIER_COM% -f ambz -s 0xB000
~~~

Après cette première écriture, effectuer une nouvelle lecture intégrale en ROM pour vérifier l'image OTA1 et l'absence de modification imprévue. Le dossier V11 utilise haier_verify_ota1.py, puis haier_activate_ota1.py prepare pour générer un secteur de 4096 octets en conservant le contenu hors mots de sélection. Sur le dump historique uniquement, la sélection passait de 0x08105000 / 0xFFFFFFFE à 0x080D0000 / 0xFFFFFFFF. Ces valeurs ne sont pas universelles.

~~~bat
py haier_activate_ota1.py prepare
py -m ltchiptool -v flash write haier_system_esphome.bin -d %HAIER_COM% -f ambz -s 0x9000
py haier_activate_ota1.py verify
~~~

La vérification consiste à relire toute la Flash et la comparer à l'image attendue. Le premier démarrage Wi-Fi opérationnel utilisait ensuite une version corrigée de l'image OTA1 :

~~~bat
py -m ltchiptool -v flash write haier-esphome-ota1-wifi-corrige.bin -d %HAIER_COM% -f ambz -s 0xB000
py haier_verify_wifi.py
~~~

Ces fichiers et helpers sont propres à la campagne V11. Le firmware d'origine sauvegardé reste privé (il peut contenir des informations réseau). Après activation, les mises à jour successives ont été réalisées via OTA standard ESPHome sur le module déjà opérationnel, sans nouvelle manipulation du secteur système. Tester les échanges locaux et l'apparition de la télémétrie avant de remonter définitivement le module. Ne pas effectuer de programmation pendant un cycle de lavage.

## Références

- [Guide de flash RTL8710BN/BX LibreTiny](https://docs.libretiny.eu/docs/platform/realtek-ambz/) : câblage, entrée ROM, partitionnement AmebaZ, formats UF2 et OTA.
- [Documentation ltchiptool](https://docs.libretiny.eu/docs/flashing/tools/ltchiptool/) et [dépôt GitHub](https://github.com/libretiny-eu/ltchiptool) : lecture, identification et écriture de fichiers.
- [LibreTiny](https://github.com/libretiny-eu/libretiny), [PR 429](https://github.com/libretiny-eu/libretiny/pull/429), [PR 432](https://github.com/libretiny-eu/libretiny/pull/432) : pistes étudiées durant le projet.
- [Fork AllstarGER/LibreTiny](https://github.com/AllstarGER/libretiny/tree/db96cd9d3af823f7f6c15f0cb68ed981287576f6) : référence historique V11.
- [ESPHome](https://github.com/esphome/esphome) et [composant LibreTiny](https://esphome.io/components/libretiny/).
- [Haismart Local](https://github.com/enapt/haismart-local), [HaierProtocol](https://github.com/paveldn/HaierProtocol), [haier-decoder](https://github.com/shmrymbd/haier-decoder), [Uplus Reborn](https://github.com/Zuz666/uplus-reborn), [Zee Refrigerator Local](https://github.com/realzeepro/zee-refrigerator-local) : références de rétro-ingénierie.
