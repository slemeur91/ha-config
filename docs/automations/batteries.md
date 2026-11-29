# Batteries (5)

[← Retour README](../../README.md)

---

## `automation.gestion_de_la_charge_batterie_de_l_ipad` — Gestion de la Charge Batterie de l'iPad
> [📄 Voir le YAML](../../automations/gestion_de_la_charge_batterie_de_l_ipad.yaml)

**Statut :** Finalisé | **Evolution :** Prise en compte du capteur batterie (en fonction de l'application kiosk) pour affiner le pilotage de la charge

**Déclencheurs :**
- Le 1er de chaque mois à 1h00 (déclencheur template, aucun déclenchement les autres jours) — id: monthly
- `sensor.ipad_battery_level` passe sous 20% — id: low

**Fonctionnement :**
1. Le 1er du mois à 1h00 → éteint la prise de l'iPad si elle est allumée, pour forcer un cycle de décharge/recharge mensuel.
2. Batterie < 20% → allume la prise de l'iPad si elle est éteinte.

**Entités principales :**
- `switch.adaptateur_ipad_left` : prise de l'iPad
- `sensor.ipad_battery_level` : niveau de batterie de l'iPad

---

## `automation.notification_appareils_en_batterie_faible` — Notification Batterie Faible
> [📄 Voir le YAML](../../automations/notification_appareils_en_batterie_faible.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Événement `battery_notes_battery_threshold` (batterie passée en dessous du seuil)
- Événement `battery_notes_battery_threshold` (batterie revenue au-dessus du seuil)

**Fonctionnement :**
1. Batterie faible → appelle le script Notification HA (`script.notification_ha`) avec le nom de l'appareil, le niveau de batterie et le type de pile nécessaire, en passant un message_id stable.
2. Batterie revenue à la normale → supprime automatiquement la notification persistante correspondante via `persistent_notification.dismiss` (même message_id).

**Entités principales :**
- Événement `battery_notes_battery_threshold` (intégration Battery Notes)
- `script.notification_ha` : création des notifications

**Entrées utilisées :** Aucune entrée helper.

---

## `automation.notification_appareils_en_batterie_faible_hebdomadaire` — Vérification Hebdomadaire Batteries
> [📄 Voir le YAML](../../automations/notification_appareils_en_batterie_faible_hebdomadaire.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Chaque vendredi à 19h00

**Fonctionnement :**
1. Lance le service `battery_notes.check_battery_low` pour forcer une vérification hebdomadaire de toutes les batteries et générer les notifications manquantes.

**Entités principales :**
- `battery_notes.check_battery_low` : service de vérification forcée

**Entrées utilisées :** Aucune entrée helper.

---

## `automation.notification_appareils_en_batterie_faible_mail_hebdomadaire` — Notification Mail Hebdomadaire Batteries
> [📄 Voir le YAML](../../automations/notification_appareils_en_batterie_faible_mail_hebdomadaire.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Chaque vendredi à 19h00

**Fonctionnement :**
1. Parcourt les capteurs de l'intégration Battery Notes et retient ceux dont l'attribut `battery_low` est vrai (nom de l'appareil, niveau, type et quantité de piles).
2. S'arrête sans rien envoyer si aucun appareil n'est en batterie faible.
3. Sinon, compose la liste et envoie un mail récapitulatif (type 'Batteries') via `script.notification_mail`.

**Entités principales :**
- Intégration `battery_notes` : source des niveaux de batterie
- `script.notification_mail` : envoi du mail récapitulatif

**Entrées utilisées :** Aucune entrée helper.

---

## `automation.notification_de_batterie_remplacee` — Batterie Remplacée
> [📄 Voir le YAML](../../automations/notification_de_batterie_remplacee.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Événement `battery_notes_battery_increased` (niveau de batterie en hausse significative)

**Fonctionnement :**
1. Envoie une notification HA (via `script.notification_ha`) suggérant de marquer la batterie comme remplacée dans Battery Notes.
2. Le texte s'adapte selon le type de batterie (rechargeable ou pile, via trigger.event.data.battery_type).
3. message_id stable (battery_increased-device_id-source_entity_id) pour éviter les notifications dupliquées si l'évènement se répète pour le même appareil.

**Entités principales :**
- Événement `battery_notes_battery_increased` (intégration Battery Notes)
- `script.notification_ha` : envoi de la notification
