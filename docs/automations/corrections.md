# Corrections (10)

[← Retour README](../../README.md)

---

## `automation.correction_de_l_onduleur` — Correction de l'Onduleur
> [📄 Voir le YAML](../../automations/correction_de_l_onduleur.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Démarrage de Home Assistant (`homeassistant start`) — id: Démarrage
- `sensor.eaton_usb_etat` reste `unavailable`/`unknown` pendant 2 minutes
- `sensor.eaton_usb_code_d_etat` reste `unavailable`/`unknown` pendant 2 minutes

**Fonctionnement :**
1. Si le déclencheur est le démarrage de HA, attend 4 minutes (le temps que l'intégration NUT tente de se reconnecter à l'onduleur).
2. Vérifie l'état de l'onduleur Eaton_Usb (`sensor.eaton_usb_etat` et `sensor.eaton_usb_code_d_etat`).
3. Si l'un des deux est `unavailable`/`unknown` (intégration NUT en défaut), redémarre l'app 'Network UPS Tools' (`a0d7b954_nut`).
4. Sinon, ne fait rien.

**Entités principales :**
- `sensor.eaton_usb_etat` : état de l'onduleur Eaton_Usb
- `sensor.eaton_usb_code_d_etat` : code d'état NUT de l'onduleur Eaton_Usb
- App `Network UPS Tools` (`a0d7b954_nut`) : redémarrée en cas de défaut

---

## `automation.correction_du_mi_air_purifier` — Correction du Mi Air Purifier
> [📄 Voir le YAML](../../automations/correction_du_mi_air_purifier.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- `fan.zhimi_m1_6186_air_purifier` reste indisponible pendant 30 secondes (le purificateur ne répond plus)

**Conditions :**
- Le purificateur est toujours indisponible au moment de l'exécution.

**Fonctionnement :**
1. Vérifie l'état de `switch.multiprise_du_salon_droite_2_purificateur` (Prise 2 - Purificateur).
2. Si elle est allumée : l'éteint, attend 1 minute, la rallume, réactive l'appareil dans Home Assistant (`homeassistant.enable_device`), puis attend encore 1 minute (temporisation qui, en mode `single`, bloque tout nouveau cycle pendant ce temps).
3. Si elle est déjà éteinte : ne fait rien.

**Entités principales :**
- `fan.zhimi_m1_6186_air_purifier` : signal de bon fonctionnement du purificateur
- `switch.multiprise_du_salon_droite_2_purificateur` : alimentation du purificateur (Prise 2 de la multiprise du salon droite)

---

## `automation.corrections_des_appareils_ecoflow` — Corrections EcoFlow
> [📄 Voir le YAML](../../automations/corrections_des_appareils_ecoflow.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- `sensor.powerstream_6231_status` ou `sensor.ecoflow_status` passe à "assume_offline"
- Lever du soleil

**Fonctionnement :**
1. Attend 5 secondes.
2. Si le PowerStream est offline ET que le soleil est levé → désactive puis réactive l'appareil dans Home Assistant (`homeassistant.disable_device` / `homeassistant.enable_device`, 15 secondes d'intervalle).
3. Si l'EcoFlow Delta Max est offline → désactive puis réactive l'appareil dans Home Assistant (`homeassistant.disable_device` / `homeassistant.enable_device`, 15 secondes d'intervalle).

**Entités principales :**
- `sensor.powerstream_6231_status` / `sensor.ecoflow_status` : état des appareils EcoFlow

**Entrées utilisées :** Aucune entrée helper.

---

## `automation.klf200_filet_de_securite_de_la_prise` — KLF200 - Filet de sécurité de la prise
> [📄 Voir le YAML](../../automations/klf200_filet_de_securite_de_la_prise.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Rôle :** garantit que la prise du KLF200 ne reste jamais éteinte, quelle qu'en soit la cause (coupure manuelle oubliée, échec de la remise sous tension dans `KLF200 - Surveillance et réparation graduée`, redémarrage de HA pendant une coupure). Totalement indépendante de l'automatisation de réparation : celle-ci ne coupe que 30 secondes, donc les deux n'entrent jamais en concurrence.

**Déclencheurs :**
- `switch.reseau_multiprise_de_l_informatique_2_klf_200` éteinte depuis 5 minutes — id: off_5min
- Démarrage de Home Assistant — id: start

**Fonctionnement :**
1. Démarrage HA → attend 5 minutes (le temps que la multiprise soit joignable).
2. Si la prise est éteinte → la rallume, attend 3 minutes, puis recharge l'intégration Velux.
3. Si elle est allumée → ne fait rien.

**Entités principales :**
- `switch.reseau_multiprise_de_l_informatique_2_klf_200` : alimentation de la passerelle KLF200
- Intégration Velux (entry_id `01K2GS1XM2TFEEMYCJBXSQQJHQ`)

---

## `automation.klf200_redemarrage_de_la_passerelle_a_l_arret_de_ha` — KLF200 - Redémarrage de la passerelle à l'arrêt de HA
> [📄 Voir le YAML](../../automations/klf200_redemarrage_de_la_passerelle_a_l_arret_de_ha.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Rôle :** prévention. Le KLF200 n'accepte qu'une ou deux connexions et ne libère pas toujours celle de Home Assistant quand celui-ci s'arrête ; il peut alors refuser la reconnexion au démarrage suivant. Redémarrer la passerelle au moment où HA s'arrête vise à la laisser propre pour le retour. Même principe que l'action `velux.reboot_gateway` de la documentation officielle, aujourd'hui remplacée par un bouton.

**Déclencheurs :**
- Arrêt de Home Assistant (`homeassistant shutdown`)

**Fonctionnement :**
1. Appuie sur `button.klf_200_gateway_redemarrer`.

**Limite :** à l'arrêt, HA ne laisse qu'environ 20 secondes aux automatisations. L'horodatage du bouton confirme que l'appui est envoyé, mais pas que la passerelle a réellement redémarré. Si le bouton est indisponible à l'arrêt, la passerelle n'est pas redémarrée.

**Entités principales :**
- `button.klf_200_gateway_redemarrer` : redémarrage logiciel de la passerelle

---

## `automation.klf200_surveillance_et_reparation_graduee` — KLF200 - Surveillance et réparation graduée
> [📄 Voir le YAML](../../automations/klf200_surveillance_et_reparation_graduee.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Principe :** détection patiente (5 min), réparation du plus doux au plus fort, nombre d'essais limité. Après une remise sous tension, la passerelle met environ 3 min à se reconnecter : couper la prise plus tôt entretiendrait des cycles de coupure. L'intégration ne réessaie pas seule après un rechargement raté, d'où les rechargements répétés.

**Déclencheurs :**
- Démarrage de Home Assistant — id: start
- Ping du KLF200 (`binary_sensor.192_168_52_67`) à off depuis 5 minutes — id: fault
- Un des 7 volets/Velux indisponible depuis 5 minutes — id: fault

**Défaut avéré :** ping perdu OU les 7 volets/Velux tous indisponibles. Ce test est refait avant chaque étape ; dès qu'il est faux, l'automatisation s'arrête.

**Fonctionnement :**
1. Démarrage HA → attend 5 minutes avant tout contrôle (en mode `single`, les signaux de défaut reçus pendant ce délai sont ignorés).
2. Étape 1, si le ping répond → recharge l'intégration Velux, attend 5 minutes.
3. Étape 2, jusqu'à 3 fois tant que le défaut persiste → coupe la prise 30 secondes, la rallume, attend 3 minutes, puis recharge l'intégration jusqu'à 3 fois à 3 minutes d'intervalle tant que le défaut persiste. Exemple après un démarrage : 1re coupure à 10 min, 2e à 22 min 30, 3e à 35 min, bilan à 47 min 30.
4. Bilan → si le défaut persiste : notification HA + téléphone et arrêt (pas de nouvel essai tant qu'un nouveau signal de défaut n'apparaît pas) ; sinon : notification HA de réparation réussie.

**Mode `single` (max_exceeded silencieux) :** un seul cycle à la fois, d'une durée maximale d'environ 50 minutes.

**Entités principales :**
- `switch.reseau_multiprise_de_l_informatique_2_klf_200` : alimentation de la passerelle KLF200
- `binary_sensor.192_168_52_67` : ping réseau du KLF200
- 7 `cover.*` (Velux/volets/pergola) : signal de bon fonctionnement de l'intégration
- Intégration Velux (entry_id `01K2GS1XM2TFEEMYCJBXSQQJHQ`)
- `script.notification_ha` / `script.notification_telephone` : bilan

---

## `automation.maintien_des_prises_et_appareils_allumes` — Maintien des Prises et Appareils allumés
> [📄 Voir le YAML](../../automations/maintien_des_prises_et_appareils_allumes.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Prises critiques éteintes depuis 30 secondes (réfrigérateur, multimédia, informatique, cellier)
- Changement d'état stable 30 secondes des prises routeur 4G et ZappitiNAS ; changement immédiat de la prise du ventilateur de l'informatique
- Changement d'état stable 30 secondes de la prise du purificateur (id: Purificateur) ou du ventilateur du salon (id: Ventilateur)
- Changement du device tracker ZappitiNAS

**Fonctionnement :**
1. Après 5 secondes de délai, vérifie en parallèle chaque appareil.
2. Rallume automatiquement tout switch critique qui serait éteint (protection coupures accidentelles).
3. Si ZappitiNAS ne répond plus depuis 2 min alors que le switch est allumé → force le Wake-on-LAN via `switch.zappitinas`.
4. Sur déclencheur Purificateur : active/désactive l'appareil purificateur (Mi Air) dans HA selon l'état de sa prise.
5. Sur déclencheur Ventilateur : active/désactive l'intégration du ventilateur (Dyson) selon l'état de sa prise.

**Entités principales :**
- `switch.prise_du_refrigerateur_switch` / `prise_du_multimedia_switch` / `prise_de_l_informatique` : prises critiques
- `switch.zappitinas` : Wake-on-LAN NAS
- `device_tracker.zappitinas_zappitinas` : supervision réseau NAS

**Entrées utilisées :** Aucune entrée helper.

---

## `automation.maj_auto_prises_ll_sl_zigbee2mqtt` — MAJ Auto Prises LL/SL (Zigbee2MQTT)
> [📄 Voir le YAML](../../automations/maj_auto_prises_ll_sl_zigbee2mqtt.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- `sensor.etat_lave_linge` en Veille depuis 30 s — id: LL veille
- `sensor.etat_seche_linge` en Veille depuis 30 s — id: SL veille
- Toutes les 5 minutes
- Déclenchement manuel par `Gestion emplacement Sylvain Domicile/Absent` au départ du domicile

**Fonctionnement :**
1. Force une relecture MQTT (équivalent du bouton 'MAJ' de l'interface Zigbee2MQTT) des 4 canaux de puissance (`power_1` à `power_4`) de la Multiprise de la Salle de bain et de la Multiprise du Séjour, en parallèle sur les deux multiprises.
2. Contourne le bug Zigbee2MQTT qui empêche parfois la puissance de redescendre à 0 W toute seule (ce qui fausse la détection de fin de cycle du lave-linge et du sèche-linge).

**Entités principales :**
- `sensor.etat_lave_linge` / `sensor.etat_seche_linge` : états des appareils
- Topics MQTT `zigbee2mqtt/Multiprise de la Salle de bain/get` et `zigbee2mqtt/Multiprise du Séjour/get`

---

## `automation.rechargement_de_l_integration_localtuya` — Rechargement de l'intégration LocalTuya
> [📄 Voir le YAML](../../automations/rechargement_de_l_integration_localtuya.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Démarrage de Home Assistant

**Fonctionnement :**
1. Attend 4 minutes après le démarrage de HA (laisse le temps au réseau/aux appareils Tuya locaux d'être joignables).
2. Recharge l'intégration LocalTuya (`localtuya.reload`).

**Entités principales :**
- Intégration LocalTuya

---

## `automation.rechargement_de_l_integration_netatmo` — Rechargement de l'intégration Netatmo
> [📄 Voir le YAML](../../automations/rechargement_de_l_integration_netatmo.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Démarrage de Home Assistant
- Vérification périodique toutes les 15 minutes

**Conditions :**
- Les 7 entités Connectivité (une par module Netatmo) sont toutes indisponibles

**Fonctionnement :**
1. Démarrage HA → attend 3 minutes (laisse le temps à l'intégration Netatmo de remonter son état).
2. Si les 7 entités Connectivité sont indisponibles → recharge l'intégration Netatmo puis envoie une notification persistante pour garder une trace de l'intervention.

**Entités principales :**
- `binary_sensor.netatmo_*_connectivite` (7 modules)
- Intégration Netatmo
