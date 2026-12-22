# Programmation RTL8710BN (AmebaZ)

[Accueil](README.md) · [Montage](MONTAGE.md) · [Protocoles](PROTOCOLES.md) · [Photos](photos/README.md)

Les deux modules utilisent un RTL8710BN (AmebaZ) avec 2 Mio de mémoire Flash. Leur procédure de démarrage en mode téléchargement est différente.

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

Le port LOG_UART sert à programmer le module et à lire son journal de démarrage (115200 bauds). Dans le YAML du lave-linge, je désactive le logger série (`logger.baud_rate: 0`) pour utiliser PA29 en réception sur CN2. Pour localiser les broches, se référer aux photos du module.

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

Cette méthode a fonctionné sur mon HEWRQU1. J’avais également essayé un pont sur EN, sans réussir à entrer en mode téléchargement.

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

Pour programmer le module, utiliser les pastilles LOG_UART. Les broches RXD1 et TXD1 du connecteur d’origine servent à communiquer avec le congélateur.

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

En mode téléchargement, le lecteur détecte les octets NAK `0x15`. J’ai ensuite effectué deux lectures à des débits différents : 460800 et 230400 bauds.

**Précautions :**

- Le dossier V11 ne précise pas la protection de TXD du FT232RL pendant le pont. Ne pas mettre à la masse une sortie qui impose un niveau haut : isoler TXD de LOG_U_IN durant le pont si nécessaire, puis rétablir la liaison après son retrait. Cette précaution n'est pas une nouvelle séquence testée.
- LOG_U_IN est le repère utilisé lors de l'essai V11, et non TX2 / PA30 de la procédure générique LibreTiny. Ne pas intervertir les deux méthodes.

### Latence FTDI sous Windows

1. Ouvrir le Gestionnaire de périphériques → Ports COM → USB Serial Port.
2. Ouvrir Propriétés → Paramètres du port → Avancé.
3. Régler **Latency Timer sur 2 ms** (au lieu de 16 ms), puis fermer et rouvrir le port.

Ce réglage a débloqué la lecture du MK-QTWIFI-12 avec ltchiptool 4.7.0.

| Information du journal de démarrage (115200 bauds) | Valeur |
| --- | --- |
| Microcontrôleur | RTL8710BN |
| SDK | uplugSDK 1.2.1.100.70995 |
| Firmware | e_3.1.11 |
| Matériel | R_4.1.00 |
| Date de compilation | 2019-03-01 |

## Double sauvegarde de la Flash

Les commandes suivantes sont à lancer dans l’invite de commandes Windows (cmd.exe), depuis un dossier vide réservé aux sauvegardes. Remplacer le numéro COM par celui de votre adaptateur FT232RL.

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

Les deux sauvegardes doivent avoir la même taille et le même contenu. Si ce n’est pas le cas, ne rien flasher et reprendre les lectures. Conserver les sauvegardes d’origine.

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

Repasser en mode téléchargement avant de lancer une seconde lecture indépendante :

~~~bat
.venv\Scripts\python.exe -m ltchiptool flash read -d %HAIER_COM% ambz dump_B.bin
dir dump_A.bin dump_B.bin
fc /b dump_A.bin dump_B.bin
certutil -hashfile dump_A.bin SHA256
certutil -hashfile dump_B.bin SHA256
~~~

**Contrôles avant flash :**

| Contrôle | Résultat attendu |
| --- | --- |
| Taille de chaque dump | 2 097 152 octets (2 Mio) |
| Comparaison binaire (fc /b) | Fichiers identiques |
| Empreintes SHA-256 | Identiques |

Les commandes de lecture sont reconstruites d'après le dossier maître et la documentation ltchiptool. Les images et commandes exactes de première écriture HEWRQU1 ne sont pas archivées.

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

Repasser en mode téléchargement, puis lancer la seconde lecture :

~~~bat
.venv\Scripts\python.exe -m ltchiptool -v flash read ambz dump_B.bin -d %HAIER_COM%
dir dump_A.bin dump_B.bin
fc /b dump_A.bin dump_B.bin
certutil -hashfile dump_A.bin SHA256
certutil -hashfile dump_B.bin SHA256
~~~

En cas de lecture instable, vérifier la latence FTDI et l'alimentation. Les deux acquisitions historiques ont été réalisées avec haier_dump_safe_v2.py (dossier V11) :

| Paramètre | Valeur |
| --- | --- |
| Débit ROM initial | 1 500 000 bauds |
| Débits de lecture négociés | 460 800 et 230 400 bauds |
| Fenêtre de lecture | 32 Kio |
| Taille des blocs | 1 024 octets |
| Flash intégralement vérifiée | 2 Mio |

Les scripts historiques ne sont pas fournis. Les commandes ltchiptool ci-dessus permettent deux lectures intégrales indépendantes. Si les dumps diffèrent ou sont incomplets, ne rien écrire.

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

Une fois le framework installé dans l’environnement ESPHome, renseigner votre fichier secrets.yaml, puis vérifier et compiler le YAML correspondant à votre appareil :

~~~sh
esphome config haier-lave-linge.yaml
esphome compile haier-lave-linge.yaml
# ou
esphome config haier-congelateur.yaml
esphome compile haier-congelateur.yaml
~~~

Pour une image UF2 compatible, ltchiptool peut reconnaître automatiquement le format du fichier. Voici la commande standard LibreTiny à utiliser depuis Windows avec l’image compilée, après vérification des sauvegardes :

~~~bat
.venv\Scripts\python.exe -m ltchiptool flash file firmware.uf2
.venv\Scripts\python.exe -m ltchiptool flash write --help
.venv\Scripts\python.exe -m ltchiptool flash write firmware.uf2 -d %HAIER_COM%
~~~

La méthode UF2 standard est issue de LibreTiny, non une transcription certifiée du premier flash HEWRQU1. Ne pas utiliser cette commande sur une image non reconnue ou un format/partitionnement non vérifié. Sur le congélateur, la migration initiale a été réalisée par écritures ciblées décrites ci-dessous plutôt que par effacement global.

## Migration historique du MK-QTWIFI-12 : OTA1

Voici les zones mémoire que j’ai identifiées sur mon MK-QTWIFI-12 (2 Mio). Le schéma n’est pas à l’échelle : les adresses OTA correspondent au début des partitions, pas à leurs tailles exactes.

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

La procédure V11 préserve OTA2 et le reste du secteur système. Le premier binaire OTA1 faisait 397 312 octets.

**Commandes historiques uniquement :** les images et scripts nécessaires ne sont pas fournis actuellement.

Avant toute écriture :

- Vérifier le partitionnement, les empreintes des fichiers et la lecture intégrale.
- Ne pas improviser les adresses ni recopier les mots de sélection d'un autre dump.
- Si les préconditions diffèrent, arrêter.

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
