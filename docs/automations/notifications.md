# Notifications (5)

[← Retour README](../../README.md)

---

## `automation.notification_de_l_horloge` — Notification de l'Horloge
> [📄 Voir le YAML](../../automations/notification_de_l_horloge.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Toutes les heures (time_pattern)

**Conditions :** Après 10h30

**Fonctionnement :**
1. Compose le message vocal selon l'heure (midi, minuit, 1h, 21h, ou formule générique).
2. Lance `script.notification_vocale`.

**Entrées utilisées :** Aucune entrée helper.

---

## `automation.notification_de_la_boite_aux_lettres` — Notification de la Boîte aux Lettres
> [📄 Voir le YAML](../../automations/notification_de_la_boite_aux_lettres.yaml)

**Statut :** En test | **Evolution :** Correction du 11/10/2026 — l'envoi dépendait d'un test sur la variable `message_courrier`, jamais définie ; l'envoi est désormais fait directement dans chaque branche.

**Convention des capteurs :** les deux contacts sont à `on` au repos (fermé) et passent brièvement à `off` à l'ouverture.

**Déclencheurs :**
- Ouverture de la porte principale de la boîte aux lettres (`binary_sensor.porte_boite_aux_lettres` → off) — id: Porte, cas colis
- Ouverture de la trappe à lettres (`binary_sensor.trappe_boite_aux_lettres` → off) — id: Trappe, cas lettre

**Fonctionnement :**
1. Porte principale ouverte → envoie mail + SMS 'La boîte aux lettres a été ouverte : colis'.
2. Trappe à lettres ouverte, uniquement si la porte principale est fermée (`on`) → envoie mail + SMS 'La trappe de la boîte aux lettres a été ouverte : lettre'. Si la porte est ouverte au même moment (relevé du courrier), rien n'est envoyé pour la trappe.
3. Pas de notification vocale.

**Entités principales :**
- `binary_sensor.porte_boite_aux_lettres` : porte principale (colis)
- `binary_sensor.trappe_boite_aux_lettres` : trappe à lettres
- `script.notification_mail` / `script.notification_sms` : envoi des alertes

---

## `automation.gestion_des_alertes` — Notification des Alertes
> [📄 Voir le YAML](../../automations/notification_des_alertes.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Température/luminosité armoire de brassage et grenier
- Détecteurs d'eau (SdB, Cuisine, Cellier)
- Serveurs réseau (slm-disk3, slm-disk4, ZappitiNAS, Livebox)
- Brouillage RF (`binary_sensor.jamming_0_detector`)
- Détecteurs de fumée (Séjour, Cellier, Étage) — montée et descente

**Fonctionnement :**
1. Chaque alerte compose un message via un `input_boolean` garde-fou anti-doublon.
2. Fuite d'eau → ferme/ouvre automatiquement la vanne d'arrivée d'eau.
3. Si message → notifie via vocal + mail + SMS.

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_boolean.temperature_armoire` | input_boolean | Garde-fou alerte température |
| `input_boolean.luminosite_armoire` | input_boolean | Garde-fou alerte luminosité |
| `input_boolean.luminosite_grenier` | input_boolean | Garde-fou alerte grenier |
| `input_boolean.fuite_sdb` | input_boolean | Garde-fou fuite SdB |
| `input_boolean.fuite_cuisine` | input_boolean | Garde-fou fuite Cuisine |
| `input_boolean.fuite_cellier` | input_boolean | Garde-fou fuite Cellier |
| `input_boolean.brouillage_reseau` | input_boolean | Garde-fou brouillage RF |
| `input_boolean.etat_zapittinas` | input_boolean | État NAS ZappitiNAS |
| `input_boolean.detection_fumee` | input_boolean | Garde-fou détection de fumée |

---

## `automation.notification_des_poubelles` — Notification des Poubelles
> [📄 Voir le YAML](../../automations/notification_des_poubelles.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Changement de `input_select.poubelles` (déclenché par calendrier permanent)

**Fonctionnement :**
1. Compose le message selon l'option (Sortir/Rentrer Marron/Verte/Jaune).
2. Notification vocale + SMS.
3. Remet le sélecteur à "Aucune".

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_select.poubelles` | input_select | Sortir Marron, Rentrer Marron, Sortir Jaune, Rentrer Jaune, Sortir Verte, Rentrer Verte, Aucune |

---

## `automation.suspension_des_notifications_en_mode_invites` — Suspension des Notifications en Mode Invités
> [📄 Voir le YAML](../../automations/suspension_des_notifications_en_mode_invites.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- `input_boolean.invites` passe à "on"
- `input_boolean.invites` passe à "off"

**Fonctionnement :**
1. Invités actifs → désactive `automation.gestion_des_alertes` et `automation.notification_d_ouverture_ou_fermeture_des_fenetres`.
2. Fin mode invités → réactive ces deux automatisations.

**Entités principales :**
- `input_boolean.invites` : déclencheur mode invités
- `automation.gestion_des_alertes`, `automation.notification_d_ouverture_ou_fermeture_des_fenetres` : cibles
