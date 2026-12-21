# Programmation RTL8710BN (AmebaZ)

[Accueil](README.md) · [Montage](MONTAGE.md) · [Protocoles](PROTOCOLES.md) · [Photos](photos/README.md)

RTL8710BN (AmebaZ), Flash 2 Mio.

| Module | Appareil | Procédure |
| --- | --- | --- |
| HEWRQU1 | Module Thermor Nagano réutilisé pour le lave-linge | [Câblage et entrée ROM](#hewrqu1--câblage-et-entrée-rom) |
| MK-QTWIFI-12 | Module d'origine du congélateur H3F-320WSAAU1 | [Câblage et entrée ROM](#mk-qtwifi-12--câblage-et-entrée-rom) |

~~~mermaid
flowchart TD
  A[Module déposé et isolé] --> B[Brancher le banc de programmation]
  B --> C[Entrer en mode ROM]
  C --> D[Lire et comparer deux dumps complets]
  D --> E{Sauvegardes identiques ?}
  E -->|Non| F[Arrêt : aucun flash]
  E -->|Oui| G[Compiler et identifier le firmware]
  G --> H{Image et partitionnement vérifiés ?}
  H -->|Non| F
  H -->|Oui| I[Programmer puis vérifier par relecture]
  I --> J[Tester ESPHome]
  J --> K[Mises à jour OTA]
~~~

## Banc de programmation

- [FT232RL](https://www.amazon.fr/dp/B07LH54QHM/ref=nosim?tag=haierlocal-21) réglé en logique **3,3 V** (lien rémunéré par Amazon ; compatible liaison ROM à 1,5 Mbaud).
- Alimentation 5 V indépendante, fils courts, multimètre.
- Résistance 1 kΩ pour l'entrée ROM du HEWRQU1.

En tant que Partenaire Amazon, je réalise un bénéfice sur les achats remplissant les conditions requises.

> **Sécurité :** appareil débranché, module déposé et entièrement isolé de la carte machine. Aucun raccordement du PC à la carte machine alimentée. Une seule alimentation pour le module. Vérifier les tensions et le brochage avant tout branchement.

## HEWRQU1 — câblage et entrée ROM

Module bleu récupéré sur la climatisation Thermor Nagano. [Photos recto/verso](photos/README.md).

### Câblage du banc

~~~text
  FT232RL (logique 3,3 V)                 HEWRQU1
  ┌─────────────────────┐             ┌───────────────────────────┐
  │ TXD                 ├────────────►│ LOG_RX / PA29 (13)        │
  │ RXD                 ├◄────────────┤ LOG_TX / PA30 (12)        │
  │ GND                 ├───────┬─────┤ GND (14)                  │
  │ VCC : non raccordé  │       │     │                           │
  └─────────────────────┘       │     │                           │
                                │     │                           │
  Alimentation 5 V              │     │                           │
  ┌─────────────────────┐       │     │                           │
  │ - / GND             ├───────┘     │                           │
  │ +5 V                ├─────────────┤ VIN (15)                  │
  └─────────────────────┘             └───────────────────────────┘
~~~

Schéma de connexions, pas une vue physique des broches. Le port LOG_UART sert à la programmation (journal de démarrage à 115200 bauds). PA29 est réaffectée à CN2 dans le YAML du lave-linge (`logger.baud_rate: 0`).

### Pont temporaire de démarrage

~~~text
       HEWRQU1 — pont à ajouter uniquement au démarrage

          LOG_TX / PA30 (12) o────┐
                                  │
                                [ 1 kΩ ]   R1 temporaire
                                  │
                    GND (14) o────┘

       Retirer R1 avant de rebrancher l'USB du FT232RL.
~~~

| Étape | Alimentation 5 V | USB FT232RL | R1 (1 kΩ) |
| --- | --- | --- | --- |
| 1. Préparer | Coupée | Débranché | Absente |
| 2. Poser R1 | Coupée | Débranché | En place |
| 3. Démarrer en ROM | Mise sous tension | Débranché | En place |
| 4. Retirer R1 | Maintenue | Débranché | Retirée |
| 5. Programmer | Maintenue | Branché | Retirée |

Cette séquence a fonctionné sur le HEWRQU1 ; le pont sur EN n'a pas permis d'entrer en ROM.

## MK-QTWIFI-12 — câblage et entrée ROM

Module vert d'origine du congélateur : [identification et accès](MONTAGE.md#6-congélateur--remontage-du-module), [photos recto/verso](photos/README.md).

### Câblage du banc

~~~text
  FT232RL (logique 3,3 V)                 MK-QTWIFI-12
  ┌─────────────────────┐             ┌───────────────────────────┐
  │ TXD                 ├────────────►│ LOG_U_IN  / PA29          │
  │ RXD                 ├◄────────────┤ LOG_U_OUT / PA30          │
  │ GND                 ├───────┬─────┤ GND                       │
  │ VCC : non raccordé  │       │     │                           │
  └─────────────────────┘       │     │                           │
                                │     │                           │
  Alimentation 5 V              │     │                           │
  ┌─────────────────────┐       │     │                           │
  │ - / GND             ├───────┘     │                           │
  │ +5 V                ├─────────────┤ VIN                       │
  └─────────────────────┘             └───────────────────────────┘
~~~

Utiliser les pastilles LOG_UART, pas RXD1/TXD1 du connecteur de communication avec l'appareil.

### Entrée ROM : pont temporaire sur LOG_U_IN

Procédure utilisée lors des lectures du module vert le 11/12/2026 (dossier RE V11, § 2 et annexe A). Contrairement au HEWRQU1, le port série est ouvert **avant** la mise sous tension du module.

~~~text
       MK-QTWIFI-12 — pont de démarrage relevé dans V11

       LOG_U_IN / PA29 (RX) o────┐
                                 │  Pont temporaire
                        GND o────┘

       Ne pas confondre LOG_U_IN et RXD1 du faisceau.
~~~

| Étape | Alimentation 5 V | Port série FT232RL | Pont LOG_U_IN / GND |
| --- | --- | --- | --- |
| 1. Préparer | Coupée | Ouvert par le lecteur | Absent |
| 2. Poser le pont | Coupée | Ouvert | En place |
| 3. Entrer en ROM | Mise sous tension | Ouvert | En place |
| 4. Retirer le pont | Maintenue | Ouvert | Retiré |
| 5. Lire la Flash | Maintenue | Ouvert | Retiré |

Le lecteur détecte les NAK `0x15` à l'entrée ROM. Les deux acquisitions historiques ont ensuite été réalisées à 460800 et 230400 bauds.

**Précaution électrique :** le dossier V11 ne précise pas la protection de la sortie TXD du FT232RL pendant le pont. Ne pas mettre directement à la masse une sortie qui impose un niveau haut ; isoler TXD de LOG_U_IN durant le pont si nécessaire, puis rétablir la liaison après son retrait. Cette précaution de câblage n'est pas une nouvelle séquence testée. Le repère LOG_U_IN ci-dessus est celui de l'essai V11, et non le TX2 / PA30 de la procédure générique LibreTiny. Ne pas intervertir les deux méthodes.

### Latence FTDI sous Windows

Gestionnaire de périphériques → Ports COM → USB Serial Port → Propriétés → Paramètres du port → Avancé → Latency Timer : 2 ms au lieu de 16 ms. Fermer puis rouvrir le port. Ce changement a débloqué la lecture du MK-QTWIFI-12 avec ltchiptool 4.7.0. Son journal normal à 115200 bauds indique RTL8710BN, uplugSDK 1.2.1.100.70995, firmware e_3.1.11, hardware R_4.1.00, build 2019-03-01.

## Double sauvegarde de la Flash

Commandes Windows cmd.exe. Dossier de travail vide ; adapter le numéro COM.

~~~text
   Lecture ROM A ──► dump_A.bin ──┐
                                  ├──► fc /b + SHA-256
   Nouvelle entrée ROM            │           │
   Lecture ROM B ──► dump_B.bin ──┘           ▼
                                     2 fichiers de 2 Mio
                                     strictement identiques
                                              │
                                              ▼
                                     Sauvegarde hors ligne
~~~

Si la taille ou le contenu diffèrent, arrêter. Ne jamais écraser les sauvegardes d'origine.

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

Les deux YAML utilisent la cible `generic-rtl8710bn-2mb-788k` avec LibreTiny 1.14.0. Le framework utilisé sur mes appareils est basé sur [AllstarGER/libretiny, commit db96cd9](https://github.com/AllstarGER/libretiny/tree/db96cd9d3af823f7f6c15f0cb68ed981287576f6) (activation de la réception UART après `UART_Init()`), avec le [correctif local UART](libretiny-haier-uart-rx.patch) qui protège la lecture du tampon RX contre les interruptions concurrentes.

État vérifié sur mon installation le 21/12/2026 : `v1.14.0-1-gdb96cd9-dirty`, seul `cores/common/arduino/libraries/api/Serial/Serial.cpp` modifié (8 insertions, 1 suppression).

### Préparation du framework

Dans un terminal disposant de Git, curl et du dossier `/config` utilisé par ESPHome, sur une installation neuve :

```sh
git clone https://github.com/AllstarGER/libretiny.git /config/libretiny-haier-v121 &&
cd /config/libretiny-haier-v121 &&
git checkout --detach db96cd9d3af823f7f6c15f0cb68ed981287576f6 &&
curl -fL https://raw.githubusercontent.com/Quentin90000/Haier-Local-ESPHome/main/libretiny-haier-uart-rx.patch -o /tmp/libretiny-haier-uart-rx.patch &&
echo "a5c48747e77b461bfa9e7be3dfce497ae7f3ac19bcdf914af3b6d6e074f8e201  /tmp/libretiny-haier-uart-rx.patch" | sha256sum -c &&
git apply --check /tmp/libretiny-haier-uart-rx.patch &&
git apply /tmp/libretiny-haier-uart-rx.patch &&
git status --short &&
git describe --tags --always --dirty
```

Si le dossier existe déjà, vérifier son commit et ses modifications avant toute intervention ; ne pas appliquer deux fois le correctif. Adapter le chemin `source` des YAML si nécessaire. Cette procédure reproduit la source utilisée sur mon installation, mais une compilation indépendante à partir du dépôt public reste à tester.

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

Cartographie physique des zones identifiées sur le module examiné (2 Mio ; schéma non à l'échelle). Les blocs OTA indiquent les adresses de début, pas les tailles exactes des partitions.

~~~text
  Adresse         Flash MK-QTWIFI-12
  0x000000    ┌─────────────────────────────────────┐
              │ Zone hors migration OTA1            │
  0x009000    ├─────────────────────────────────────┤
              │ Secteur système (4 Kio)             │
              │ Sélection OTA : modification ciblée │
  0x00A000    ├─────────────────────────────────────┤
              │ Zone intermédiaire                  │
  0x00B000    ├─────────────────────────────────────┤
              │ OTA1                                │
              │ Image ESPHome : écriture ciblée     │
              │                                     │
  0x105000    ├─────────────────────────────────────┤
              │ OTA2                                │
              │ Firmware Haier d'origine : conservé│
              │                                     │
              │                                     │
  0x200000    └─────────────────────────────────────┘
              Fin exclusive de la Flash
~~~

~~~mermaid
flowchart TD
  A[Dump original vérifié] --> B[Écriture de l'image OTA1 à 0xB000]
  B --> C[Relire et comparer]
  C --> D{Image correcte et OTA2 intacte ?}
  D -->|Non| E[Arrêt]
  D -->|Oui| F[Préparer le secteur système à partir du dump]
  F --> G[Écrire le secteur à 0x9000]
  G --> H[Relire la Flash et vérifier]
  H --> I[Tester le démarrage ESPHome]
~~~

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
- [Fork AllstarGER/LibreTiny](https://github.com/AllstarGER/libretiny/tree/db96cd9d3af823f7f6c15f0cb68ed981287576f6) : base exacte vérifiée le 21/12/2026.
- [ESPHome](https://github.com/esphome/esphome) et [composant LibreTiny](https://esphome.io/components/libretiny/).
- [Haismart Local](https://github.com/enapt/haismart-local), [HaierProtocol](https://github.com/paveldn/HaierProtocol), [haier-decoder](https://github.com/shmrymbd/haier-decoder), [Uplus Reborn](https://github.com/Zuz666/uplus-reborn), [Zee Refrigerator Local](https://github.com/realzeepro/zee-refrigerator-local) : références de rétro-ingénierie.
