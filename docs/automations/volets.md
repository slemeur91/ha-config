# Volets (2)

[← Retour README](../../README.md)

> ℹ️ Le pilotage des volets, des velux et du store de la pergola est désormais assuré par l'intégration **[CoverAutomatic](../marketplace.md)** (13 ouvrants, 10 façades). Les 12 automatisations par volet et velux, `Volets Ouvrir` et la suspension du volet de la Suite parentale ont été supprimées de Home Assistant. La catégorie contient l'automatisation qui sélectionne le scénario de l'intégration et `Gestion du Soleil`, qui calcule le mode soleil.

---

## `automation.gestion_du_soleil` — Gestion du Soleil
> [📄 Voir le YAML](../../automations/gestion_du_soleil.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Lever et coucher du soleil
- Température extérieure franchit un seuil (< 7°C ou > 23°C)
- Changement de l'indice UV ou de la condition météo journalière

**Fonctionnement :**
1. Envoie un mail d'information au lever et au coucher du soleil.
2. Recalcule en parallèle le compteur soleil (3 critères : température > 20°C, UV > 4, condition = Ensoleillé).
3. Active `input_boolean.volets_soleil` si le compteur atteint au moins 2 critères, le désactive sinon.
4. Positionne `input_select.volets_mode` selon la température : Hiver si < 7°C, Été si > 23°C.

**Entités principales :**
- `counter.compteur_soleil` : accumulation des critères soleil
- `input_boolean.volets_soleil` : activation du mode protection solaire
- `input_select.volets_mode` : mode Été / Hiver des volets

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `counter.compteur_soleil` | counter | Incrément 1 |
| `input_boolean.volets_soleil` | input_boolean | on/off |
| `input_select.volets_mode` | input_select | Été, Hiver |

---

## `automation.scenario_coverautomatic` — Scénario coverAutomatic
> [📄 Voir le YAML](../../automations/scenario_coverautomatic.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Changement de `input_select.volets_mode` (Eté / Hiver)
- Changement de `input_select.domicile`
- Changement d'état de `alarm_control_panel.alarme`
- Changement de `input_select.calendrier_action` (agenda Absent)
- Changement de `binary_sensor.maison_absence_longue` (plus de 250 km)

**Fonctionnement :**
Sélectionne le scénario de l'intégration Cover Automatic via `select.cuisine_volet_de_la_cuisine_auto_scenario`, par ordre de priorité :
1. Alarme armée en mode absent ET (domicile = Vacances OU agenda Absent OU plus de 250 km) → scénario `vacation` (volets fermés).
2. Sinon, volets en mode Eté → scénario `summer`.
3. Sinon, volets en mode Hiver → scénario `winter`.

**Remarque :** seul le sélecteur de scénario du volet de la cuisine est piloté ici ; au retour, le désarmement de l'alarme et le passage du domicile à Présent relancent l'évaluation et rétablissent le scénario saisonnier. Une simple sortie ne suffit pas pour passer en `vacation`. Cette automatisation est volontairement indépendante de `input_boolean.chauffage_horsgel`, qui est aussi actif l'été ou au-dessus de 22 °C. Le mode `restart` tient compte d'un armement de l'alarme et d'un changement du domicile rapprochés.

**Entités principales :**
- `input_select.volets_mode` : mode saisonnier des volets
- `input_select.domicile` : état du domicile
- `alarm_control_panel.alarme` : alarme Somfy Protexial
- `input_select.calendrier_action` : agenda Absent
- `binary_sensor.maison_absence_longue` : éloignement > 250 km
- `select.cuisine_volet_de_la_cuisine_auto_scenario` : scénario Cover Automatic
