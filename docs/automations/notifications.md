# Notifications (5)

[← Retour README](../../README.md)

---

## `automation.notification_de_l_horloge` — Notification de l'Horloge
> [📄 Voir le YAML](../../automations/notification_de_l_horloge.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Toutes les heures pile (time_pattern)

**Conditions :**
- Après 10h30 seulement (jusqu'à minuit exclu) : les annonces ont donc lieu de 11h à 23h

**Fonctionnement :**
1. Compose un message vocal adapté à l'heure : « Il est midi » à 12h, « Il est une heure » à 13h, « Il est vingt et une heure » à 21h ; sinon « Il est X heure ».
2. Lance `script.notification_vocale` avec le message.

**Remarque :** un message « Il est minuit » est prévu, mais il n'est jamais annoncé, car la condition « après 10h30 » bloque l'exécution à minuit.

**Entités principales :**
- `script.notification_vocale` : diffusion du message par Music Assistant (`media_player.enceintes`)

**Entrées utilisées :** Aucune entrée helper.

---

## `automation.notification_de_la_boite_aux_lettres` — Notification de la Boîte aux Lettres
> [📄 Voir le YAML](../../automations/notification_de_la_boite_aux_lettres.yaml)

**Statut :** En test | **Evolution :** Aucune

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
- Changement de température ou de luminosité dans l'armoire de brassage
- Changement de luminosité dans le grenier
- Changement d'état des détecteurs d'eau (SdB, Cuisine, Cellier)
- Changement d'état des serveurs réseau (slm-disk3, slm-disk4, ZappitiNAS depuis 5 min) et de la connexion Internet de la Livebox
- Début ou fin de brouillage RF (passage du capteur à `on` ou `off`)
- Changement d'état des détecteurs de fumée (Séjour, Cellier, Étage) — montée et descente

**Fonctionnement :**
1. Chaque déclencheur identifié par son ID compose un message d'alerte spécifique (début ou retour à la normale).
2. Un `input_boolean` garde-fou évite les doublons pour l'armoire, le grenier, les fuites d'eau, ZappitiNAS, le brouillage RF et la fumée. Il n'y en a pas pour slm-disk3, slm-disk4 et la Livebox : chaque changement reçu envoie un message.
3. En cas de fuite d'eau → ferme automatiquement la vanne d'arrivée d'eau ; lorsque plus aucun détecteur ne signale de fuite → rouvre la vanne.
4. Si un message a été composé → envoie simultanément : notification vocale, mail et SMS.

**Entités principales :**
- `valve.vanne_d_arrivee_d_eau_nodeid_25_switch` : coupure automatique eau
- `input_boolean.fuite_*`, `input_boolean.temperature_armoire`, `input_boolean.luminosite_armoire`, `input_boolean.luminosite_grenier`, `input_boolean.etat_zapittinas`, `input_boolean.brouillage_reseau`, `input_boolean.detection_fumee` : garde-fous anti-doublon
- `binary_sensor.*_water_alarm` / `binary_sensor.*_fumee` : capteurs d'alerte
- `binary_sensor.jamming_0_detector` : détection du brouillage RF
- `script.notification_vocale`, `script.notification_mail`, `script.notification_sms` : envoi des alertes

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
- Changement de `input_select.poubelles` (déclenché par le calendrier permanent)

**Conditions :**
- `input_select.domicile` différent de Vacances : en vacances, rien n'est envoyé et le sélecteur n'est pas remis à "Aucune"

**Fonctionnement :**
1. Selon l'option sélectionnée (Sortir/Rentrer Marron, Verte ou Jaune), compose le message vocal approprié.
2. Diffuse la notification vocale et envoie un SMS.
3. Remet automatiquement le sélecteur à "Aucune" après notification.

**Entités principales :**
- `input_select.poubelles` : sélecteur d'action poubelle piloté par l'agenda
- `input_select.domicile` : aucun rappel en mode Vacances
- `script.notification_vocale` / `script.notification_sms` : envoi du rappel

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
1. Si invités passe à on → désactive `automation.gestion_des_alertes` (Notification des Alertes) et `automation.notification_d_ouverture_ou_fermeture_des_fenetres`.
2. Si invités passe à off → réactive ces deux mêmes automatisations.

**Entités principales :**
- `input_boolean.invites` : déclencheur
- `automation.gestion_des_alertes`, `automation.notification_d_ouverture_ou_fermeture_des_fenetres` : cibles activées/désactivées
