# Intégrations (WiFi, Ethernet RJ45 & Autres) — 158 appareils

[← Retour README](../../README.md)

---

## Audio — SONOS (5 appareils)

> 🏠 **Natif HA** — Intégration : **Sonos** — [Documentation](https://www.home-assistant.io/integrations/sonos/)

| Nb | Modèle | Localisation | Connexion |
|---|---|---|---|
| 3 | Sonos One | Salle de bain, Séjour (×2 groupés), Salle d'eau | 🔌 Ethernet (RJ45) |
| 1 | Sonos Beam | Suite parentale | 🔌 Ethernet (RJ45) |
| 1 | Sonos Move | Bureau (nommé "Garage") | 📶 WiFi |

> ℹ️ Le Séjour dispose de 2 enceintes One groupées, comptées comme 1 dans HA.

---

## Climatisation — Daikin (4 appareils)

> 🏠 **Natif HA** — Intégration : **Daikin** — [Documentation](https://www.home-assistant.io/integrations/daikin/)

| Nb | Modèle | Gamme | Localisation | Connexion |
|---|---|---|---|---|
| 3 | CTXA15AW | Stylish Blanche R32 | Bureau, Chambre, Suite parentale | 📶 WiFi |
| 1 | FTXA35AW | Stylish Blanche R32 | Séjour | 📶 WiFi |

---

## Multimédia (7 appareils)

> 🏠 **Natif HA** — Intégration : **Bravia TV** (Sony) + **Apple TV**
> 🔧 **Marketplace** — Intégration : **Hue Sync Box** — [GitHub](https://github.com/mvdwetering/huesyncbox)
>
> 💡 Le **Hue Gradient Lightstrip** est positionné derrière la télé et piloté par la **Hue Play HDMI Sync Box** : celle-ci analyse le flux HDMI en temps réel et synchronise les couleurs du bandeau avec l'image affichée, créant un effet **Ambilight** sur le mur.

| Nb | Fabricant | Modèle | Localisation | Connexion | Intégration |
|---|---|---|---|---|---|
| 1 | Sony | KD-55A1 (OLED 55") | Salon | 🔌 Ethernet (RJ45) | Bravia TV |
| 1 | Apple | Apple TV | Salon | 🔌 Ethernet (RJ45) | Apple TV |
| 1 | Apple | Apple TV | Suite parentale | 🔌 Ethernet (RJ45) | Apple TV |
| 1 | Broadlink | RM4 Pro | Salon | 📶 WiFi | Broadlink |
| 1 | Broadlink | RM4 Pro | Suite parentale | 📶 WiFi | Broadlink |
| 1 | Philips | Hue Play HDMI Sync Box | Salon | 📶 WiFi | 🔧 Marketplace — Hue Sync Box |
| 1 | Philips | Hue Gradient Lightstrip | Salon | 〰️ Zigbee (via Hue Bridge) | 🏠 Natif HA — Hue |

---

## Qualité de l'air & Purification (4 appareils)

| Nb | Fabricant | Modèle | Localisation | Connexion | Intégration |
|---|---|---|---|---|---|
| 1 | Xiaomi | 米家PM2.5 (zhimi.airmonitor.v1) | Salon | 📶 WiFi | 🔧 Marketplace — Xiaomi Miot |
| 1 | Xiaomi | Mi Air Purifier (zhimi.airpurifier.m1) | Salon | 📶 WiFi | 🔧 Marketplace — Xiaomi Miot |
| 1 | Dyson | Pure Hot + Cool (purificateur, ventilateur, chauffage) | Salon | 📶 WiFi | 🔧 Marketplace — Dyson Local |
| 1 | Dyson | Pure Cool (purificateur, ventilateur) | Bureau | 📶 WiFi | 🔧 Marketplace — Dyson Local |

---

## Robots & Automatismes (4 appareils)

| Nb | Fabricant | Modèle | Localisation | Connexion | Intégration |
|---|---|---|---|---|---|
| 2 | Roborock | Mi Robot Vacuum (rockrobo.vacuum.v1) | Étage, Bas | 📶 WiFi | 🏠 Natif HA (Xiaomi Miio) |
| 1 | Husqvarna | Automower | Jardin | 📶 WiFi | 🏠 Natif HA |
| 1 | SwitchBot | Bot (WoHand) — appuie sur le bouton du NAS ZappitiNAS | Réseau | 🔵 Bluetooth | 🏠 Natif HA (SwitchBot) |

---

## Électroménager — WashData (3 appareils)

> 🔧 **Marketplace** — Intégration : **WashData** — [GitHub](https://github.com/3dg1luk43/ha_washdata)
> Suivi des cycles de lavage par analyse de consommation électrique (via prises connectées).

| Nb | Appareil | Nom HA |
|---|---|---|
| 1 | Lave-vaisselle | Lave vaisselle |
| 1 | Lave-linge | Lave linge |
| 1 | Sèche-linge | Sèche linge |

---

## Électroménager connecté — Home Connect NG (2 appareils)

> 🔧 **Marketplace** — Intégration : **Home Connect NG** — [GitHub](https://github.com/renaudallard/homeassistant_homeconnect)
> ✅ Local

| Nb | Fabricant | Modèle | Nom HA | Localisation |
|---|---|---|---|---|
| 1 | Siemens | TQ907DF5 | Machine à café 100 % automatique | Cuisine |
| 1 | Siemens | HM676G0S6 | slm-Four | Cuisine |

---

## Électroménager connecté — LocalThings (1 appareil)

> 🔧 **Marketplace** — Intégration : **LocalThings** — [GitHub](https://github.com/mbillow/localthings)
> ✅ Local

| Nb | Fabricant | Modèle | Nom HA | Localisation |
|---|---|---|---|---|
| 1 | Samsung | TP1X_REF_21K | Réfrigérateur | Cuisine |

---

## Santé — Withings (3 appareils)

> 🏠 **Natif HA** — Intégration : **Withings** — [Documentation](https://www.home-assistant.io/integrations/withings/)
> ☁️ Cloud

| Nb | Modèle | Description | Localisation |
|---|---|---|---|
| 1 | Body Comp | Balance connectée | Salle d'eau |
| 1 | BPM Connect | Tensiomètre | Suite parentale |
| 1 | Thermo | Thermomètre | Séjour |

---

## Serrures & Accès (2 appareils)

> 🏠 **Natif HA** — Intégration : **Nuki** — [Documentation](https://www.home-assistant.io/integrations/nuki/)

| Nb | Fabricant | Modèle | Localisation | Connexion | Documentation |
|---|---|---|---|---|---|
| 2 | Nuki | Smart Lock 3.0 Pro | Entrée, Garage | 📶 WiFi (via Nuki Bridge) | [📄 Manuel](../hardware/installationmanual_nukismatlock.pdf) |

---

## Météo & Capteurs — Netatmo (7 appareils)

> 🏠 **Natif HA** — Intégration : **Netatmo** — [Documentation](https://www.home-assistant.io/integrations/netatmo/) — [📄 Manuel](../hardware/dp_netatmo_fr-fr.pdf)
> ☁️ Cloud

| Nb | Modèle | Description | Localisation | Connexion |
|---|---|---|---|---|
| 1 | Smart Weather Station | Station météo principale | Salon | 📶 WiFi → ☁️ Cloud |
| 4 | Smart Indoor Module | Sonde température/humidité | Bureau, Chambre, Suite parentale, Extérieur | Protocole propriétaire → Station |
| 1 | Rain Gauge | Pluviomètre | Extérieur | Protocole propriétaire → Station |
| 1 | Wind Gauge | Anémomètre | Extérieur | Protocole propriétaire → Station |

---

## Énergie — EcoFlow (2 appareils cloud)

> 🔧 **Marketplace** — Intégration : **EcoFlow Cloud**
> ☁️ Cloud

| Nb | Modèle | Description | Localisation |
|---|---|---|---|
| 1 | DELTA Max | Batterie de stockage | Réseau |
| 1 | PowerStream | Micro-onduleur solaire | Extérieur |

---

## Énergie — Compteurs & Mesure (26 appareils)

### Linky & GAZPAR (2 appareils)

| Nb | Fabricant | Modèle | Intégration | Mode |
|---|---|---|---|---|
| 1 | Enedis | Linky | 📦 Application [MyElectricalData](https://github.com/MyElectricalData/myelectricaldata_import) | ☁️ Cloud |
| 1 | GrDF | GAZPAR | 📦 Application [Gazpar2MQTT](https://github.com/ssenart/gazpar2mqtt) | ☁️ Cloud |

### GCE EcoDevices RT2 (24 appareils de mesure)

> 🔧 **Marketplace** — Intégration : **Ecodevices RT2** — [GitHub](https://github.com/pcourbin/ecodevices_rt2)
> 🔌 Ethernet (RJ45)
> [📄 Mode d'emploi EcoDevice RT](<../hardware/Mode d'emploi EcoDevice RT.pdf>) — [📄 Mode d'emploi X-Bridge](<../hardware/mode-d'emploiX-BRIDGE.pdf>)

| Nom | Type | Localisation |
|---|---|---|
| Armoire Ecodevice RT2 | Poste consommation | Garage |
| Autre PC | Poste consommation | Consommation |
| Cabane | Poste consommation | Extérieur |
| Chaudière | Poste consommation | Cellier |
| Chauffe eau | Poste consommation | Cellier |
| Compteur Eau Chaude | Compteur impulsion eau | Cellier |
| Compteur Eau froide | Compteur impulsion eau | Cellier |
| Compteur GAZ | Compteur impulsion gaz | Extérieur |
| EcoRT2 | Passerelle | Garage |
| Eclairage | Poste consommation | Consommation |
| Four | Poste consommation | Cuisine |
| Index Base (EDF Info) | Télé-information | Garage |
| PC Cuisine+Ext | Poste consommation | Cuisine |
| PC Lave vaisselle | Poste consommation | Cuisine |
| PC LL et SL | Poste consommation | Salle de bain |
| PC Poêle | Poste consommation | Séjour |
| PC Réseau | Poste consommation | Réseau |
| Plaque | Poste consommation | Cuisine |
| Porte Boite aux Lettres | Entrée contact (porte principale) | Extérieur |
| Production | Poste production | Extérieur |
| Tele-Info | Poste | Extérieur |
| Trappe Boite aux Lettres | Entrée contact (trappe à lettres) | Extérieur |
| VMC | Poste consommation | Grenier |
| Volets | Poste consommation | Consommation |

---

## Prises connectées — Tuya (7 appareils)

> 🔧 **Marketplace** — Intégration : **LocalTuya** — [GitHub](https://github.com/rospogrigio/localtuya)
> 📶 WiFi → ✅ Local (sans cloud). L'intégration native Tuya (cloud) est désactivée.

| Nb | Fabricant | Description | Localisation | Documentation |
|---|---|---|---|---|
| 5 | Konyks | Multiprise 4 prises + 4 USB | Suite parentale, Salon gauche, Informatique, Bureau, Garage | [📄 Manuel Konyks](<../hardware/Konyks - Manuel Polyco v1..1 Update Web.pdf>) · [📄 Manuel UseeLink SM-SO306](../hardware/UseeLink_SM-SO306_UserManual.pdf) |
| 1 | Konyks | Pluviose — prise extérieure | Terrasse | — |
| 1 | Tuya | Multi-mode Gateway — passerelle | Informatique | — |

---

## Caméras (12 appareils)

> 🏠 **Natif HA** — Intégration : **Synology DSM** — [Documentation](https://www.home-assistant.io/integrations/synology_dsm/)
> 🔌 Ethernet (RJ45)
> 📹 Enregistrement et analyse vidéo via **Synology Surveillance Station** sur slm-disk4 (DVA1622)
> 🏠 **Natif HA** — Intégration : **Reolink** — [Documentation](https://www.home-assistant.io/integrations/reolink/) pour slm-camera6, slm-camera8, slm-camera9, le portier, le carillon et le hub

| Nb | Fabricant | Modèle | Nom HA | Localisation | Documentation |
|---|---|---|---|---|---|
| 1 | Axis | M1065-L | slm-camera1 | Séjour | [📄 Manuel](../hardware/um_m1065l_1632647_en_1704.pdf) · [📄 Installation](../hardware/ig_m1065l_1665730_en_1610.pdf) · [📄 Datasheet](../hardware/ds_m1065l_1650486_fr_1612.pdf) |
| 1 | Axis | M1065-L | slm-camera2 | Salon | [📄 Manuel](../hardware/um_m1065l_1632647_en_1704.pdf) · [📄 Installation](../hardware/ig_m1065l_1665730_en_1610.pdf) · [📄 Datasheet](../hardware/ds_m1065l_1650486_fr_1612.pdf) |
| 1 | TRENDnet | TV-IP572PI | slm-camera3 | Cellier | [📄 Manuel](../hardware/UG_TV-IP572P_TV-IP572PI(v1.0R).pdf) · [📄 Web guide](../hardware/FR_Web_TV_IP572PI(V1.0R)_04272012.pdf) · [📄 Spec](../hardware/FR_spec_TV-IP572PI(V1.0R).pdf) |
| 1 | Axis | M1065-L | slm-camera4 | Palier | [📄 Manuel](../hardware/um_m1065l_1632647_en_1704.pdf) · [📄 Installation](../hardware/ig_m1065l_1665730_en_1610.pdf) · [📄 Datasheet](../hardware/ds_m1065l_1650486_fr_1612.pdf) |
| 1 | Hikvision | DS-2CD2142FWD-IS | slm-camera5 | Extérieur | [📄 Manuel](../hardware/DS-2CD2142FWD-I\(W\)\(S\).pdf) |
| 1 | Reolink | Duo 2 PoE | slm-camera6 | Extérieur | [📄 Manuel](../hardware/e861e2.pdf) |
| 1 | Synology | TC500 | slm-camera7 | Garage | [📄 Manuel](../hardware/TC500_HIG_enu.pdf) |
| 2 | Reolink | Argus Solar (sur batterie et panneau solaire) | slm-camera8, slm-camera9 | Terrasse | — |
| 1 | Reolink | Video Doorbell PoE (D340P) | slm-portier | Entrée | — |
| 1 | Reolink | Chime | Carillon (sonnerie du portier) | Salon | — |
| 1 | Reolink | Home Hub Mini | slm-camhub1 (relais des caméras Argus) | Réseau | — |

---

## Infrastructure & NAS (7 appareils)

> 🔌 Ethernet (RJ45)

| Nb | Fabricant | Modèle | Nom | Description | Intégration |
|---|---|---|---|---|---|
| 1 | Orange | Livebox 7 | — | Box internet | 🔧 Marketplace — [Orange Livebox](https://github.com/cyr-ius/hass-livebox-component) |
| 1 | Nabu Casa | Home Assistant Yellow | — | Serveur Home Assistant | 🏠 Natif HA |
| 1 | Synology | DS916+ | slm-disk3 | Serveur NAS | 🏠 Natif HA — Synology DSM |
| 1 | Synology | DVA1622 | slm-disk4 | Serveur NAS + Surveillance Station | 🏠 Natif HA — Synology DSM |
| 1 | Ubiquiti | Cloud Gateway Fiber | — | Routeur | 🏠 Natif HA — UniFi Network |
| 1 | Ubiquiti | U7 Pro | — | Point d'accès WiFi | 🏠 Natif HA — UniFi Network |
| 1 | Ubiquiti | UNVR Instant | — | Enregistreur vidéo réseau | 🏠 Natif HA — [UniFi Protect](https://www.home-assistant.io/integrations/unifiprotect/) |

---

## Philips Hue — via Hue Bridge (31 appareils)

> 🏠 **Natif HA** — Intégration : **Philips Hue** — [Documentation](https://www.home-assistant.io/integrations/hue/)
> Les appareils communiquent en Zigbee avec le pont Hue Bridge (RJ45, Réseau). HA accède aux appareils via l'intégration Hue, pas directement en Zigbee.

### Contrôles (11 appareils)

| Nb | Modèle | Description | Localisation |
|---|---|---|---|
| 4 | Hue tap dial switch | Interrupteur 4 boutons + molette | Central Droit (Cuisine), Central Gauche (Cuisine), côté Entrée, Étage (Palier) |
| 7 | Hue Smart button | Bouton connecté | Bureau, Cellier (×2), Chambre, Palier, Suite parentale, WC Étage |

### Lumières (20 appareils)

> ℹ️ Les modèles et regroupements seront complétés ultérieurement.

| Nb | Fabricant | Modèle | Nom HA / Description | Localisation | Documentation |
|---|---|---|---|---|---|
| 1 | Signify | Hue Tento ambiance panel | Lumière du Bureau | Bureau | — |
| 1 | Signify | Hue Tento color panel | Lumière de la Chambre | Chambre | — |
| 1 | Signify | Hue Tento ambiance panel | Lumière de la Suite parentale | Suite parentale | — |
| 1 | Signify | Hue Aurelle Panel | Lumière du Séjour | Séjour | — |
| 4 | Signify | Hue ambiance candle | Lumière de la Cuisine 1 à 4 | Cuisine *(zone)* | — |
| 2 | Signify | Hue ambiance candle | Lumière du Palier 1, 2 | Palier *(zone)* | — |
| 1 | Signify | Hue ambiance lamp | Lumière du WC de l'Étage | WC Étage | — |
| 1 | Signify | Hue ambiance lamp | Lumière du Cellier | Cellier | — |
| 1 | Signify | Hue ambiance lamp | Lumière de l'Extérieur | Extérieur | — |
| 1 | Sunricher | On/Off | Lumière de l'Escalier | Escalier | [📄 Manuel](../hardware/SR-ZG9100A.pdf) |
| 1 | Sunricher | On/Off | Lumière du WC du RDC | WC RDC | [📄 Manuel](../hardware/SR-ZG9100A.pdf) |
| 1 | Sunricher | On/Off | Lumière du Dressing | Dressing | [📄 Manuel](../hardware/SR-ZG9100A.pdf) |
| 1 | Sunricher | On/Off | Lumière du Meuble de la Cuisine | Cuisine | [📄 Manuel](../hardware/SR-ZG9100A.pdf) |
| 1 | Sunricher | SR-ZG9101SAC-HP-V3 Dimmable | Lumière du Salon | Salon | [📄 Manuel](../hardware/SR-ZG9101SAC-HP-V3-Instruction.pdf) |
| 1 | NodOn | SIN-4-2-20 On/Off (2 sorties) | Lumière de l'Entrée (sortie 1), Lumière du Garage (sortie 2) | Entrée, Garage | [📄 Manuel](../hardware/SIN-4-2-20-FR.pdf) |
| 1 | NodOn | SIN-4-2-20 On/Off (2 sorties) | Lumière de la Terrasse (sortie 2) — sortie 1 vide | Terrasse | [📄 Manuel](../hardware/SIN-4-2-20-FR.pdf) |

---

## Présence — Aqara FP2 (3 appareils)

> 🏠 **Natif HA** — Intégration : **Appareil HomeKit** — [Documentation](https://www.home-assistant.io/integrations/homekit_controller/)
> Les capteurs FP2 sont appairés directement via le protocole HomeKit.

| Nb | Fabricant | Modèle | Description | Localisation | Documentation |
|---|---|---|---|---|---|
| 3 | Aqara | FP2 Presence Sensor | Capteur de présence radar mmWave | Bureau, Chambre, Suite parentale | [📄 Manuel](https://www.aqara.com/en/product/presence-sensor-fp2/) |

---

## Assistants vocaux (1 appareil)

> 🔧 **Marketplace** — Intégration : **Alexa Media Player** *(actuellement désactivée)*
> ☁️ Cloud

| Nb | Fabricant | Modèle | Localisation |
|---|---|---|---|
| 1 | Amazon | Echo Show | Cuisine |

---

## Sécurité & Détection (6 appareils)

### Sure Petcare (2 appareils)

> 🏠 **Natif HA** — Intégration : **Sure Petcare** — ☁️ Cloud

| Nb | Modèle | Description | Localisation | Connexion |
|---|---|---|---|---|
| 1 | SureFlap Hub | Hub passerelle | Entrée | 🔌 Ethernet (RJ45) → ☁️ Cloud |
| 1 | SureFlap Microchip Pet Door | Chatière connectée | Entrée | Protocole propriétaire → Hub |

### X-Sense (4 appareils)

> 🔧 **Marketplace Communauté** — Intégration : **xsense** — ☁️ Cloud

| Nb | Modèle | Description | Localisation | Connexion |
|---|---|---|---|---|
| 1 | SBS50 | Station de base alarme incendie/CO | Réseau | 📶 WiFi → ☁️ Cloud |
| 3 | SC07-MR | Détecteurs de fumée/CO | Séjour, Cellier, Étage | Protocole propriétaire → SBS50 |

---

## Autres appareils (21 appareils)

### Somfy io-homecontrol — KLF200 (8 appareils)

> 🏠 **Natif HA** — Intégration : **KLF200 (Velux)** — [Documentation](https://www.home-assistant.io/integrations/velux/)
> Passerelle KLF200 : 🔌 Ethernet (RJ45) → HA
> Appareils : protocole io-homecontrol (radio propriétaire Somfy/Velux)

| Nb | Modèle | Description | Localisation |
|---|---|---|---|
| 1 | Somfy KLF200 | Passerelle io-homecontrol | Armoire réseau |
| 3 | Somfy Volet io | Volet roulant motorisé | Chambre, Salle d'eau, Salle de bain |
| 3 | Velux INTEGRA / KIX 300 | Velux motorisé | Chambre, Salle d'eau, Salle de bain |
| 1 | Somfy Store io | Store extérieur (Pergola) | Terrasse |

---

### Somfy Protexial — Alarme (1 appareil)

> 🔧 **Marketplace Communauté** — Intégration : **Somfy Protexial** — [GitHub](https://github.com/AuroreVgn/somfy-protexial)
> 🔌 Ethernet (RJ45)

| Nb | Modèle | Description | Documentation |
|---|---|---|---|
| 1 | Somfy Protexial IO | Centrale d'alarme | [📄 Manuel](../hardware/Notice_Protexiom_2014.pdf) |

---

### GCE RFPlayer — RF 433/868 MHz (2 appareils)

> 🔧 **Marketplace Communauté** — Intégration : **RfPlayer** — [GitHub](https://github.com/gce-electronics/HA_RFPlayer)
> Contrôleur GCE RFPlayer : 🔌 USB
> Appareil Somfy RTS : protocole radio RTS 433 MHz

| Nb | Modèle | Description | Localisation | Documentation |
|---|---|---|---|---|
| 1 | GCE Electronics RFPlayer | Émetteur/récepteur RF 433/868 MHz | Armoire de brassage | [📄 Manuel](../hardware/rfplayer-guide-utilisation.pdf) |
| 1 | Somfy RTS 4 Portal | Porte de garage motorisée RTS | Garage | — |

---

### Oral-B — Brosse à dents (1 appareil)

> 🏠 **Natif HA** — Intégration : **Oral-B** — [Documentation](https://www.home-assistant.io/integrations/oral_b/)
> 🔵 Bluetooth

| Nb | Fabricant | Modèle | Localisation |
|---|---|---|---|
| 1 | Oral-B | IO Series 6/7 | Salle d'eau |

---

### Schneider Odace SFSP — via Remote HA (8 appareils)

> 🔵 Bluetooth
> Intégration personnelle : **Odace SFSP** — [GitHub slemeur91/odace_sfsp](https://github.com/slemeur91/odace_sfsp) sur l'instance HA secondaire
> Remontée dans cette instance via 🔧 **Marketplace** — **Remote Home-Assistant** — [GitHub](https://github.com/custom-components/remote_homeassistant)

| Nb | Modèle | Description | Localisation | Documentation |
|---|---|---|---|---|
| 2 | DCL | Armoire de toilette connectée | Salle de bain, Salle d'eau | [📄 Manuel](../hardware/notice_DCL.pdf) |
| 2 | DCL | Plafonnier connecté | Salle de bain, Salle d'eau | [📄 Manuel](../hardware/notice_DCL.pdf) |
| 2 | Switch | Interrupteur armoire de toilette | Salle de bain, Salle d'eau | [📄 Manuel](../hardware/GDE33208-0026Sept19.pdf) |
| 2 | Switch | Interrupteur plafonnier | Salle de bain, Salle d'eau | [📄 Manuel](../hardware/GDE33208-0026Sept19.pdf) |

---

### Micronova Agua IOT — Poêle Jolly Mec (1 appareil)

> 🔧 **Marketplace** — Intégration : **Micronova Agua IOT** — [GitHub](https://github.com/vincentwolsink/home_assistant_micronova_agua_iot)
> Module WiFi intégré au poêle à granulés Jolly Mec — connexion via cloud Micronova

| Nb | Fabricant | Modèle | Description | Localisation |
|---|---|---|---|---|
| 1 | Jolly Mec / Micronova | Agua IOT | Module WiFi poêle à granulés | Salon |
