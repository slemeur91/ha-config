# Automatisation (4)

[← Retour README](../../README.md)

---

## `automation.gestion_de_l_activation_de_l_arrosage` — Gestion de l'activation de l'Arrosage
> [📄 Voir le YAML](../../automations/gestion_de_l_activation_de_l_arrosage.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- `input_select.arrosage` passe à "Actif"
- `timer.arrosage_timer` se termine

**Fonctionnement :**
1. Timer terminé → ferme la vanne, remet le sélecteur à "Inactif", envoie un mail de confirmation.
2. Activation → vérifie la pluviométrie (Netatmo) : arrête si précipitations > 2 mm aujourd'hui ou en cours.
3. Sinon, ouvre la vanne, lance le timer, envoie un mail de déclenchement.

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_select.arrosage` | input_select | Actif, Inactif |
| `timer.arrosage_timer` | timer | Durée configurée |

---

## `automation.gestion_de_l_activation_de_l_imprimante_canon_mf650c` — Gestion de l'Activation de l'Imprimante Canon MF650C
> [📄 Voir le YAML](../../automations/gestion_de_l_activation_de_l_imprimante_canon_mf650c.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- `device_tracker.slm_imp1_slm_imp1` passe à "home"
- `device_tracker.slm_imp1_slm_imp1` passe à "not_home"

**Fonctionnement :**
1. Imprimante détectée à la maison → active l'intégration Canon MF650C Series.
2. Imprimante absente → désactive l'intégration (évite les erreurs de connexion).

**Entités principales :**
- `device_tracker.slm_imp1_slm_imp1` : présence réseau de l'imprimante
- Intégration Canon MF650C Series

---

## `automation.gestion_de_la_livebox_w7_desactivation_du_wifi` — Gestion de la Livebox W7 : désactivation du WiFi
> [📄 Voir le YAML](../../automations/gestion_de_la_livebox_w7_desactivation_du_wifi.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Démarrage de Home Assistant
- `switch.livebox_w7_wifi` passe à "on"

**Fonctionnement :**
1. Démarrage HA → attend 3 minutes puis éteint le Wi-Fi.
2. Si la Livebox le réactive d'elle-même après un redémarrage/coupure → éteint immédiatement.

**Entités principales :**
- `switch.livebox_w7_wifi` : Wi-Fi de la Livebox W7 (redondant avec le Wi-Fi principal, non utilisé)

---

## `automation.gestion_du_poste_de_teletravail` — Gestion du poste de télétravail
> [📄 Voir le YAML](../../automations/gestion_du_poste_de_teletravail.yaml)

**Statut :** En test

**Remplace :** l'événement « Moniteur ON/OFF » (7h40–21h) de l'agenda TéléTravail, neutralisé.

- **Début** : première présence dans le bureau (FP2), en TéléTravail, entre 6h et 20h, si la session du jour n'a pas démarré → écran allumé, Garage sur le favori Sonos VOLTAGE (volume base -0.04), session = on.
- **Fin** : l'écran consomme moins de 10 W pendant 10 min (ordi éteint ou débranché, écran en veille), session en cours → écran coupé, Garage arrêté. La session reste à on : pas de relance automatique le soir.
- **Minuit** : garde-fou, si la session est on → écran coupé, Garage arrêté ; puis session = off pour le lendemain.

**Indisponibilité :** aucune opération si l'écran (LocalTuya) ou le Garage est indisponible ; la fin ignore un passage sous 10 W qui vient d'un état indisponible/inconnu (redémarrage HA, coupure LocalTuya).

**Entités :** `binary_sensor.presence_sensor_fp2_b226_presence_sensor_1`, `switch.bureau_multiprise_du_bureau_4_moniteur`, `sensor.prise_du_bureau_power`, `media_player.garage_3`, `input_boolean.session_de_teletravail`, `input_select.calendrier`, `input_number.volume_sonos_base`
