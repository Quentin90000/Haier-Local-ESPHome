# Protocoles Haier — notes de rétro-ingénierie

[Accueil](README.md) · [Montage](MONTAGE.md) · [Flash](FLASH.md) · [Lave-linge RC34](haier-lave-linge.yaml) · [Congélateur v1.0.0](haier-congelateur.yaml) · [Exemples de trames](captures/README.md)

**Périmètre :** HWD100-B14979-FR (EAH0, 2603) et H3F-320WSAAU1 (BD_275W Europe). Les trames sont écrites en hexadécimal et la numérotation des octets (offsets) commence à zéro. BE16 désigne une valeur 16 bits dont l’octet de poids fort arrive en premier ; LE16, l’inverse. Les champs non confirmés restent distingués des champs décodés.

## 1. Interfaces série

| Appareil | Liaison | UART | Format | Direction | Intégrité |
| --- | --- | --- | --- | --- | --- |
| Lave-linge | CN2 BUS | PA29 / LOG_RX | 4800, 8N1 | Écoute passive | CRC-16/ARC |
| Lave-linge | CN6 TX1 | PA18 / RXD | 9600, 8N1 | Écoute passive | Pas de checksum global identifié |
| Lave-linge | CN7 | Non utilisé | Non analysé | Aucun échange | — |
| Congélateur | Faisceau Wi-Fi d'origine | PA18 RX / PA23 TX | 9600, 8N1 | Bidirectionnelle | E++ 2.17, somme modulo 256 |

[Interfaces électriques et câblage](MONTAGE.md). Les trames CN2/CN6 sont observées en RX uniquement.

## 2. Lave-linge — CN2

### Format

| Type | Format (octets) | Exemple capturé |
| --- | --- | --- |
| Lecture | adresse, registre, longueur, CRC16 | 82 A0 03 29 98 |
| Réponse | adresse, données (longueur de la demande), CRC16 | 82 1A 00 DE E7 89 |
| Écriture observée | adresse, registre, longueur, données, CRC16 | 03 00 02 00 00 C0 E5 |
| Accusé | adresse, CRC16 | 03 01 40 |

Le numéro du registre ne figure pas dans la réponse. Il faut donc retrouver la requête précédente à partir de l’adresse, de la longueur et du CRC. Une ligne du logger UART peut contenir plusieurs trames ou seulement une partie de trame.

CRC-16/ARC : init 0x0000, polynôme réfléchi 0xA001, XOR final 0x0000. Contrairement à certaines implémentations utilisant ce CRC, le bus transmet le poids fort puis le poids faible. Exemple de vérification hors ligne :

~~~python
def crc16_arc(data):
    crc = 0
    for b in data:
        crc ^= b
        for _ in range(8):
            crc = (crc >> 1) ^ (0xA001 if crc & 1 else 0)
    return crc

assert crc16_arc(bytes.fromhex('82 A0 03')) == 0x2998
assert crc16_arc(bytes.fromhex('82 1A 00 DE')) == 0xE789
assert crc16_arc(bytes.fromhex('03 00 02 00 00')) == 0xC0E5
assert crc16_arc(bytes.fromhex('03')) == 0x0140
~~~

### Registres principaux

Les offsets commencent à zéro, au premier octet des données utiles (payload), sans l'adresse, le registre, la longueur ni le CRC. Les registres et les masques sont en hexadécimal. Les commandes indiquent une demande de la carte ; les retours logiques ne constituent pas une mesure électrique de l'actionneur.

| Registre | Champ | Fonction | Unité / valeurs |
| --- | --- | --- | --- |
| 0100 | 0–1, signé BE16 | Consigne de vitesse de rotation du tambour ; le signe indique le sens | tr/min |
| 0100 | 2–3, BE16 | Rampe d'accélération du moteur | tr/min/s (10 et 50 validés) |
| 0100 | 4–5 | Paramètre de limite interne du moteur, distinct de la vitesse réelle et de la sélection au bandeau | Non confirmée |
| 0200 | 1, bits 0–1 | Commande de verrouillage du hublot | 1 : déverrouillage demandé ; 2 : verrouillage demandé |
| 0200 | 2, masque 0x01 | Commande de l'électrovanne d'assouplissant | 0/1 |
| 0200 | 2, masque 0x02 | Commande de l'électrovanne de pulvérisation | 0/1 |
| 0200 | 2, masque 0x04 | Commande de l'électrovanne de lavage principal | 0/1 |
| 0200 | 2, masque 0x08 | Commande de la pompe de vidange | 0/1 |
| 0200 | 3, masque 0x02 | Demande de chauffe de la résistance de lavage (eau) | 0/1 |
| 0300 | 0, masque 0x01 | Demande de chauffe de la résistance de séchage (air) | 0/1 |
| 0300 | 0, masque 0x02 | Commande de l'électrovanne d'eau de condensation du séchage | 0/1 |
| 0300 | 0, masque 0x04 | Commande du ventilateur de circulation d'air de séchage | 0/1 |
| 8180 | 0–1, BE16 | Vitesse réelle de rotation du tambour | tr/min |
| 8188 | 0–1, BE16 | Indice d'irrégularité de rotation du tambour (balourd) | Indice brut |
| 8188 | 2–3, BE16 | Grandeur utilisée pour la pesée du linge | Valeur brute, pas de conversion en kg |
| 8188 | 4–5, signé BE16 | Angle de rotation cumulé du tambour | ° (saturation à ±32 400°) |
| 8190 | 0 / 1 | Deux grandeurs thermiques du moteur ; affectation physique exacte des sondes non identifiée | Valeurs brutes, conversion en °C non confirmée |
| 8190 | 2–3 | Mot d'état du moteur reconstruit par masque ; distinct des codes défaut constructeur | Bits d'état |
| 8198 | 3–4 | Grandeur électrique associée au bus continu du moteur | Valeur brute, conversion en V non confirmée |
| 8198 | 5–6 | Grandeur électrique moteur, courant supposé | Valeur brute, conversion en A non confirmée |
| 81B0 | 0 | Compteur de rotation du tambour | 12 ticks/tour, modulo 256 |
| 81B0 | 1 | Compteur temporel | 10 ms/tick, modulo 256 |
| 81B0 | 2–3 | Grandeur électrique moteur exploitée dans l'estimation de puissance | Valeur brute, conversion directe en W non confirmée |
| 81B0 | 4–5 | Grandeur secondaire utilisée pour la pesée du linge | Valeur brute, pas de conversion en kg |
| 82A0 | 0 | Retour d'état du verrouillage du hublot (distinct de l'ouverture physique de la porte) | 0x19 : déverrouillé ; 0x1A : verrouillé |
| 82A0 | 2 | Sonde de température de l'eau de lavage ; index inversé (255 − ADC), conversion par table firmware | °C après conversion |
| 82B0 | 0 | Compteur de commande de l'électrovanne d'assouplissant | s, saturation à 255 |
| 82B0 | 1 | Compteur de commande de l'électrovanne de pulvérisation | s, saturation à 255 |
| 82B0 | 2 | Compteur de commande de l'électrovanne de lavage principal | s, saturation à 255 |
| 82B0 | 3 | Compteur de commande de la pompe de vidange | s, saturation à 255 |
| 82B8 | 0–1, BE16 | Durée cumulée de chauffe de la résistance de lavage | s |
| 82B8 | 5 | Retour logique de chauffe de la résistance de lavage | 0/1 |
| 8390 | 0–1 | Sonde NTC de température d'entrée d'air de séchage ; ADC = haut × 4 + bas, conversion par table firmware | °C après conversion (résolution 0,1 °C) |
| 8390 | 2–3 | Sonde NTC de température de sortie d'air de séchage ; même conversion | °C après conversion (résolution 0,1 °C) |
| 8390 / 8398 | 8390[7] / 8398[0] | Durée cumulée de chauffe de la résistance de séchage ; BE16 réparti sur deux messages, vérifier leur fraîcheur et le débordement du compteur | s |
| 8398 | 3 | Retour logique de chauffe de la résistance de séchage, interprétation selon la phase | Valeur logique |
| 0500 | 5 octets | Message observé ; fonction exacte non déterminée, pas de preuve d'un transport général des défauts | Non identifiée |

En analysant de nouveau les captures du 17 décembre, j’ai retrouvé 131 633 paires requête/réponse CN2 avec CRC valide et 4 389 trames longues CN6. Ces captures comportent quelques interruptions et ne représentent donc pas nécessairement un cycle complet.

## 3. Lave-linge — CN6

### Enveloppe

- Trame longue : 55 AA 3C + 57 octets, soit 60 au total.
- Trame courte observée : 55 AA 0D + dix octets FF, soit 13 au total. Cette trame seule ne permet pas de distinguer une pause d’une annulation.
- Les suffixes 52–59 étaient nuls dans de nombreuses captures ; aucun checksum global n'a été identifié. Il serait incorrect de traiter ces octets comme un CRC validé.
- Pour décoder le flux, retrouver les débuts de trames attendus, vérifier les plages de valeurs et conserver les octets encore inconnus pour les prochaines analyses.

Exemple capturé pendant Coton 40 °C, sans séchage :

~~~text
55 AA 3C 2F 1E 28 03 07 3D 19 48 2A 00 00 00 0F
0F 00 00 01 00 00 00 00 00 01 00 B0 00 D5 01 40
00 22 00 00 00 00 00 00 00 00 00 2D 00 82 00 2E
00 4B 00 E3 00 00 00 00 00 00 00 00
~~~

Les octets 3=2F (Coton), 5=28 (40 °C), 6=03 (3 rinçages restants), 9=19 (25 °C), 26–27=00 B0 (176 min), 42–43=00 2D (45 tr/min demandés) et 46–47=00 2E (46 tr/min observés) illustrent le décodage.

### Cartographie de la trame longue

| Offset | Format | Signification |
| --- | --- | --- |
| 0–2 | 55 AA 3C | En-tête et longueur totale |
| 3 | U8 | Programme |
| 4 | U8 | Cible de niveau d'eau interne ; pas en litres |
| 5 | U8 | Consigne température (°C) |
| 6 | U8 | Rinçages restants ; pas nécessairement le nombre initial |
| 7 | U8 | Phase, dépend du programme |
| 8 | U8 | Indice niveau d'eau, pas en litres |
| 9 | U8 | Température eau (°C) |
| 10–11 | U8 | Grandeurs thermiques moteur B/A, reprises de CN2 8190 |
| 12 | U8 | Non attribué |
| 13 | U8 | Indicateur de fin du séchage principal, pas un sélecteur H1/H2/H3 |
| 14 | U8 | Référence thermique du séchage automatique (0 = non calculée) |
| 15–16 | U8 | Températures d'air séchage entrée/sortie, °C |
| 17 | U8 | État condensation |
| 18 | U8 | Signature de déverrouillage 0x32 |
| 19–20 | U8 | Diagnostic brut |
| 21–22 | U8 | Commandes assouplissant / pulvérisation |
| 23 | U8 | Non attribué |
| 24–25 | U8 | Commandes vidange / chauffe lavage |
| 26–27 | BE16 | Temps restant, minutes ; recalculé par le contrôleur |
| 28–29 | BE16 | Grandeur moteur brute, pas puissance secteur |
| 30–31 | BE16 | Grandeur de tension interne |
| 32–33 | BE16 | Résultat du dernier balourd ; 9999 = initialisation/indisponibilité |
| 34–35 | BE16 | Compteur d'énergie interne de séchage |
| 36–39 | 2 x BE16 | Coefficients internes C/K ; aucune conversion en humidité ou kg validée |
| 40–41 | BE16 | Statut moteur brut / diagnostic |
| 42–43 | signé BE16 | Consigne moteur tr/min |
| 44 | U8 | Non attribué |
| 45 | U8 | Durée de lavage en minutes |
| 46–47 | BE16 | Vitesse réelle du tambour tr/min |
| 48 | U8 | Non attribué |
| 49 | U8 | Seuil de balourd brut |
| 50–51 | BE16 | Balourd instantané brut |
| 52–59 | 8 octets | Suffixe brut, non attribué |

### Codes programmes intégrés (CN6[3])

| Hex | Programme | Hex | Programme |
| --- | --- | --- | --- |
| 01 | Lavage et séchage | 03 | Couette |
| 05 | Mixte | 0A | Laine |
| 0F | Express 15 | 13 | Délicat |
| 14 | Bébé coton | 1C | Essorage |
| 1D | Séchage seul | 27 | Rapide |
| 2F | Coton | 30 | Synthétique |
| 3E | i-Refresh | 43 | Coton 20 |
| A4 | Eco 40-60 | | |

Le numéro de phase dépend du programme sélectionné. Par exemple, 07 correspond à un lavage/régulation thermique en Coton ou Mixte, mais à l'essorage intermédiaire en Express 15. Exemples Coton : 02 pesée, 1A essorage final, 1D préchauffage séchage, 1E séchage principal, 1F refroidissement, 23 fin signalée. Mixte : 02 pesée, 17 essorage final, 20 fin signalée. Express 15 : 12 essorage final, 1A fin signalée. Voir la fonction de décodage du YAML pour la liste par programme ; ne pas inférer un état de fin uniquement depuis un numéro de phase.

### Options, énergie et limites

Rinçage+ : sur Coton, la valeur initiale de CN6[6] passe de 2 à 5 suivant P0–P3. Les options de séchage et taches exploitent les signatures de début de cycle (programme, phase, cible, température, rinçages, durée lavage, temps restant). Un supplément de temps ne suffit pas à identifier un pictogramme dans tous les cas. Les références relatives aux autres familles de programmes sont signalées comme calculées ou ambiguës dans RC34.

Le compteur chauffe séchage peut être reconstitué par CN2 8390[7] et 8398[0]. Le modèle issu de l'analyse des firmwares apparentés calcule U = floor(1000 x BE16(CN6[30:32]) / 1414) + 3 et P = floor(10 x U² / 345). La résistance nominale de 34,5 ohms est cohérente avec la pièce de séchage 0024000400 (1400 W / 220 V). Ce modèle ne constitue pas un wattmètre secteur ; la couverture, les phases, les états de chauffe et les lacunes sont pris en compte. La vitesse d’essorage sélectionnée au bandeau correspond à un plafond : la machine ne l’atteint pas forcément pendant le cycle.

Restent ouverts : durée exacte sélectionnée de fin différée, code défaut transporté sur EAH0, niveaux de séchage actifs hors Coton et signatures positives taches Mixte/Synthétique. Aucune conversion en kilogrammes de linge ou litres d’eau n’a été validée. Le firmware exact 2603 n'est pas disponible. La reconnaissance éventuelle de rapports E++ dans RC34 demeure un diagnostic, pas une preuve que ceux-ci sont émis par la machine.

## 4. Congélateur — E++ 2.17

Le module Wi-Fi d’origine MK-QTWIFI-12 échange des données dans les deux sens avec le congélateur. Le contrôleur frigorifique reste inchangé.

### Structure et contrôle d'intégrité

~~~text
FF FF | LEN | FLAGS | 5 octets adresse | TYPE | DATA | SUM
~~~

Index du corps après les deux octets FF : LEN=0, FLAGS=1, adresse=2..6, TYPE=7, DATA=8..LEN-1, SUM=LEN. LEN = 8 + taille DATA. Flags 00 = clair, 80 = XOR. Clé de protocole XOR répétée BD 5E AC 31, appliquée depuis TYPE jusqu'au dernier octet DATA. Ce mécanisme de protocole n'est pas un chiffrement moderne de sécurité. Dans le corps et SUM, chaque FF est échappé FF 55 sur le fil. Le préambule reste FF FF. SUM = somme modulo 256 du corps clair (LEN inclus, SUM exclu) ; en mode clair le code ajoute également 0x55 pour chaque FF du corps. Vérifier la somme après déséchappement et, si nécessaire, déchiffrement XOR.

Exemple de requête d'état claire : FF FF 0A 00 00 00 00 00 00 01 4D 01 59. En exploitation v1.0.0, les échanges d'état utilisent la session XOR négociée.

### Types de messages

| Type requête → réponse | DATA / fonction |
| --- | --- |
| 61 → 62 | 0007, version de protocole |
| 64 → 05 | 01CB04, négociation XOR |
| 70 → 71 | TypeID sur 32 octets |
| 01 → 02 | 4D01, lecture état ; réponse 6D01 sur 30 octets DATA |
| 06 → 05 | Rapport spontané 7D01 sur 76 octets DATA, ACK |
| 73 → 74 | Lecture alarmes, réponse 0F5A + masque 64 bits |
| 04 → 05 | Rapport spontané d'alarme, ACK |
| F0 → F1 | Demande d'état réseau, réponse 4 octets |
| 01 / 5Dxx | Écriture d'un paramètre, commande BE16 + valeur BE16 |
| 09 | Acquittement d'alarme, action manuelle uniquement |

Profil Haier : DeviceType 16004, BD_275W Europe, version cartographie 1.0.3 ; TypeID de modèle 200861051C408504160400718001990000000000000071800162420000000040 (également contrôlé par le YAML). Les écritures sont bloquées si le profil ne correspond pas, si la session XOR est inactive ou si la réponse directe est périmée.

### Rapport 6D01 (état court) et 7D01 (télémétrie)

Offsets dans DATA, en incluant les deux octets de code 6D01 ou 7D01.

| Rapport | Offset | Décodage |
| --- | --- | --- |
| Les deux | 10 | Consigne brute - 31 °C, valeurs 7/11/13/15/35 uniquement |
| Les deux | 15 | Bit 3 S.Frz ; bit 4 Fresher Zone |
| Les deux | 17 | Bit 1 porte ouverte |
| 7D01 | 30–31 | Sonde réfrigération BE16 x 0,1 - 38 °C |
| 7D01 | 36–37 | Sonde congélation, même conversion |
| 7D01 | 38–39 | Sonde dégivrage LE16 x 0,1 - 38 °C (ordre particulier) |
| 7D01 | 40–41 | Sonde ambiance BE16 x 0,1 - 38 °C |
| 7D01 | 42–43 | Sonde compartiment convertible, même conversion |
| 7D01 | 61 | Niveau ventilateur 0–10 |
| 7D01 | 65 | Fréquence compresseur (Hz) |
| 7D01 | 67 | Bits volets d'air, uniquement journalisés dans v1.0.0 ; affectation mécanique non vérifiée |
| 7D01 | 71 | Bit 0 résistance chauffante |
| 7D01 | 73 | Bit 0 éclairage |

Les sondes 16 bits dépassant 880 sont indisponibles. Exemple de dégivrage observé : 86 00 → LE16 134 → -24,6 °C. La cartographie constructeur contient d'autres propriétés non exposées dans v1.0.0, notamment affichage. Aucun compteur de puissance/énergie n'est identifié dans ce profil.

### Commandes du congélateur

La v1.0.0 autorise uniquement les écritures suivantes :

| Registre | Fonction | Valeurs autorisées |
| --- | --- | --- |
| 5D04 | Réglage de la température de consigne | Voir tableau ci-dessous |
| 5D21 | S.Frz (super congélation) | 0000 : désactivé ; 0001 : activé |
| 5D24 | Fresher Zone | 0000 : désactivé ; 0001 : activé |

**Consignes de température (5D04)**

| Valeur hexadécimale | Température | Mode associé |
| --- | --- | --- |
| 0007 | −24 °C | Congélation |
| 000B | −20 °C | Congélation |
| 000D | −18 °C | Congélation |
| 000F | −16 °C | Eco |
| 0023 | +4 °C | Fridge (réfrigération) |

Home Assistant affiche l'état confirmé par le congélateur après réception de sa réponse.

### Alarmes 0F5A

Le champ DATA contient l'identifiant 0F 5A suivi de 8 octets (64 bits d'alarme). Chaque bit actif signale une alarme ; si tous les bits sont à zéro, aucune alarme n'est signalée.

| Bit (décimal) | Alarme |
| --- | --- |
| 0 | Sonde de température ambiante |
| 1 | Sonde de température de réfrigération |
| 3 | Sonde de température de congélation |
| 4 | Sonde de température du compartiment convertible |
| 8 | Sonde de dégivrage |
| 10 | Communication entre les cartes électroniques |
| 12 | Ventilateur du congélateur |
| 14 | Dégivrage du congélateur |
| 18 | Dégivrage de la partie réfrigération |
| 33 | Porte ouverte |

Pour le bit n, l'octet à lire est DATA[9 − floor(n/8)] et le masque est 1 << (n % 8). Les bits non identifiés sont affichés par leur numéro.

### Supervision v1.0.0

**Fréquence des échanges E++**

| Échange | Intervalle |
| --- | --- |
| Lecture de l'état (4D01) | 5 s |
| TypeID (identification de l'appareil) | 10 s lors de l'identification |
| Interrogation des alarmes | 120 s |
| Rapport détaillé spontané du congélateur | Environ 75 s (observé, indépendant des interrogations) |

**Surveillance des communications**

| Événement | Délai |
| --- | --- |
| Réponse attendue à une transaction | 1 500 ms |
| État direct considéré comme périmé | 45 s |
| Rapport détaillé considéré comme périmé | 180 s |
| Reconnexion après absence d'échanges XOR | 120 s |

Le capteur « Dernière trame E++ » indique le temps écoulé depuis la réception de la dernière trame dont le checksum a été vérifié, en secondes. L'ancienneté du dernier rapport d'état est surveillée séparément.

La régulation et les protections du congélateur restent gérées par son firmware d'origine.

## 5. Reproduction et références

Sources : captures annotées, recoupement CN2/CN6, documentation SAV, cartographie constructeur et décompilation Ghidra (RL78 979/959 apparentés ; firmware 2603 indisponible). Les YAML référencés ci-dessus constituent l’implémentation.

- [ESPHome](https://github.com/esphome/esphome)
- [LibreTiny](https://github.com/libretiny-eu/libretiny)
- [ltchiptool](https://github.com/libretiny-eu/ltchiptool)
- [HaierProtocol](https://github.com/paveldn/HaierProtocol)
- [Haier Climate — ESPHome](https://esphome.io/components/climate/haier/)
- [Uplus Reborn](https://github.com/Zuz666/uplus-reborn)
- [Zee Refrigerator Local](https://github.com/realzeepro/zee-refrigerator-local)

Ces projets sont des références de travail ; ce dépôt n'est ni affilié à Haier, ni une implémentation officielle du constructeur.
