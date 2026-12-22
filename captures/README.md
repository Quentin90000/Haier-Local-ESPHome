# Exemples de trames et captures Home Assistant

## Lave-linge HWD100-B14979-FR

Extraits du journal ESPHome du 20/12/2026, programme Coton à 40 °C, plafond d’essorage réglé à 1 400 tr/min, sans séchage. Communications observées en écoute passive.

### CN6 — 9 600 bauds, 8N1

```text
55 AA 3C 2F 1E 28 03 07 3D 19 48 2A 00 00 00 0F 0F 00 00 01 00 00 00 00 00 01 00 B0 00 D5 01 40 00 22 00 00 00 00 00 00 00 00 00 2D 00 82 00 2E 00 4B 00 E3 00 00 00 00 00 00 00 00
```

| Offset (base 0) | Octets | Interprétation |
| --- | --- | --- |
| 0–2 | 55 AA 3C | En-tête, trame de 60 octets |
| 3 | 2F | Coton |
| 5 | 28 | Consigne 40 °C |
| 9 | 19 | Eau à 25 °C |
| 26–27 | 00 B0 | Temps restant : 176 min |
| 42–43 | 00 2D | Vitesse demandée : 45 tr/min |
| 46–47 | 00 2E | Vitesse instantanée : 46 tr/min |

Les valeurs sur deux octets sont lues en big-endian (octet de poids fort en premier). La vitesse demandée à cet instant n’est pas le plafond d’essorage réglé au bandeau. Aucun checksum CN6 n’est identifié à ce stade.

### CN2 — 4 800 bauds, 8N1

```text
82 A0 03 29 98
82 1A 00 CC EA 09
81 80 08 2E 30
81 00 27 00 30 00 2D 00 29 87 2A
```

| Transaction | Interprétation |
| --- | --- |
| 82 A0 / réponse 82 1A | Hublot verrouillé |
| 81 80 / réponse 81 00 27 ... | Vitesse réelle du tambour : 39 tr/min |

Le CRC-16/ARC (initialisation 0, polynôme réfléchi 0xA001) des quatre trames a été vérifié ; CRC transmis octet fort puis octet faible.

## Congélateur H3F-320WSAAU1 — E++

Exemple de requête de lecture d’état **en clair** pour illustrer le format E++. Ce n’est pas une capture de la session XOR active :

```text
FF FF 0A 00 00 00 00 00 00 01 4D 01 59
```

| Champ | Octets (hexadécimal) | Fonction |
| --- | --- | --- |
| Préambule | FF FF | Début de trame |
| Longueur | 0A | Longueur du corps hors checksum |
| Flags | 00 | Mode clair |
| Adresse | 00 00 00 00 00 | Champ adresse |
| Type | 01 | Requête |
| Données | 4D 01 | Lecture de l'état |
| Checksum | 59 | Somme additive |

En session active, le logiciel utilise le flag 80 et le XOR du protocole.

Exemple de télémétrie réellement observée : sonde de dégivrage 86 00 (little-endian), soit 134 / 10 − 38 = −24,6 °C.

## Home Assistant — lave-linge

Captures de la version de développement, machine à l’arrêt. Les intitulés et les numéros de version peuvent différer du YAML publié ; les mesures non disponibles restent inconnues.

![Informations et capteurs](home-assistant-lave-linge-01.webp)

![Suivi de cycle et énergie](home-assistant-lave-linge-02.webp)

![Programme, hydraulique et moteur](home-assistant-lave-linge-03.webp)

![Diagnostic](home-assistant-lave-linge-04.webp)

## Home Assistant — congélateur

Captures du congélateur H3F-320WSAAU1 en fonctionnement, ESPHome 2026.12.2, version publique affichée 1.0.0.

![Commandes, consigne et état du compresseur](home-assistant-congelateur-01.webp)

![Températures des sondes et diagnostics](home-assistant-congelateur-02.webp)

![Surveillance E++, compteurs et signal Wi-Fi](home-assistant-congelateur-03.webp)

| Valeur relevée | Mesure |
| --- | --- |
| Température de consigne | −18 °C |
| Température réelle du congélateur | −18,4 °C |
| Fréquence du compresseur | 40 Hz |
| Temps de réponse E++ | 67 ms |
| Erreurs de checksum, erreurs de trame et pertes de communication | 0 depuis le démarrage (environ 4 min) |


## Journaux ESPHome — lave-linge en fonctionnement

Programme Mixte en cours (consigne 30 °C, sans séchage), phase de remplissage et brassage. La capture montre les valeurs décodées et les trames brutes reçues simultanément sur CN2 (`uart_debug`) et CN6 (`cn6_raw`).

![Journaux ESPHome CN2 et CN6 pendant un cycle Mixte](esphome-logs-lave-linge.webp)


## Home Assistant — lave-linge en fonctionnement

Captures du 21/12/2026, programme Mixte, consigne 30 °C, sans séchage (version de développement 2.3.0).

![État du bus CN2, commandes et chauffe du lavage](home-assistant-lave-linge-cycle-01.png)

![Phase de lavage avec chauffage, pesée et estimation de puissance](home-assistant-lave-linge-cycle-02.png)

![Températures, temps restant, verrouillage et vitesses de rotation](home-assistant-lave-linge-cycle-03.png)

![État des communications CN2/CN6 et couverture énergétique](home-assistant-lave-linge-cycle-04.png)

| Paramètre | Valeur observée |
| --- | --- |
| Durée prévue du cycle après pesée | 73 → 63 min |
| Durée prévue du lavage après pesée | 35 → 25 min |
| Puissance estimée pendant la chauffe | 2 103 W |
| Température de l'eau | 21 °C |
| Vitesse du tambour | 46 tr/min |
| Hublot | Verrouillé |
| Communication | CN2 et CN6 actifs |
| Couverture du calcul énergétique | 99,6 % |

La couverture représente la part de la durée observée du cycle prise en compte dans le calcul énergétique, pas sa précision.
