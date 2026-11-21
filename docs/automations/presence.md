# Présence (3)

[← Retour README](../../README.md)

---

## `automation.gestion_de_la_presence_dans_les_pieces` — Gestion de la Présence dans les Pièces
> [📄 Voir le YAML](../../automations/gestion_de_la_presence_dans_les_pieces.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Capteurs Aqara FP2 (Suite parentale, Bureau, Chambre) avec délai 5 min

**Fonctionnement :**
1. Présence ON → sélectionne "Présent" dans l'input_select de la pièce.
2. Présence OFF → sélectionne "Absent".

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_select.presence_suite_parentale` | input_select | Présent, Absent |
| `input_select.presence_bureau` | input_select | Présent, Absent |
| `input_select.presence_chambre` | input_select | Présent, Absent |

---

## `automation.gestion_du_domicile_en_fonction_de_la_presence` — Gestion du Domicile en fonction de la Présence
> [📄 Voir le YAML](../../automations/gestion_du_domicile_en_fonction_de_la_presence.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Changement de `input_select.presence_action` (Présent / Réveil / Arrivée / Extinction / Couché)

**Fonctionnement :**
1. Présent → lance les SONOS en mode ON (sauf s'ils sont en REVEIL), arrête la climatisation (`input_button.climatisation_stop`), éteint la prise de l'entrée, allume les prises habituelles (hotte, four, alimentation Apple, terrasse).
2. Réveil → déverrouille la serrure du garage, allume escalier/palier/cuisine/séjour s'il fait encore sombre (jusqu'à 30 min après le lever du soleil), allume les prises habituelles + purificateur + ventilateur + machine à café, éteint la prise de l'entrée, arrête la climatisation.
3. Arrivée → déverrouille la serrure du garage, allume l'entrée si période sombre, allume les prises purificateur + ventilateur, puis bascule en mode Présent.
4. Extinction / Couché → éteint la HiFi, verrouille les deux serrures, éteint les lumières et prises non essentielles (garage, bureau, Apple, terrasse, hotte, four, TV suite parentale) ; les lumières des pièces de vie ne sont éteintes que si l'alarme est armée (absent) ou si la pièce est notée Absent.
   - Alarme armée (absent) : éteint en plus les lumières de circulation et des salles d'eau, ouvre le store pergola s'il n'est pas complètement ouvert, coupe les prises purificateur/ventilateur si aucune purification n'est en cours.
   - Couché : allume les veilleuses (entrée, escalier, palier, suite parentale) avant 02:00 ou après le coucher du soleil, allume la prise de l'entrée, lance les SONOS en mode COUCHE puis remonte le volume suite parentale + salle d'eau après 10 s.

**Entités principales :**
- `input_select.presence_action` : commande entrante (alimentée par `Gestion de l'Alarme`)
- `lock.serrure_de_l_entree` / `lock.serrure_du_garage` : verrouillage automatique
- `input_select.sonos_action` / `input_select.hifi_action` : coordination AV
- `input_button.climatisation_stop` : arrêt de la climatisation
- `cover.store_pergola` : ouverture automatique en cas d'absence
- `switch.machine_a_cafe_100_automatique` : démarrage café au réveil

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_select.presence_action` | input_select | Présent, Couché, Réveil, Extinction, Arrivée |
| `input_select.sonos_action` | input_select | ON, COUCHE, REVEIL, OFF |
| `input_select.sonos` | input_select | ON, COUCHE, REVEIL, OFF |
| `input_select.hifi_action` | input_select | ON, SOURCE, OFF |
| `input_boolean.purification` | input_boolean | on/off |
| `input_boolean.alarme` | input_boolean | on/off |
| `input_button.volets_reactivation` | input_button | — |

---

## `automation.gestion_emplacement_sylvain_domicile_absent` — Gestion emplacement Sylvain Domicile/Absent
> [📄 Voir le YAML](../../automations/gestion_emplacement_sylvain_domicile_absent.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- L'iPhone de Sylvain entre dans la zone Domicile (immédiat) — id: Entrée
- L'iPhone de Sylvain a quitté la zone Domicile depuis 30 minutes — id: Sortie

**Fonctionnement :**
1. Entrée → ramène l'intervalle d'actualisation de l'alarme Somfy Protexial à 15 s et rallume les prises 2/3/4 de la multiprise du séjour ainsi que la prise de la Sonos Beam de la suite parentale.
2. Sortie → passe l'intervalle d'actualisation Somfy Protexial à 3600 s (allège les requêtes vers la centrale en cas d'absence), éteint ces mêmes prises, puis déclenche `MAJ Auto Prises LL/SL (Zigbee2MQTT)`.

**Entités principales :**
- `device_tracker.iphone_de_sylvain_le_meur` : localisation de Sylvain
- `number.reseau_somfy_protexial_intervalle_dactualisation` : fréquence d'interrogation de l'alarme
- `switch.multiprise_du_sejour_2` / `_3` / `_4`, `switch.suite_parentale_multiprise_de_la_suite_parentale_2_sonos_beam` : prises coupées en cas d'absence
- `automation.maj_auto_prises_ll_sl_zigbee2mqtt` : déclenchée au départ
