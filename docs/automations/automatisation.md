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
1. Si le timer se termine → ferme la vanne d'arrosage, remet le sélecteur à "Inactif", envoie un mail de confirmation.
2. Si l'arrosage est activé → vérifie la pluviométrie (Netatmo) : s'arrête sans ouvrir la vanne si les précipitations en cours ou celles d'aujourd'hui dépassent 2 mm. Dans ce cas, le sélecteur est remis à "Inactif" et aucun mail n'est envoyé.
3. Sinon, ouvre la vanne, relance le timer, envoie un mail de déclenchement.

**Entités principales :**
- `input_select.arrosage` : commande de l'arrosage
- `valve.arrosage` : vanne d'arrosage
- `timer.arrosage_timer` : durée d'arrosage
- `sensor.netatmo_pluviometre_precipitation` (en cours) et `sensor.netatmo_pluviometre_precipitation_aujourd_hui` (cumul du jour) : contrôle anti-pluie
- `script.notification_mail` : mails de déclenchement et d'arrêt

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
1. Démarrage HA → attend 3 minutes (laisse le temps à HA de finir de démarrer).
2. Dans tous les cas → éteint `switch.livebox_w7_wifi` (y compris immédiatement si la Livebox l'a réactivé elle-même après un redémarrage/une coupure).

**Entités principales :**
- `switch.livebox_w7_wifi` : Wi-Fi de la Livebox W7 (redondant avec le Wi-Fi principal, non utilisé)

---

## `automation.gestion_du_poste_de_teletravail` — Gestion du poste de télétravail
> [📄 Voir le YAML](../../automations/gestion_du_poste_de_teletravail.yaml)

**Statut :** En test | **Evolution :** Aucune

**Déclencheurs :**
- Présence détectée dans le bureau par le FP2 — id: debut
- `sensor.prise_du_bureau_power` sous 10 W depuis 10 min (ordinateur éteint ou débranché, écran en veille) — id: fin
- Chaque jour à minuit — id: minuit

**Conditions (par branche) :**
- Début : `input_select.calendrier` = TéléTravail, session du jour non démarrée, entre 6h et 20h, prise de l'écran disponible (`on` ou `off`) et alarme désarmée.
- Fin : session en cours, écran allumé, et passage sous 10 W venant d'une vraie mesure (un retour d'état indisponible ou inconnu est ignoré, par exemple après un redémarrage de HA ou une coupure LocalTuya).
- Minuit : session en cours.

**Fonctionnement :**
1. Début → session à on, écran allumé. Si le Garage est disponible et ne joue pas déjà, règle son volume (base -0.04), retire la sourdine et lance la radio Voltage via Music Assistant (`library://radio/3`), avec une nouvelle tentative après 10 s. Si le Garage est indisponible, l'écran et la session démarrent quand même.
2. Fin → écran éteint, Garage arrêté s'il est en lecture, en pause ou en chargement. La session reste à on : pas de relance automatique le soir.
3. Minuit (garde-fou) → écran éteint s'il est allumé, Garage arrêté s'il est en lecture, en pause ou en chargement, puis session à off pour le lendemain.

**Entités principales :**
- `binary_sensor.presence_sensor_fp2_b226_presence_sensor_1` : présence dans le bureau
- `switch.bureau_multiprise_du_bureau_4_moniteur` : prise de l'écran
- `sensor.prise_du_bureau_power` : puissance utilisée pour détecter la fin de session
- `media_player.garage_3` : enceinte du Garage (Music Assistant)
- `input_boolean.session_de_teletravail` : session du jour
- `input_select.calendrier` : type de journée
- `input_number.volume_sonos_base` : volume de base
- `alarm_control_panel.alarme` : alarme (désarmée pour démarrer)
