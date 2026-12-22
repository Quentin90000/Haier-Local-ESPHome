# Photos du matériel

[Retour au projet](../README.md) · [Guide de montage](../MONTAGE.md) · [Programmation](../FLASH.md)

## Carte de commande du lave-linge HWD100-B14979-FR

Référence 0021800238CA, étiquette V98538, version 2603, sérigraphie HZN V13783, VER E. Les photos montrent la carte avant le raccordement des fils.

| Côté composants et connecteurs | Côté sélecteur et étiquette |
| --- | --- |
| <img src="carte-0021800238CA-recto.webp" width="420" alt="Carte 0021800238CA côté composants"> | <img src="carte-0021800238CA-verso.jpg" width="420" alt="Carte 0021800238CA côté sélecteur"> |

### Repérage des points de raccordement

| CN7 — côté composants | CN2 et CN6 — côté sélecteur |
| --- | --- |
| <img src="carte-0021800238CA-recto-reperage.webp" width="420" alt="Repérage CN7"> | <img src="carte-0021800238CA-verso-reperage.webp" width="420" alt="Repérage CN2 et CN6"> |

| Connecteur | Fonction | Communication | Points de raccordement |
| --- | --- | --- | --- |
| CN2 | Bus interne, notamment moteur | 4 800 bauds, 8N1 | BUS : réception via le diviseur 6,6 kΩ / 2,2 kΩ (domaine 12 V) |
| CN6 | Interface Wi-Fi | 9 600 bauds, 8N1 | TX : réception des trames ; RX réservé au futur pilotage ; +5 V et GND : alimentation du module HEWRQU1 |
| CN7 | Afficheur du bandeau | I²C présumé, non décodé | SDA, SCL, SDB : 5 V au repos, précâblés mais non exploités |

Les tensions annotées correspondent à ma carte ; elles ne représentent pas nécessairement les niveaux haut et bas des signaux série. Ne pas les transposer à un autre modèle ni raccorder directement des GPIO 3,3 V sans vérifier leur compatibilité.

Voir le [schéma de raccordement](../MONTAGE.md#51-schéma-général-en-fonctionnement) et les [précautions électriques](../MONTAGE.md#précautions-indispensables) avant toute intervention.



## HEWRQU1 — module récupéré sur la climatisation Thermor

Module bleu, RTL8710BN. Antenne Wi-Fi intégrée au module, sans câble d’antenne externe. Le verso montre les marquages RXD, TXD, VIN, GND, LOG_RX et LOG_TX. Le module est réutilisé pour le lave-linge ; il ne s’agit pas de son module d’origine.

| Recto | Verso |
| --- | --- |
| <img src="HEWRQU1-recto.jpg" width="420" alt="HEWRQU1 recto"> | <img src="HEWRQU1-verso.webp" width="420" alt="HEWRQU1 verso"> |

## MK-QTWIFI-12 — module d’origine du congélateur

Module vert, RTL8710BN, sérigraphie HAIER_UPlug_8710BN 6V1. Antenne Wi-Fi intégrée au PCB, sans câble d’antenne externe. Le connecteur est repéré VIN, GND, RXD1 et TXD1.

| Recto | Verso |
| --- | --- |
| <img src="MK-QTWIFI-12-recto.webp" width="420" alt="MK-QTWIFI-12 recto"> | <img src="MK-QTWIFI-12-verso.webp" width="420" alt="MK-QTWIFI-12 verso"> |
