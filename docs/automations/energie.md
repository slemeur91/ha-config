# Énergie (4)

[← Retour README](../../README.md)

---

## `automation.gestion_des_statistiques_journalieres_de_gazpar_reecriture` — GAZPAR – Gestion des statistiques journalières (Réécriture)
> [📄 Voir le YAML](../../automations/gestion_des_statistiques_journalieres_de_gazpar_reecriture.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Changement de `sensor.gazpar_cheptainville_card` (nouvelles données reçues via gazpar2mqtt)

**Conditions :**
- Sensor non indisponible / inconnu (ni avant ni après le changement : évite le déclenchement au redémarrage de HA, avant le chargement de pyscript)

**Fonctionnement :**
1. Lance le script pyscript `gazpar_update` pour réécrire les dernières données de consommation gaz dans les statistiques long-terme de HA.

**Entités principales :**
- `sensor.gazpar_cheptainville_card` : données brutes GAZPAR
- `pyscript.gazpar_update` : réécriture des statistiques

**Entrées utilisées :** Aucune entrée helper.

---

## `automation.gestion_des_statistiques_journalieres_du_linky_reecriture` — LINKY – Gestion des statistiques journalières (Réécriture)
> [📄 Voir le YAML](../../automations/gestion_des_statistiques_journalieres_du_linky_reecriture.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Changement de `sensor.linky_22217944914302_consumption` (nouvelles données reçues)

**Conditions :**
- Sensor non indisponible / inconnu (ni avant ni après le changement : évite le déclenchement au redémarrage de HA, avant le chargement de pyscript)

**Fonctionnement :**
1. Lance le script pyscript `linky_update` pour réimporter quotidiennement les statistiques long terme de base_consumption / base_consumption_cost avec les vraies dates Enedis (correction du décalage J-1).

**Entités principales :**
- `sensor.linky_22217944914302_consumption` : données brutes Linky
- `pyscript.linky_update` : réécriture des statistiques

---

## `automation.notification_de_coupure_de_courant_edf` — Notification de coupure de courant EDF
> [📄 Voir le YAML](../../automations/notification_de_coupure_de_courant_edf.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Tension d'entrée AC de l'onduleur EcoFlow DELTA Max (`sensor.ecoflow_ac_in_volts`) passe sous 100V pendant 60s (coupure)
- Tension repasse au-dessus de 100V pendant 30s (rétablissement)

**Fonctionnement :**
1. Coupure confirmée (60s sous 100V) → active le verrou `input_boolean.coupure_edf_en_cours`, notifie le téléphone.
2. Rétablissement confirmé (30s au-dessus de 100V) ET verrou actif → désactive le verrou, notifie le téléphone.

**Note :** le verrou évite les fausses alertes "rétabli" lors des micro-coupures de communication de l'EcoFlow (reconnexion Bluetooth/cloud, ~5-10s) qui ne sont pas de vraies coupures secteur.

**Entités principales :**
- `sensor.ecoflow_ac_in_volts` : tension secteur mesurée par l'onduleur
- `input_boolean.coupure_edf_en_cours` : verrou anti-faux-positifs
- `script.notification_telephone` : notification push iPhone

---

## `automation.notification_des_alertes_de_defaut_des_onduleurs_ups` — Notification des Alertes de défaut des Onduleurs - UPS
> [📄 Voir le YAML](../../automations/notification_des_alertes_de_defaut_des_onduleurs_ups.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Changement d'état de `sensor.ups_code_d_etat` (onduleur réseau Ups, code d'état NUT ups.status) — id: ups_reseau
- Changement d'état de `sensor.eaton_usb_code_d_etat` (onduleur Eaton_Usb, code d'état NUT ups.status) — id: ups_eaton_usb

**Conditions (par branche) :**
- Le code d'état doit contenir au moins un flag hors OL/OB/CHRG/DISCHRG, donc un flag anormal : RB, LB, BYPASS, OFF, OVER, TRIM, BOOST, FSD, CAL.
- Les états `unavailable` / `unknown` sont ignorés pour les deux onduleurs (l'indisponibilité d'Eaton_Usb est traitée par `Correction de l'Onduleur`).

**Fonctionnement :**
1. Onduleur Ups (réseau) → si un flag anormal est présent, traduit chaque code en description lisible (RB = remplacement de la batterie nécessaire, LB = batterie faible, etc.) et notifie.
2. Onduleur Eaton_Usb (USB) → même logique.
3. Les deux branches utilisent `script.notification_ha` avec un `message_id` distinct par onduleur (`ups_reseau_defaut`, `eaton_usb_defaut`) : une nouvelle alerte remplace la précédente au lieu de s'empiler.
4. Un simple passage sur batterie (OB DISCHRG) ne notifie pas : la coupure secteur est couverte par `Notification de coupure de courant EDF`.

**Entités principales :**
- `sensor.ups_code_d_etat` : code d'état NUT de l'onduleur réseau Ups
- `sensor.eaton_usb_code_d_etat` : code d'état NUT de l'onduleur Eaton_Usb
- `script.notification_ha` : envoi des notifications
