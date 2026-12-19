# 🏠 Configuration Home Assistant

> Documentation de ma configuration Home Assistant, partagée pour aider la communauté.

## 📊 Vue d'ensemble

| Élément | Valeur |
|---|---|
| Version HA | 2026.x.x |
| Entités totales | 4 212 |
| Domaines (types d'entités) | 48 |
| Zones / Pièces | 23 |
| Appareils connectés | **211** |
| Automatisations | **69** |
| Scripts | **20** |
| Entrées (helpers) | **187** — [détail par catégorie](docs/entrees.md) |
| Applications | **18** |
| Intégrations Marketplace | **45** (43 configurées) |
| Cartes Lovelace Marketplace | **23** (17 utilisées) |
| Tableaux de bord | **3** (dont 1 en cours) |

---

### ⚙️ Configuration principale (3)

[Voir la documentation complète →](docs/configuration.md)

| Section | Détail |
|---|---|
| Débogage — Logger | Niveaux `debug` pour Somfy Protexial, Local Agenda, Apple TV, pyatv |
| Événements de log — System Log | `fire_event: true` requis pour l'automatisation de surveillance des erreurs |
| Personnalisation — Homeassistant | Packages + correction `state_class: total` sur 28 capteurs d'énergie |

---

### 🔌 Appareils par technologie (211)

| Technologie | Appareils | Mode | Détail |
|---|---|---|---|
| Z-Wave | **22** | ✅ Local | [→ Détail](docs/appareils/zwave.md) |
| Zigbee | **26** | ✅ Local | [→ Détail](docs/appareils/zigbee.md) |
| EnOcean | **4** | ✅ Local | [→ Détail](docs/appareils/enocean.md) |
| Intégrations (WiFi, Ethernet RJ45 & Autres) | **158** | ✅ Local + ☁️ Cloud | [→ Détail](docs/appareils/integrations.md) |
| Thread / Matter | **1** | ✅ Local | [→ Détail](docs/appareils/matter.md) |

---

## 🤖 Automations (69)

| Catégorie | Nb | Détail |
|---|---|---|
| Alarme | 3 | [→ Détail](docs/automations/alarme.md) |
| Automatisation | 4 | [→ Détail](docs/automations/automatisation.md) |
| Batteries | 5 | [→ Détail](docs/automations/batteries.md) |
| Caméras | 3 | [→ Détail](docs/automations/cameras.md) |
| Climat | 9 | [→ Détail](docs/automations/climat.md) |
| Corrections | 10 | [→ Détail](docs/automations/corrections.md) |
| Électroménager | 4 | [→ Détail](docs/automations/electromenager.md) |
| Énergie | 4 | [→ Détail](docs/automations/energie.md) |
| HiFi | 3 | [→ Détail](docs/automations/hifi.md) |
| Lumières | 8 | [→ Détail](docs/automations/lumieres.md) |
| Notifications | 5 | [→ Détail](docs/automations/notifications.md) |
| Planification | 2 | [→ Détail](docs/automations/planification.md) |
| Présence | 3 | [→ Détail](docs/automations/presence.md) |
| Surveillance HA | 4 | [→ Détail](docs/automations/surveillance_ha.md) |
| Volets | 2 | [→ Détail](docs/automations/volets.md) |

### Résumé des automations actives

<details>
<summary>Voir la liste complète (69) — triée par catégorie puis alphabétiquement</summary>

#### Alarme
| Alias | Entity ID | Résumé |
|---|---|---|
| Alarme Déclenchement | `automation.alarme_declenchement` | Snapshots et notifications en boucle lors d'un déclenchement |
| Alarme Sabotage | `automation.alarme_sabotage` | Notifications lors d'un sabotage du boîtier alarme |
| Gestion de l'Alarme | `automation.alarme` | Coordonne domicile, caméras et présence selon l'alarme |

#### Automatisation
| Alias | Entity ID | Résumé |
|---|---|---|
| Gestion de l'activation de l'Arrosage | `automation.gestion_de_l_activation_de_l_arrosage` | Ouvre/ferme la vanne selon le timer et la pluviométrie |
| Gestion de l'Activation de l'imprimante Canon MF650C | `automation.gestion_de_l_activation_de_l_imprimante_canon_mf650c` | Active/désactive l'intégration selon la présence réseau de l'imprimante |
| Gestion de la Livebox W7 : désactivation du WiFi | `automation.gestion_de_la_livebox_w7_desactivation_du_wifi` | Coupe le WiFi de la Livebox W7 au démarrage ou si réactivé |
| Gestion du poste de télétravail | `automation.gestion_du_poste_de_teletravail` | Allume l'écran et la radio du Garage en télétravail, les coupe en fin de session *(en test)* |

#### Batteries
| Alias | Entity ID | Résumé |
|---|---|---|
| Gestion de la charge batterie de l'iPad | `automation.gestion_de_la_charge_batterie_de_l_ipad` | Charge et cycle mensuel de décharge de la batterie |
| Notification appareils en batterie faible | `automation.notification_appareils_en_batterie_faible` | Notifications persistantes batterie faible/restaurée |
| Notification appareils en batterie faible - Hebdomadaire | `automation.notification_appareils_en_batterie_faible_hebdomadaire` | Vérification hebdomadaire batteries (vendredi 19h) |
| Notification appareils en batterie faible - Mail hebdomadaire | `automation.notification_appareils_en_batterie_faible_mail_hebdomadaire` | Mail récapitulatif batteries faibles |
| Notification de batterie remplacée | `automation.notification_de_batterie_remplacee` | Suggestion de marquer une batterie comme remplacée |

#### Caméras
| Alias | Entity ID | Résumé |
|---|---|---|
| Notification de slm-camera5 | `automation.notification_de_slm_camera5` | Snapshot et vidéo de slm-camera5 par mail sur détection de personne, en absence ou alarme armée |
| Notification de slm-camera6 | `automation.notification_de_slm_camera6` | Snapshot et vidéo de slm-camera6 par mail sur détection de personne, en absence ou alarme armée |
| Notification du Portier | `automation.notification_du_portier` | Notifie par snapshot mail lors d'un appui sonnette/présence portier |

#### Climat
| Alias | Entity ID | Résumé |
|---|---|---|
| Gestion de l'intégration Daikin selon le Contacteur de la Climatisation | `automation.gestion_de_l_integration_daikin_selon_le_contacteur_de_la_climatisation` | Désactive / réactive l'intégration Daikin selon l'alimentation des climatisations |
| Gestion de la Climatisation - Start en Boost / Stop | `automation.gestion_de_la_climatisation_start_en_boost_stop` | Lance ou arrête le mode boost sur les 4 climatisations en parallèle |
| Gestion de la Qualité de l'Air | `automation.gestion_de_la_qualite_de_l_air` | Active les purificateurs selon PM2.5/PM10/VOC/NO2 |
| Gestion du Chauffage de l'Etage | `automation.gestion_du_chauffage_de_l_etage` | Pilote les 5 thermostats Z-Wave de l'étage |
| Gestion du Chauffage du RDC | `automation.gestion_du_chauffage_du_rdc` | Pilote le chauffage du rez-de-chaussée |
| Gestion du HorsGel | `automation.gestion_du_horsgel` | Active ou lève le HorsGel selon l'absence, l'éloignement et la température extérieure |
| Gestion du Poêle et de la Climatisation | `automation.gestion_du_poele_et_de_la_climatisation` | Gère les flags poêle/clim et le contacteur selon l'alarme |
| Notification d'Ouverture ou Fermeture des fenêtres | `automation.notification_d_ouverture_ou_fermeture_des_fenetres` | Annonce vocale fermeture/ouverture selon températures intérieur/extérieur |
| Notification de capteur déporté du chauffage désactivé | `automation.notification_de_capteur_deporte_du_chauffage_desactive` | Notifie quand une sonde de chauffage de l'étage passe à Non Détecté |

#### Corrections
| Alias | Entity ID | Résumé |
|---|---|---|
| Correction de l'Onduleur | `automation.correction_de_l_onduleur` | Redémarre l'application NUT si l'onduleur est indisponible |
| Correction du Mi Air Purifier | `automation.correction_du_mi_air_purifier` | Cycle d'alimentation du purificateur si indisponible |
| Corrections des Appareils EcoFlow | `automation.corrections_des_appareils_ecoflow` | Désactive puis réactive les appareils EcoFlow hors ligne |
| KLF200 - Filet de sécurité de la prise | `automation.klf200_filet_de_securite_de_la_prise` | Rallume la prise du KLF200 si elle reste éteinte 5 mn, puis recharge l'intégration Velux |
| KLF200 - Redémarrage de la passerelle à l'arrêt de HA | `automation.klf200_redemarrage_de_la_passerelle_a_l_arret_de_ha` | Redémarre la passerelle KLF200 à l'arrêt de HA |
| KLF200 - Surveillance et réparation graduée | `automation.klf200_surveillance_et_reparation_graduee` | Détecte les défauts KLF200 et répare par étapes : rechargement de l'intégration, puis coupures de la prise suivies de rechargements |
| Maintien des Prises et Appareils allumés | `automation.maintien_des_prises_et_appareils_allumes` | Garde les prises critiques allumées et surveille les serveurs |
| MAJ Auto Prises LL/SL (Zigbee2MQTT) | `automation.maj_auto_prises_ll_sl_zigbee2mqtt` | Force la relecture de la puissance des multiprises lave-linge/sèche-linge (contournement Zigbee2MQTT) |
| Rechargement de l'intégration LocalTuya | `automation.rechargement_de_l_integration_localtuya` | Recharge LocalTuya 4 min après le démarrage de HA |
| Rechargement de l'intégration Netatmo | `automation.rechargement_de_l_integration_netatmo` | Recharge Netatmo si tous les modules sont indisponibles |

#### Électroménager
| Alias | Entity ID | Résumé |
|---|---|---|
| Gestion du Cycle du Lave Linge | `automation.gestion_du_cycle_du_lave_linge` | Suit début/fin de cycle et enregistre index d'énergie |
| Gestion du Cycle du Lave Vaisselle | `automation.gestion_du_cycle_du_lave_vaisselle` | Suit début/fin de cycle et enregistre index d'énergie |
| Gestion du Cycle du Sèche Linge | `automation.gestion_du_cycle_du_seche_linge` | Suit début/fin de cycle et enregistre index d'énergie |
| Notification de défaut du réfrigérateur | `automation.notification_de_defaut_du_refrigerateur` | Alerte si températures frigo/congélateur hors plage |

#### Énergie
| Alias | Entity ID | Résumé |
|---|---|---|
| GAZPAR – Gestion des statistiques journalières (Réécriture) | `automation.gestion_des_statistiques_journalieres_de_gazpar_reecriture` | Injecte les données gaz dans les statistiques HA |
| LINKY – Gestion des statistiques journalières (Réécriture) | `automation.gestion_des_statistiques_journalieres_du_linky_reecriture` | Réimporte les statistiques Linky avec les vraies dates Enedis |
| Notification de coupure de courant EDF | `automation.notification_de_coupure_de_courant_edf` | Notifie sur coupure/rétablissement secteur via onduleur EcoFlow |
| Notification des Alertes de défaut des Onduleurs - UPS | `automation.notification_des_alertes_de_defaut_des_onduleurs_ups` | Notifie les défauts des onduleurs réseau (Ups) et USB (Eaton) |

#### HiFi
| Alias | Entity ID | Résumé |
|---|---|---|
| Gestion de la HiFi | `automation.gestion_de_la_hifi` | Allume/éteint la chaîne HiFi et gère les sources |
| Gestion de la Télécommande HiFi | `automation.gestion_de_la_telecommande_hifi` | Associe les boutons Z-Wave de la télécommande à la HiFi/SONOS |
| Gestion des enceintes | `automation.gestion_des_enceintes` | Pilote le groupe Music Assistant des enceintes selon les modes ON/OFF/COUCHE/REVEIL *(en test)* |

#### Lumières
| Alias | Entity ID | Résumé |
|---|---|---|
| Gestion de la Lumière de l'Entrée | `automation.gestion_de_la_lumiere_de_l_entree` | Allume l'extérieur si sombre lors d'un appui sonnette/présence portier |
| Gestion de la lumière du Garage | `automation.gestion_de_la_lumiere_du_garage` | Allume la lumière à l'ouverture de la porte si sombre |
| Gestion de la Lumière du WC de l'Étage | `automation.gestion_de_la_lumiere_du_wc_de_l_etage` | Allume/éteint la lumière WC étage selon la présence |
| Gestion de la Lumière du WC du RDC | `automation.gestion_de_la_lumiere_du_wc_du_rdc` | Allume/éteint la lumière WC RDC selon la présence |
| Gestion du Bouton Hue Central Droit | `automation.gestion_du_bouton_hue_central_droit` | Appuis longs : contrôle HiFi et SONOS |
| Gestion du Bouton Hue Central Gauche | `automation.gestion_du_bouton_hue_central_gauche` | Appuis longs : contrôle HiFi et SONOS |
| Gestion du Bouton Hue de l'Entrée | `automation.gestion_du_bouton_hue_de_l_entree` | En cours d'affectation |
| Gestion du Bouton Hue de l'Etage | `automation.gestion_du_bouton_hue_de_l_etage` | En cours d'affectation |

#### Notifications
| Alias | Entity ID | Résumé |
|---|---|---|
| Notification de l'Horloge | `automation.notification_de_l_horloge` | Annonce vocale de l'heure, de 11h à 23h |
| Notification de la Boîte aux Lettres | `automation.notification_de_la_boite_aux_lettres` | Détecte dépôt courrier/colis via capteur P100 |
| Notification des Alertes | `automation.gestion_des_alertes` | Détecte et notifie fuites, fumées, serveurs, brouillage |
| Notification des Poubelles | `automation.notification_des_poubelles` | Rappels vocaux et SMS pour sortir/rentrer les poubelles |
| Suspension des Notifications en Mode Invités | `automation.suspension_des_notifications_en_mode_invites` | Désactive les alertes vocales et sonnettes en mode invités |

#### Planification
| Alias | Entity ID | Résumé |
|---|---|---|
| Gestion d'un Réveil exceptionnel | `automation.gestion_d_un_reveil_exceptionnel` | Lance le réveil à l'heure d'un événement « Réveil » de l'agenda WebDAV |
| Planification de l'Agenda | `automation.planification_de_l_agenda` | Positionne les modes calendrier/chauffage selon l'agenda |

#### Présence
| Alias | Entity ID | Résumé |
|---|---|---|
| Gestion de la Présence dans les Pièces | `automation.gestion_de_la_presence_dans_les_pieces` | Met à jour la présence par pièce via capteurs Aqara FP2 |
| Gestion du Domicile en fonction de la Présence | `automation.gestion_du_domicile_en_fonction_de_la_presence` | Actions selon la présence (Réveil/Arrivée/Couché/Extinction) |
| Gestion emplacement Sylvain Domicile/Absent | `automation.gestion_emplacement_sylvain_domicile_absent` | Adapte l'interrogation de l'alarme, coupe/rallume des prises selon la présence de l'iPhone et relance Sonos dans Music Assistant au retour |

#### Surveillance HA
| Alias | Entity ID | Résumé |
|---|---|---|
| Notification des Automatisations désactivées | `automation.notification_des_automatisations_desactivees` | Notifie chaque jour les automatisations désactivées |
| Notification des Automatisations et Scripts en Défaut | `automation.notification_des_automatisations_et_scripts_en_defaut` | Notifie en temps réel les erreurs d'exécution d'automatisations/scripts |
| Notification des Automatisations sans déclenchement récent | `automation.notification_des_automatisations_sans_declenchement_recent` | Notifie chaque jour les automatisations jamais/peu déclenchées |
| Rechargement des intégrations en défaut | `automation.rechargement_des_integrations_en_defaut` | Détecte et recharge les intégrations en erreur ou en panne silencieuse |

#### Volets
| Alias | Entity ID | Résumé |
|---|---|---|
| Gestion du Soleil | `automation.gestion_du_soleil` | Calcule le mode soleil et positionne les volets en Été/Hiver |
| Scénario coverAutomatic | `automation.scenario_coverautomatic` | Sélectionne le scénario CoverAutomatic (vacation / summer / winter) selon le domicile et le mode des volets |

> Le pilotage des volets, velux et store est assuré par l'intégration **CoverAutomatic** (voir [Volets](docs/automations/volets.md)).

</details>

---

## 📜 Scripts (20)

[Voir la documentation complète →](docs/scripts.md)

| Script | Rôle |
|---|---|
| `allumer_eteindre_amplificateur_rotel` | Allume/Éteint l'ampli ROTEL et sélectionne l'entrée vidéo |
| `delete_all_orphaned_entities` | Supprime les entités orphelines |
| `entrees_a_conserver` | Référence les entrées utilisées hors automatisations (ne fait rien) |
| `gestion_du_reveil` | Déclenchement réveil musical |
| `ios_alarme_activation_absent` | Arme l'alarme en mode absent (iOS) |
| `ios_alarme_desactivation` | Désarme l'alarme (iOS) |
| `ios_porte_du_garage` | Toggle porte garage (iOS) |
| `ios_serrure_de_l_entree_deverrouiller` | Déverrouille serrure entrée (iOS) |
| `ios_serrure_de_l_entree_verrouiller` | Verrouille serrure entrée (iOS) |
| `ios_serrure_du_garage_deverrouiller` | Déverrouille serrure garage (iOS) |
| `notification_ha` | Notification persistante Home Assistant |
| `notification_mail` | Envoi mail |
| `notification_sms` | Envoi Telegram |
| `notification_telephone` | Notification push iPhone |
| `notification_snapshot_de_slm_camera5` | Snapshot et vidéo de slm-camera5 par mail |
| `notification_snapshot_de_slm_camera6` | Snapshot et vidéo de slm-camera6 par mail |
| `notification_snapshot_du_portier` | Snapshot portier par mail |
| `notification_snapshot_des_cameras` | Captures 8 caméras par mail |
| `notification_vocale` | Annonce vocale TTS sur les enceintes |
| `reload_pyscript` | Recharge l'intégration pyscript |

---

## 📦 Applications (18)

[Voir la documentation complète →](docs/applications.md)

> 🏠 **Officiel HA** = dépôt officiel Home Assistant, aucune source supplémentaire à ajouter
> 📦 **Communauté** = dépôt tiers à ajouter manuellement dans les dépôts d'applications

| Application | Appareils / éléments | Rôle | GitHub | Source |
|---|---|---|---|---|
| EnOcean MQTT | 4 | Passerelle EnOcean | [ChristopheHD/HA_enoceanmqtt-addon](https://github.com/ChristopheHD/HA_enoceanmqtt-addon) | 📦 Communauté |
| File editor | — | Éditeur de fichiers | [home-assistant/app-configurator](https://github.com/home-assistant/app-configurator) | 🏠 Officiel HA |
| Gazpar2MQTT | 1 | Données GAZPAR vers MQTT | [ssenart/gazpar2mqtt](https://github.com/ssenart/gazpar2mqtt) | 📦 Communauté |
| Home Assistant MCP Server | — | Intégration IA via MCP | [homeassistant-ai/ha-mcp](https://github.com/homeassistant-ai/ha-mcp) | 📦 Communauté |
| Home-Assistant-Matter-Hub | — | Pont Matter vers Alexa/Apple/Google | [riddix/home-assistant-matter-hub](https://github.com/riddix/home-assistant-matter-hub) | 📦 Communauté |
| Homebridge | 1 | Support HomeKit | [homebridge/homebridge-hassio](https://github.com/homebridge/homebridge-hassio) | 📦 Communauté |
| Matter Server | 1 | Support Matter | [home-assistant/app-matter-server](https://github.com/home-assistant/app-matter-server) | 🏠 Officiel HA |
| Mosquitto broker | 58 | Broker MQTT | [home-assistant/app-mosquitto](https://github.com/home-assistant/app-mosquitto) | 🏠 Officiel HA |
| MQTT Explorer | — | Explorateur MQTT | [thomasloven/hassio-mqtt-explorer](https://github.com/thomasloven/hassio-mqtt-explorer) | 📦 Communauté |
| Music Assistant | 8 | Bibliothèque musicale et groupe d'enceintes (Sonos, TV, Apple TV) | [music-assistant/home-assistant-addon](https://github.com/music-assistant/home-assistant-addon) | 📦 Communauté |
| MyElectricalData | 1 | Données du compteur Linky (Enedis) vers MQTT | [MyElectricalData/myelectricaldata_import](https://github.com/MyElectricalData/myelectricaldata_import) | 📦 Communauté |
| Network UPS Tools | 2 | Supervision des onduleurs (NUT) | [hassio-addons/app-nut](https://github.com/hassio-addons/app-nut) | 📦 Communauté |
| OpenThread Border Router | — | Thread/Matter | [home-assistant/app-openthread-border-router](https://github.com/home-assistant/app-openthread-border-router) | 🏠 Officiel HA |
| Studio Code Server | — | VSCode intégré | [hassio-addons/app-vscode](https://github.com/hassio-addons/app-vscode) | 📦 Communauté |
| Terminal & SSH | — | Accès terminal | [home-assistant/app-ssh](https://github.com/home-assistant/app-ssh) | 🏠 Officiel HA |
| Z-Wave JS | — | Réseau Z-Wave *(désactivé — remplacé par Z-Wave JS UI)* | [home-assistant/app-zwave-js](https://github.com/home-assistant/app-zwave-js) | 🏠 Officiel HA |
| Z-Wave JS UI | 22 | Interface Z-Wave JS complète + publication MQTT | [hassio-addons/app-zwave-js-ui](https://github.com/hassio-addons/app-zwave-js-ui) | 📦 Communauté |
| Zigbee2MQTT | 26 | Réseau Zigbee | [zigbee2mqtt/hassio-zigbee2mqtt](https://github.com/zigbee2mqtt/hassio-zigbee2mqtt) | 📦 Communauté |

---

## 🛠️ Marketplace — Intégrations (45)

> Le **Marketplace** est le nouveau nom de HACS dans Home Assistant : il fait désormais partie de HA et n'apparaît plus comme une intégration installée.

[Voir la documentation complète →](docs/marketplace.md)

**45 intégrations installées, dont 43 configurées** (PDF Scrape et EcoFlow BLE sont téléchargées mais sans configuration). Alexa Media Player est configurée mais désactivée.

> 🔧 **Marketplace** = disponible dans le catalogue standard du Marketplace, sans dépôt personnalisé
> 🔧 **Marketplace Communauté** = dépôt tiers à ajouter manuellement dans les dépôts personnalisés du Marketplace
> ⚠️ **Dépôt perso** = dépôt GitHub personnel à ajouter manuellement dans le Marketplace

La colonne « Appareils / éléments » donne le nombre d'appareils ou, à défaut, d'éléments configurés (pièces, animaux, caves…). « — » = intégration désactivée ou non configurée.

| Intégration | Appareils / éléments | Rôle | GitHub | Source |
|---|---|---|---|---|
| Alexa Media Player | — | Contrôle des appareils Amazon Alexa *(configurée, désactivée)* | [alandtse/alexa_media_player](https://github.com/alandtse/alexa_media_player) | 🔧 Marketplace |
| Apparent Temperature | 4 | Température apparente de 4 pièces | [Limych/ha-apparent-temperature](https://github.com/Limych/ha-apparent-temperature) | 🔧 Marketplace |
| Atmo France | 1 | Qualité de l'air (Cheptainville) | [sebcaps/atmofrance](https://github.com/sebcaps/atmofrance) | 🔧 Marketplace |
| Battery Notes | 46 | Suivi des types et dates de remplacement de piles | [andrew-codechimp/HA-Battery-Notes](https://github.com/andrew-codechimp/HA-Battery-Notes) | 🔧 Marketplace |
| Cork Dork | 1 | Suivi de la cave à vin par lecture de codes-barres, avec plan des étagères | [ionflarelabs/ha-wine-cellar](https://github.com/ionflarelabs/ha-wine-cellar) | 🔧 Marketplace Communauté |
| CoverAutomatic | 13 | Pilotage automatique des volets, velux et store selon soleil, heure, température et scénario | [slemeur91/CoverAutomatic](https://github.com/slemeur91/CoverAutomatic) | ⚠️ Dépôt perso |
| DomoLink-Mistral IA | 1 | Diagnostic HA, agent Assist et analyse des journaux par Mistral AI | [SocrateMobile/DomoLink-Mistral](https://github.com/SocrateMobile/DomoLink-Mistral) | 🔧 Marketplace Communauté |
| Dyson Local | 2 | Intégration locale (sans cloud) des appareils Dyson | [libdyson-wg/ha-dyson](https://github.com/libdyson-wg/ha-dyson) | 🔧 Marketplace |
| Ecodevices RT2 | 1 | Mesure de consommation multi-circuits (GCE) | [pcourbin/ecodevices_rt2](https://github.com/pcourbin/ecodevices_rt2) | 🔧 Marketplace |
| EcoFlow BLE | — | Connexion locale en Bluetooth aux appareils EcoFlow *(installée, non configurée)* | [rabits/ha-ef-ble](https://github.com/rabits/ha-ef-ble) | 🔧 Marketplace |
| EcoFlow Cloud | 2 | Appareils EcoFlow (batterie DELTA Max, PowerStream) | [snell-evan-itt/hassio-ecoflow-cloud-US](https://github.com/snell-evan-itt/hassio-ecoflow-cloud-US) | 🔧 Marketplace |
| Frigate | 2 | Intégration du NVR Frigate (détection de personnes sur caméra) | [blakeblackshear/frigate-hass-integration](https://github.com/blakeblackshear/frigate-hass-integration) | 🔧 Marketplace |
| HAGHS | 1 | Score global de santé de l'instance Home Assistant | [HA-Pulse/home-assistant-global-health-score](https://github.com/HA-Pulse/home-assistant-global-health-score) | 🔧 Marketplace |
| Heating & Cooling Degree Days | 1 | Degrés-jours de chauffage et de climatisation (base 18 °C) | [alepee/hass-heating_cooling_degree_days](https://github.com/alepee/hass-heating_cooling_degree_days) | 🔧 Marketplace Communauté |
| Hestia Energy | 1 | Conseiller énergie : coûts en euros, veille de nuit et conseils d'économie, avec sa carte | [hestiaFB/hestia-energy-integration](https://github.com/hestiaFB/hestia-energy-integration) | 🔧 Marketplace Communauté |
| Hestia Weather | 1 | Météo enrichie : carte, ressenti, alertes, bulletin et tendances à partir des prévisions et de la station | [hestiaFB/hestia-weather-integration](https://github.com/hestiaFB/hestia-weather-integration) | 🔧 Marketplace Communauté |
| Hestia Comfort | 10 | Confort par pièce (9 pièces + logement), conseils d'aération et recommandations expliquées | [hestiaFB/hestia-comfort-integration](https://github.com/hestiaFB/hestia-comfort-integration) | 🔧 Marketplace Communauté |
| Home Architect | 1 | Éditeur de plan de la maison et tableau de bord associé | [SocrateMobile/home-architect](https://github.com/SocrateMobile/home-architect) | 🔧 Marketplace Communauté |
| Home Connect NG | 2 | Connexion locale aux appareils Home Connect (machine à café et four Siemens) | [renaudallard/homeassistant_homeconnect](https://github.com/renaudallard/homeassistant_homeconnect) | 🔧 Marketplace |
| Hue Sync Box | 1 | Synchronisation lumières Philips Hue avec l'HDMI (Hue Play HDMI Sync Box) | [mvdwetering/huesyncbox](https://github.com/mvdwetering/huesyncbox) | 🔧 Marketplace |
| Local Agenda | 5 | Calendriers locaux enrichis pour la planification domotique | [slemeur91/local_agenda](https://github.com/slemeur91/local_agenda) | ⚠️ Dépôt perso |
| LocalThings | 1 | Connexion locale au réfrigérateur Samsung, sans passer par le cloud SmartThings | [mbillow/localthings](https://github.com/mbillow/localthings) | 🔧 Marketplace |
| LocalTuya | 7 | Contrôle local (sans cloud) des appareils Tuya | [rospogrigio/localtuya](https://github.com/rospogrigio/localtuya) | 🔧 Marketplace |
| Micronova Agua IOT | 1 | Contrôle du poêle à granulés Jolly Mec via Agua IOT | [vincentwolsink/home_assistant_micronova_agua_iot](https://github.com/vincentwolsink/home_assistant_micronova_agua_iot) | 🔧 Marketplace |
| Millésime — Cave à Vin | 1 | Inventaire de la cave à vin | [Redsklns/ha-millesime](https://github.com/Redsklns/ha-millesime) | 🔧 Marketplace Communauté |
| My EcoWatt by RTE | 1 | Signaux de sobriété électrique RTE | [kamaradclimber/rte-ecowatt](https://github.com/kamaradclimber/rte-ecowatt) | 🔧 Marketplace |
| Orange Livebox | 1 | Supervision de la Livebox Orange | [cyr-ius/hass-livebox-component](https://github.com/cyr-ius/hass-livebox-component) | 🔧 Marketplace |
| Owlnest 3D Floorplan | 1 | Carte de plan interactif de la maison en 3D *(en test)* | [MestrieEsteban/ha-owlnest](https://github.com/MestrieEsteban/ha-owlnest) | 🔧 Marketplace Communauté |
| PDF Scrape | — | Création de capteurs à partir de fichiers PDF en ligne *(installée, non configurée)* | [iluvdata/pdf_scrape](https://github.com/iluvdata/pdf_scrape) | 🔧 Marketplace |
| Pet Manager | 3 | Carnet de santé et de vie des animaux : soins à venir, poids, événements | [Dujonkev/pet-manager-home-assistant](https://github.com/Dujonkev/pet-manager-home-assistant) | 🔧 Marketplace Communauté |
| Powercalc | 16 | Estimation de la consommation électrique des lumières | [bramstroker/homeassistant-powercalc](https://github.com/bramstroker/homeassistant-powercalc) | 🔧 Marketplace |
| pyscript | 3 | Scripts Python avancés dans HA (gazpar_energy, linky_energy, surveillance_station_recording) | [custom-components/pyscript](https://github.com/custom-components/pyscript) | 🔧 Marketplace |
| Remote Home-Assistant | 8 | Liaison entre deux instances Home Assistant | [custom-components/remote_homeassistant](https://github.com/custom-components/remote_homeassistant) | 🔧 Marketplace |
| Restart Guard | 1 | Avertit avant un redémarrage de HA si une automatisation planifiée est en cours ou imminente | [igraph100/ha-restart-guard](https://github.com/igraph100/ha-restart-guard) | 🔧 Marketplace Communauté |
| RfPlayer | 3 | Récepteur/émetteur RF 433/868 MHz (GCE RFPlayer) | [gce-electronics/HA_RFPlayer](https://github.com/gce-electronics/HA_RFPlayer) | 🔧 Marketplace Communauté |
| Somfy Protexial | 1 | Centrale d'alarme Somfy Protexial | [AuroreVgn/somfy-protexial](https://github.com/AuroreVgn/somfy-protexial) | 🔧 Marketplace Communauté |
| Spiritueux | 1 | Inventaire du bar : bouteilles, bouteilles ouvertes ou à finir, valeur | [gsabbe/ha-spiritueux](https://github.com/gsabbe/ha-spiritueux) | 🔧 Marketplace Communauté |
| Spook | 1 | Services supplémentaires et détection d'entités orphelines | [frenck/spook](https://github.com/frenck/spook) | 🔧 Marketplace |
| Streaming Top FR | 1 | Classement des films et séries des plateformes de streaming françaises | [PourLePlaisir-HA/Streaming-Top-FR](https://github.com/PourLePlaisir-HA/Streaming-Top-FR) | 🔧 Marketplace Communauté |
| Suivi Stock Pellet | 1 | Stock, consommation et achats de granulés de bois | [cyclope205/suivi-stock-pellet](https://github.com/cyclope205/suivi-stock-pellet) | 🔧 Marketplace Communauté |
| Vacances Scolaires | 1 | Calendrier des vacances scolaires françaises (zone C) | [Master13011/vacances-scolaire-HA](https://github.com/Master13011/vacances-scolaire-HA) | 🔧 Marketplace |
| Vigilance Météo France | 1 | Vigilance Météo-France par département (Essonne) avec carte Lovelace intégrée | [hacf-fr/meteo_france_vigilance](https://github.com/hacf-fr/meteo_france_vigilance) | 🔧 Marketplace Communauté |
| WashData | 3 | Détection des cycles de lavage par analyse de consommation électrique | [3dg1luk43/ha_washdata](https://github.com/3dg1luk43/ha_washdata) | 🔧 Marketplace |
| Xiaomi Miot | 2 | Appareils Xiaomi via protocole MIoT local | [al-one/hass-xiaomi-miot](https://github.com/al-one/hass-xiaomi-miot) | 🔧 Marketplace |
| xsense | 4 | Détecteurs de fumée/CO X-Sense (cloud) | [Wheemer/ha-xsense](https://github.com/Wheemer/ha-xsense) | 🔧 Marketplace Communauté |

### Cartes Lovelace Marketplace (23)

**23 cartes installées, dont 17 utilisées** dans les tableaux de bord. La colonne « Utilisation » donne le nombre de cartes posées ; `0` = installée mais utilisée nulle part.

| Carte | Utilisation | Rôle | GitHub | Source |
|---|---|---|---|---|
| apexcharts-card | 4 | Graphiques avancés (consommation énergie) | [RomRider/apexcharts-card](https://github.com/RomRider/apexcharts-card) | 🔧 Marketplace |
| Battery State Card | 1 | Tableau de bord des niveaux de batteries | [maxwroc/battery-state-card](https://github.com/maxwroc/battery-state-card) | 🔧 Marketplace |
| button-card | 3 | Bouton personnalisable (état animé des appareils de lavage) | [custom-cards/button-card](https://github.com/custom-cards/button-card) | 🔧 Marketplace |
| card-mod | 6 | CSS personnalisé sur n'importe quelle carte Lovelace | [thomasloven/lovelace-card-mod](https://github.com/thomasloven/lovelace-card-mod) | 🔧 Marketplace |
| Custom-ui | 0 | Templates et couleurs d'icônes personnalisés | [Mariusthvdb/custom-ui](https://github.com/Mariusthvdb/custom-ui) | 🔧 Marketplace |
| DIN Panel Card | 1 | Tableau électrique : vue réaliste des rails DIN et schéma unifilaire avec mesures en direct | [freddye83/din-panel-card](https://github.com/freddye83/din-panel-card) | 🔧 Marketplace |
| Decluttering Card | 0 | Templates réutilisables pour réduire la duplication dans les dashboards | [custom-cards/decluttering-card](https://github.com/custom-cards/decluttering-card) | 🔧 Marketplace |
| expander-card | 0 | Carte extensible/rétractable pour les dashboards | [MelleD/lovelace-expander-card](https://github.com/MelleD/lovelace-expander-card) | 🔧 Marketplace |
| GrDF Gazpar card | 2 | Affichage des données de consommation GAZPAR | [ssenart/lovelace-gazpar-card](https://github.com/ssenart/lovelace-gazpar-card) | 🔧 Marketplace Communauté |
| HA Appliance Card | 4 | Carte pour lave-linge, sèche-linge, lave-vaisselle et réfrigérateur | [ADNPolymerase/ha-appliance-card](https://github.com/ADNPolymerase/ha-appliance-card) | 🔧 Marketplace |
| HA Printer Card | 1 | Carte d'imprimante (état, niveaux de toner) | [ADNPolymerase/ha-printer-card](https://github.com/ADNPolymerase/ha-printer-card) | 🔧 Marketplace Communauté |
| HA Server Health Card | 1 | Surveillance du serveur : ressources, réseau, mises à jour, sauvegardes | [KroFR/ha-server-health-card](https://github.com/KroFR/ha-server-health-card) | 🔧 Marketplace |
| ha-floorplan | 0 | Plan interactif SVG avec états d'entités superposés | [ExperienceLovelace/ha-floorplan](https://github.com/ExperienceLovelace/ha-floorplan) | 🔧 Marketplace |
| Helios | 1 | Visualisation 2.5D de la maison et de la course du soleil | [ReikanYsora/Helios](https://github.com/ReikanYsora/Helios) | 🔧 Marketplace |
| Kiosk Mode | 0 | Masque l'en-tête/sidebar HA pour affichage kiosque | [NemesisRE/kiosk-mode](https://github.com/NemesisRE/kiosk-mode) | 🔧 Marketplace |
| Linky Content Card | 2 | Affichage de la consommation Linky (avec EcoWatt et Tempo) | [MyElectricalData/content-card-linky](https://github.com/MyElectricalData/content-card-linky) | 🔧 Marketplace Communauté |
| Mushroom | 15 | Cartes épurées (cycles des appareils de lavage) | [piitaya/lovelace-mushroom](https://github.com/piitaya/lovelace-mushroom) | 🔧 Marketplace |
| Pollenprognos Card | 1 | Prévisions des pollens et qualité de l'air (Atmo France) | [krissen/pollenprognos-card](https://github.com/krissen/pollenprognos-card) | 🔧 Marketplace |
| Somfy Protexial Card | 5 | Contrôle de l'alarme Somfy Protexial (capteurs, GSM) | [developpeurbox/somfy-protexial-card](https://github.com/developpeurbox/somfy-protexial-card) | 🔧 Marketplace Communauté |
| Stack In Card | 0 | Regroupe plusieurs cartes en une seule sans bordures | [custom-cards/stack-in-card](https://github.com/custom-cards/stack-in-card) | 🔧 Marketplace |
| Travel Time Card | 1 | Temps de trajet (durée, distance, itinéraire) — remplace Waze Travel Time Card | [ljmerza/travel-time-card](https://github.com/ljmerza/travel-time-card) | 🔧 Marketplace |
| WallPanel | 1 | Mode panneau mural et économiseur d'écran photo | [j-a-n/lovelace-wallpanel](https://github.com/j-a-n/lovelace-wallpanel) | 🔧 Marketplace |
| WashData Card | 3 | Affichage des cycles de lavage (lave-linge, lave-vaisselle, sèche-linge) | [technogrady/ha_washdata_card](https://github.com/technogrady/ha_washdata_card) | 🔧 Marketplace Communauté |

---

## 🖥️ Tableaux de bord (3)

[Voir la documentation complète →](docs/tableaux_de_bord.md)

| Tableau de bord | Vues | Rôle |
|---|---|---|
| Surveillance HA | 13 | Tableau de bord principal : volets, chauffage, alarme, énergie, eau chaude, tableau électrique, monitoring, batteries, machines, streaming, cave à vin, météo |
| iPad | 1 | Panneau mural pour la tablette (WallPanel) — 🚧 en cours |
| Carte | 1 | Carte des zones et des personnes |

---

## 🏗️ Architecture

```
Réseau Z-Wave    → Z-Wave JS UI (zwavejs2mqtt) → MQTT → HA
Réseau Zigbee    → Zigbee2MQTT               → MQTT → HA
EnOcean          → EnOcean MQTT              → MQTT → HA
GAZPAR           → Gazpar2MQTT               → MQTT → HA
Linky            → MyElectricalData          → MQTT → HA
WiFi / Ethernet  → Intégrations natives HA ou Marketplace (local ou cloud selon l'appareil)
```

---

## 📄 Licence

Cette configuration est partagée sous licence MIT. Libre à vous de l'adapter à votre installation.
