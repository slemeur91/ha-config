# Zigbee (24 appareils)

[← Retour README](../../README.md)

> 📦 **Add-on Apps** — Zigbee2MQTT → Mosquitto MQTT → HA

### Prises et multiprises (16 appareils)

| Nb | Fabricant | Modèle | Nom HA | Localisation | Documentation |
|---|---|---|---|---|---|
| 12 | Schneider Electric | Zigbee smart socket with power meter | Prise du Bureau, Salle de bain, Télévision, Cafetière, Jus d'orange, Hotte, Salle d'eau, Poêle, Chambre, Entrée, Garage, Informatique | Bureau, SdB, Suite parentale, Cuisine (×3), SdE, Séjour, Chambre, Entrée, Garage, Réseau | [📄 Manuel](../hardware/70213916.pdf) |
| 1 | UseeLink | 4 gang switch with USB | Multiprise du Salon droite | Salon | — |
| 2 | Shelly | Power strip 4 Gen4 | Multiprise du Séjour, Multiprise de la Salle de bain | Séjour, Salle de bain | [📄 Manuel](<../hardware/Shelly Power Strip Gen4 multilingual printed user and safety guide.pdf>) |
| 1 | SONOFF | S60ZBTPF Zigbee smart plug | Prise du Lave Vaisselle | Cuisine | — |

### Contacteurs DIN (3 appareils)

| Nb | Fabricant | Modèle | Description | Localisation | Documentation |
|---|---|---|---|---|---|
| 2 | Nous | DIN Switch | Contacteur avec mesure | Garage (Four, Climatisation) | [📄 Manuel](../hardware/NOUS.pdf) |
| 1 | Tongou | Din smart relay | Contacteur avec mesure | Garage (Chaudière) | [📄 Manuel](../hardware/SY1-SY2-Din-Rail-Smart-Switch-Operating-Manual-1.pdf) |

### Aqara — Capteur de présence radar FP300 (2 appareils)

| Nb | Fabricant | Modèle | Nom HA | Localisation | Documentation |
|---|---|---|---|---|---|
| 1 | Aqara | Presence sensor FP300 | Présence dans le WC de l'Étage | WC Étage | [📄 Manuel](../hardware/8298e7.pdf) |
| 1 | Aqara | Presence sensor FP300 | Présence dans le WC du RDC | WC RDC | [📄 Manuel](../hardware/8298e7.pdf) |

> IEEE : `0x54ef4410016dfa13` (Étage) / `0x54ef4410016df353` (RDC). FW `0.0.0_6542`, HW `1`. Capteur radar mmWave : présence (`binary_sensor.*_presence`), PIR (`binary_sensor.*_pir_detection`), température, humidité, luminosité, distance cible, sensibilité de détection, délai d'absence, portée de détection.

### Aqara — Capteur multi-état (1 appareil)

| Nb | Fabricant | Modèle | Description | Localisation | Documentation |
|---|---|---|---|---|---|
| 1 | Aqara | P100 Multi-state sensor | Capteur boîte aux lettres (posture/contact) | Extérieur | [📄 Manuel](../hardware/Multi-State_Sensor_P100_User_Manual_FR.pdf) |

### Capteurs divers (2 appareils)

| Nb | Fabricant | Modèle | Description | Localisation | Documentation |
|---|---|---|---|---|---|
| 1 | OWON | Temperature sensor | Sonde de température | Placard réseau | [📄 Manuel](../hardware/Manuel-utilisateur-Owon-THS317-ET.pdf) |
| 1 | Woox | Smart garden irrigation control | Vanne d'arrosage | Extérieur | [📄 Manuel](../hardware/manuel-utilisation-woox-R7060.pdf) |

