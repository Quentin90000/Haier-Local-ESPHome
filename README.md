# Haier Local ESPHome

Connecter un appareil Haier à Home Assistant sans passer par le cloud, qu'il soit déjà équipé d'un module Wi-Fi ou non. Les deux projets ci-dessous servent également de base pour adapter d'autres appareils de la marque.

**Pour commencer : [guide de montage pas à pas avec schémas, câblage et mise en service](MONTAGE.md).**

**[Photos des cartes et modules Wi-Fi (recto-verso)](photos/README.md)**

## Avertissement et responsabilité

Ce projet est personnel, indépendant de Haier et fourni en l'état, sans garantie de fonctionnement, de compatibilité ou d'absence de dommages. Toute reproduction, adaptation, installation ou utilisation s'effectue sous la responsabilité de la personne qui la réalise, à ses risques et périls.

Dans les limites autorisées par la législation applicable, je décline toute responsabilité concernant les dommages matériels ou corporels, les pannes et les autres préjudices résultant de l'utilisation du code, des schémas ou de leur adaptation. Une modification peut également affecter la garantie constructeur. Il appartient à chacun de vérifier la compatibilité de son matériel, de respecter les consignes de sécurité et de faire appel à une personne qualifiée si nécessaire.

## Modèles testés

| Appareil | Modèle | Solution | Configuration |
| --- | --- | --- | --- |
| Lave-linge séchant | HWD100-B14979-FR | Ajout d'un HEWRQU1 de récupération | [ESPHome 2.2.0-rc34](haier-lave-linge.yaml) |
| Congélateur | H3F-320WSAAU1 | Reflash du MK-QTWIFI-12 d'origine | [ESPHome 13.0.0](haier-congelateur.yaml) |

## Adapter le projet à un autre modèle Haier

Deux cas de figure :

- **Appareil non connecté** : identifier les connecteurs et bus de communication de la carte électronique. Sur mon lave-linge, j'utilise CN6 (interface Wi-Fi) pour récupérer les informations du programme et CN2 (bus interne) pour les informations moteur et actionneurs. Si CN6 transporte les informations que vous recherchez, il n’est pas nécessaire d’ajouter une écoute CN2. On peut ajouter un module ESPHome de récupération ou utiliser un autre microcontrôleur disposant des UART nécessaires, à condition d'adapter l'alimentation et les niveaux logiques.
- **Appareil déjà connecté** : identifier le module Wi-Fi, son microcontrôleur et son interface série. S'il est compatible avec ESPHome, il peut être possible de conserver ce module et de remplacer uniquement son firmware, comme pour mon congélateur.

Avant d'adapter un YAML à un appareil différent :

1. Relever le modèle exact, les références des cartes et les inscriptions près des connecteurs ; rechercher le schéma et le manuel SAV correspondant.
2. Identifier le brochage, la tension d'alimentation, les niveaux logiques et la nature du bus. Les noms CN2 et CN6 ne garantissent pas le même brochage d'une carte à l'autre.
3. Choisir le module et l'adaptation électrique en conséquence. Prévoir un UART par bus série à écouter. Commencer en réception seule (TX du module non raccordé).
4. Activer les journaux UART d'ESPHome, identifier le débit, puis comparer les trames obtenues en changeant les réglages un à un sur le bandeau. Les [formats de trames et registres déjà décodés](PROTOCOLES.md) permettent d'orienter cette recherche.
5. Adapter les GPIO, le débit, les tables de programmes et les offsets au modèle testé. Ne pas supposer que tout le décodage ou les commandes d'un autre modèle sont compatibles.

Le principe est de conserver la carte de commande et les sécurités d'origine. Pour l'instant, le lave-linge est uniquement surveillé ; le congélateur dispose d'une communication bidirectionnelle avec son contrôleur d'origine.

## Lave-linge séchant HWD100-B14979-FR

La machine n'était pas connectée à l'origine. J'ai réutilisé le module Wi-Fi HEWRQU1 qui traînait dans un tiroir depuis le passage de ma climatisation Thermor Nagano en local avec un ESP8266. Le HEWRQU1 est équipé d'un RTL8710BN (Flash 2 Mio), dispose de deux UART et accepte une alimentation 5 V sur VIN. Le retour d'expérience du congélateur Haier m'a également servi pour ce projet.

- Carte électronique utilisée pour le projet : `0021800238CA` (référence SAV `49129732`, désignée comme module d'affichage dans le catalogue de pièces). Marquages relevés : `V98538`, `HZN V13783`, `VER E`. [Photos de la carte](photos/README.md#carte-de-commande-du-lave-linge-hwd100-b14979-fr).
- Code produit de l'appareil : `31011208`.
- Configuration SAV : EAH0.
- Version affichée dans le menu SAV : 2603.

### Matériel utilisé

- Un module HEWRQU1.
- Un câble RJ45 de récupération, utilisé comme faisceau de huit fils et non comme câble réseau.
- Un assemblage résistif de 6,6 kΩ et une résistance de 2,2 kΩ pour l'adaptation du signal CN2.
- Une breadboard pour le montage provisoire.
- Un FT232RL en logique 3,3 V et une résistance de 1 kΩ pour l’entrée en mode téléchargement sur banc (pont temporaire retiré avant la programmation).

### Câblage du lave-linge

Les fils du RJ45 sont soudés sur les vias de la carte électronique principale au niveau des connecteurs CN2, CN6 et CN7. CN7 (SDA, SCL, SDB, 5 V et GND) a été précâblé mais n'est pas utilisé. Il n'est donc pas nécessaire de le raccorder pour reproduire ce montage.

**CN6 — alimentation et télémétrie**

Sur cette carte, je récupère directement le 5 V et la masse pour alimenter le module. La sortie TX1 du lave-linge est compatible avec l'entrée RX du HEWRQU1, sans pont diviseur supplémentaire.

| CN6 (lave-linge) | HEWRQU1 |
| --- | --- |
| VIN 5 V | VIN, broche 15 |
| GND | GND, broche 14 |
| TX1 | RXD / PA18 |
| RX1 | Non raccordé |

**CN2 — bus interne**

Le signal CN2 BUS présente un niveau électrique différent de celui de CN6. J'utilise donc un pont diviseur de tension 6,6 kΩ / 2,2 kΩ avant l'entrée LOG_RX (PA29, broche 13). GND du module et CN2 GND sont reliés sur le montage testé. Les autres broches de CN2, dont +12 V, ne sont pas raccordées au module.

~~~text
CN2 BUS ----[ 6,6 kΩ ]----+---- PA29 / LOG_RX
                          |
                       [ 2,2 kΩ ]
                          |
CN2 GND ------------------+---- GND module
~~~

Les valeurs des résistances correspondent à mon montage. Pour une autre carte, vérifier les niveaux avant de reprendre ce schéma : le diviseur n'apporte aucune isolation galvanique.

### Configuration série

| Bus | GPIO du module | Débit | Format | Direction |
| --- | --- | --- | --- | --- |
| CN6 | PA18 | 9600 bauds | 8N1, non inversé | RX uniquement |
| CN2 | PA29 | 4800 bauds | 8N1, non inversé | RX uniquement |

PA29 est utilisée pour écouter CN2 en fonctionnement ; le logger série doit donc être désactivé sur le HEWRQU1 (logger baud_rate: 0). Les logs restent disponibles par Wi-Fi. Le câblage de programmation sur banc est différent du câblage en fonctionnement.

### Fonctions principales

- Programme sélectionné, température de consigne, rinçages, temps restant, phase en cours et options identifiées.
- Température de l'eau et températures d'air de séchage.
- Vitesse réelle et demandée du tambour, sens de rotation, accélération et informations de balourd.
- État du verrouillage, commandes des électrovannes, vidange, chauffages et ventilation.
- Compteurs internes, estimation de la puissance et de l'énergie consommées, bilan de cycle.
- Surveillance des communications et capture des trames brutes pour poursuivre le décodage.

La consommation électrique reste une estimation. Certaines options sont identifiées à partir de signatures temporelles plutôt que d'un champ dédié.

## Congélateur H3F-320WSAAU1

Contrairement au lave-linge, le congélateur était déjà connecté à l'origine. Il ne nécessite aucun ajout de matériel en fonctionnement : seul le module Wi-Fi d'origine MK-QTWIFI-12 (RTL8710BN, Flash 2 Mio) a été déposé, sauvegardé puis flashé avec ESPHome.

Sur ce modèle, le module Wi-Fi se trouve sous le cache de la charnière supérieure, démontable en retirant les deux vis cruciformes. La carte de commande, le faisceau et l'antenne d'origine sont conservés. Aucun pont diviseur ni modification de la carte frigorifique n'est nécessaire sur mon appareil.

| Interface appareil | GPIO | Débit | Format |
| --- | --- | --- | --- |
| RX module | PA18 | 9600 bauds | 8N1 |
| TX module | PA23 | 9600 bauds | 8N1 |

Le protocole Haier E++ 2.17 fonctionne en émission et réception. La régulation du compresseur reste entièrement gérée par le congélateur.

Fonctions principales : températures des sondes, consigne, mode Eco, S.Frz, Fresher Zone, état de la porte, fréquence du compresseur, niveau du ventilateur, alarmes et surveillance des communications.

## Programmation et configuration ESPHome

Les deux configurations utilisent ESPHome avec LibreTiny 1.14.0 et la cible generic-rtl8710bn-2mb-788k. J'utilise un fork local de LibreTiny fonctionnel sur mes appareils, référencé dans les YAML par /config/libretiny-haier-v121. Il reste à le mettre à disposition ici. Ce chemin est à adapter à l'installation ESPHome de chacun ; le fork n'est pas une fonctionnalité en attente de développement.

**Pour les modules compatibles RTL8710BN :**

1. Préparer le [banc de programmation FT232RL](FLASH.md) avec le module séparé de l'appareil.
2. Passer le module en mode téléchargement ROM selon sa référence, sauvegarder deux fois le firmware d'origine et comparer les fichiers.
3. Renseigner les clés de secrets.example.yaml dans son propre secrets.yaml. Valider et compiler le YAML adapté avec le framework requis.
4. Flasher une image compatible avec le partitionnement du module, vérifier le démarrage et le raccordement avant remontage.
5. Ajouter le module à Home Assistant. Les mises à jour suivantes peuvent se faire en OTA, sans démontage.

Si vous utilisez un autre microcontrôleur compatible ESPHome, utilisez sa plateforme et sa procédure de flash habituelles. Le fork LibreTiny est lié au RTL8710BN, pas au décodage des protocoles Haier lui-même. Les GPIO et la configuration matérielle doivent être adaptés.

Le [guide de flash](FLASH.md) détaille les branchements de programmation, le pont ROM de 1 kΩ utilisé sur HEWRQU1, les particularités du MK-QTWIFI-12, ltchiptool, les commandes et les références GitHub. Les fichiers intermédiaires historiques du flash du congélateur ne sont pas encore fournis.

### Précautions électriques

Un appareil non connecté peut disposer de connecteurs alimentés, mais il faut identifier leur tension et leur isolation avant d'y raccorder du matériel. Un signal de quelques volts n'est pas nécessairement isolé du secteur. Les soudures se font appareil hors tension, après vérification de l'absence de tension. Pour le flash, débrancher le module de la machine et utiliser une alimentation de banc séparée ; ne pas relier un PC ou un oscilloscope mis à la terre à une carte machine alimentée. En cas de doute sur l'isolation ou le brochage, faire vérifier le montage par une personne qualifiée. Ces précautions valent également pour les autres modèles.

## Rétro-ingénierie et documentation

Les recherches s'appuient sur les intégrations Haier existantes, les manuels SAV, les brevets, les APK hOn, l'analyse avec Ghidra de firmwares Renesas RL78 R5F100FGA de modèles apparentés (familles 979 et 959) et les captures effectuées sur mes appareils. Le firmware exact 2603 n'a pas été récupéré ; les champs des modèles apparentés ne sont pas automatiquement transposables. Pour le congélateur, j'ai également étudié le firmware Wi-Fi original et la cartographie E++ de l'appareil.

- [Guide de montage et de mise en service : schémas, composants, étapes et dépannage](MONTAGE.md).
- [Protocoles CN2, CN6 et E++ 2.17 : formats, registres, offsets, conversions et exemples](PROTOCOLES.md).
- [Programmation des modules : mode ROM, double sauvegarde, flash et sources GitHub](FLASH.md).

Si vous adaptez le projet à un autre appareil, n'hésitez pas à partager sa référence, les cartes, le module utilisé, le débit UART et des captures annotées en indiquant le réglage associé. Pensez à retirer vos identifiants réseau et autres données privées.

## État du projet

Il reste à finaliser le décodage de la durée exacte de fin différée, du transport des codes défaut constructeur, de certains niveaux de séchage hors Coton et des options taches sur Mixte/Synthétique. Je souhaite terminer la partie lecture avant de développer le pilotage du lave-linge. Le montage sur breadboard est provisoire : montage définitif, boîtier imprimé en 3D, photos du câblage définitif et présentation des entités Home Assistant sont encore à faire.

L'objectif est de libérer mon Shelly 3EM pour le suivi de ma production photovoltaïque et, à terme, de lancer les cycles lorsque la production solaire est importante.

Projet présenté pour le concours HACF Noël Vert 2026.
