# HiFi (3)

[← Retour README](../../README.md)

## 🎵 Réveil, coucher et musique — via Music Assistant

La musique d'ambiance, le réveil et le coucher passent par **Music Assistant** (add-on et intégration, voir [addons.md](../addons.md) et [marketplace.md](../marketplace.md)) Tout repose sur un **groupe unique**, `media_player.enceintes`, dont les membres changent selon le mode.

### Le groupe `media_player.enceintes`

- C'est un groupe Music Assistant à **membres dynamiques**. Au repos, il ne contient que le **Salon**.
- À chaque changement de mode, [`Gestion des enceintes`](#automationgestion_des_enceintes--gestion-des-enceintes) :
  1. arrête la lecture ;
  2. remet **toutes** les enceintes à leur volume par défaut (`input_number.volume_sonos_base`, avec Salon et Suite parentale +0,01 et Garage −0,04) et retire la sourdine ;
  3. compose le groupe : ajoute les enceintes voulues, attend 2 s, puis retire les autres ;
  4. lance la radio sur le groupe, avec une nouvelle tentative après 5 s.
- Les annonces vocales ([`script.notification_vocale`](../scripts.md#scriptnotification_vocale--notification-vocale)) visent aussi ce groupe : Music Assistant les joue de façon synchronisée par-dessus la musique, puis restaure volume et lecture (volume d'annonce 40 en mode COUCHE, 60 sinon).
- **Prérequis :** les enceintes ne doivent appartenir à aucun autre groupe Music Assistant, sinon leur retrait du groupe est redirigé vers cet autre groupe.

| Mode (`input_select.sonos_action`) | Enceintes du groupe | Radio | Temporisation |
|---|---|---|---|
| **ON** | Salon (+ Garage si l'écran du bureau est allumé, voir ci-dessous) | Voltage | — |
| **COUCHE** | Suite parentale + Salle d'eau | Voltage entre 4 h et 20 h 30, sinon Évasion FM | 90 min |
| **REVEIL** | Salon + Suite parentale + Salle d'eau | Voltage | 80 min en TéléTravail, 135 min sinon |
| **OFF** | Retour au Salon seul | Arrêt | — |

À la fin de la temporisation (`timer.sonos_timer`), le mode bascule sur l'action différée prévue (`input_select.sonos_delay_action`). COUCHE et REVEIL sont ignorés si l'iPhone n'est pas à la maison.

**Cas du Garage :** l'enceinte du Garage est elle aussi pilotée par Music Assistant (`media_player.garage_3`), mais elle ne peut pas être intégrée au groupe, probablement à cause de la couche Sonos. Elle reçoit donc la radio séparément, sans synchronisation avec les autres pièces. Elle est arrêtée à chaque changement de mode, sauf au réveil. En mode ON, elle est lancée en plus du groupe si l'écran du bureau est allumé (télétravail) ; `Gestion du poste de télétravail` la lance et l'arrête aussi au début et à la fin de la session de télétravail. Elle reçoit les annonces vocales, elles aussi via Music Assistant mais séparément du groupe, seulement si elle est en lecture.

**Retour au domicile :** les prises des enceintes coupées pendant l'absence sont rallumées par [`Gestion emplacement Sylvain Domicile/Absent`](presence.md). Elle attend que le Salon et la Suite parentale répondent côté Sonos (5 min au plus), puis recharge l'intégration Sonos de Music Assistant (`rest_command.ma_recharger_sonos`), qui peut sinon mettre des heures à retrouver les enceintes.

### Qui déclenche quoi

```
Agenda Local Agenda (réveil standard) ─────────────► script.gestion_du_reveil ──┐
Agenda WebDAV « Réveil » ──► Gestion d'un Réveil exceptionnel ──► (exceptionnel) ┤
                                                                                  ▼
Alarme (Nuit / désarmement) ──► Gestion de l'Alarme ──► presence_action        sonos_action = REVEIL
   └─► Gestion du Domicile en fonction de la Présence ──► sonos_action = COUCHE / ON     │
Boutons Hue, télécommande HiFi, input_button.sonos ──► sonos_action (manuel)            │
                                                                                         ▼
                                    Gestion des enceintes ──► groupe media_player.enceintes (Music Assistant)
```

- **Réveil standard** : un événement d'un sous-agenda Local Agenda appelle [`script.gestion_du_reveil`](../scripts.md#scriptgestion_du_reveil--gestion-du-réveil), qui passe `sonos_action` à REVEIL et envoie un mail. Rien ne se passe si l'alarme est armée en absence.
- **Réveil exceptionnel** : un événement « Réveil » dans l'agenda WebDAV déclenche [`Gestion d'un Réveil exceptionnel`](planification.md#automationgestion_d_un_reveil_exceptionnel--gestion-dun-réveil-exceptionnel). Elle appelle le même script avec `exceptionnel: true`, et le réveil standard du jour est alors neutralisé. Un événement « Pas de réveil » supprime le réveil du jour. [`Planification de l'Agenda`](planification.md#automationplanification_de_l_agenda--planification-de-lagenda) prépare ce cas chaque nuit en positionnant `input_boolean.reveil_exceptionnel`.
- **Coucher** : l'alarme armée en mode Nuit passe la présence à « Couché » ([`Gestion de l'Alarme`](alarme.md)). [`Gestion du Domicile en fonction de la Présence`](presence.md) lance alors les enceintes en mode COUCHE.
- **Lever / retour** : au désarmement de l'alarme, la présence passe à « Réveil » ou « Présent ». En mode Présent, `Gestion du Domicile en fonction de la Présence` repasse les enceintes en mode ON, sauf si un réveil musical est en cours.
- **Commandes manuelles** : les boutons Hue centraux, la télécommande HiFi et `input_button.sonos` changent aussi `sonos_action`.

---

## `automation.gestion_de_la_hifi` — Gestion de la HiFi
> [📄 Voir le YAML](../../automations/gestion_de_la_hifi.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Changement de `input_select.hifi_action` (ON / SOURCE / OFF)
- Appui sur `input_button.hifi`

**Fonctionnement :**
1. Action OFF → notification vocale, puis extinction en parallèle : télécommande TV Sony (si allumée), ampli Rotel (`script.allumer_eteindre_amplificateur_rotel`, action off), Apple TV (`media_player.turn_off` direct), Zappiti si allumé, alimentation de la Sync Box et bandeau Hue Play. Gestion SONOS selon contexte : alarme armée (absent) → SONOS OFF ; alarme désarmée entre 05:30 et 22:30 → SONOS ON. Enfin `input_select.hifi` passe à OFF.
2. Action ON → s'arrête sans rien faire avant 10:30 (et selon présence salon/bureau la nuit) ; sinon, si l'iPhone de Sylvain est au domicile, sélectionne la source BluRay et passe en SOURCE ; sinon attend 1 min et réessaie une fois.
3. Action SOURCE → notification vocale, puis en parallèle : SONOS OFF, allumage du Zappiti ou de slm-media4 selon la source, TV sur HDMI3, ampli Rotel (`script.allumer_eteindre_amplificateur_rotel`, action on), Apple TV (`media_player.turn_on` direct), lumière du salon à partir de 30 min avant le coucher du soleil, synchronisation des lumières de la Sync Box sur la sortie HDMI 4. Enfin `input_select.hifi` prend la valeur de la source.

**Remarque :** l'Apple TV est pilotée directement via `media_player.apple_tv_du_salon`, sans passer par `script.allumer_eteindre_apple_tv_salon`.

**Entités principales :**
- `input_select.hifi` : état courant de la HiFi
- `input_select.hifi_action` : commande entrante
- `input_select.hifi_source` : source active (Zappiti / BluRay / slm-media4)
- `remote.sony_kd_55a1`, `button.tv_hdmi3` : TV Sony
- `script.allumer_eteindre_amplificateur_rotel` : ampli Rotel
- `media_player.apple_tv_du_salon` : Apple TV
- `switch.sync_box_alimentation`, `switch.sync_box_synchronisation_des_lumieres`, `select.sync_box_sortie_hdmi`, `light.hue_play_gradient_lightstrip_1` : Sync Box et bandeau Hue
- `input_select.sonos` / `input_select.sonos_action` : coordination avec les SONOS

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_select.hifi` | input_select | Zappiti, BluRay, slm-media4, OFF |
| `input_select.hifi_action` | input_select | ON, SOURCE, OFF |
| `input_select.hifi_source` | input_select | Zappiti, BluRay, slm-media4 |
| `input_select.sonos` | input_select | ON, COUCHE, REVEIL, OFF |
| `input_select.sonos_action` | input_select | ON, COUCHE, REVEIL, OFF |
| `input_select.presence_salon` | input_select | Présent, Absent |
| `input_select.presence_bureau` | input_select | Présent, Absent |
| `input_select.calendrier` | input_select | Absent, TéléTravail, Travail, Repos |
| `input_button.hifi` | input_button | — |

---

## `automation.gestion_de_la_telecommande_hifi` — Télécommande HiFi (Z-Wave)
> [📄 Voir le YAML](../../automations/gestion_de_la_telecommande_hifi.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Changement d'état des capteurs de scène de la télécommande Z-Wave (boutons 1 à 4)

**Fonctionnement :**
1. Bouton 1 appui court (valeur 0) → sélectionne la source BluRay et déclenche la HiFi en mode SOURCE.
2. Bouton 2 appui court → lance les SONOS en mode ON.
3. Bouton 3 appui court → éteint la HiFi (action OFF).
4. Bouton 4 appui court → éteint les SONOS (action OFF).
(Les valeurs 1, 2, 3 de chaque bouton ne sont pas encore affectées.)

**Entités principales :**
- `sensor.telecommande_du_salon_nodeid_21_scene_state_scene_00*` : capteurs scène Z-Wave
- `input_select.hifi_action` / `input_select.sonos_action` : coordination AV

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_select.hifi_action` | input_select | ON, SOURCE, OFF |
| `input_select.hifi_source` | input_select | Zappiti, BluRay, slm-media4 |
| `input_select.sonos_action` | input_select | ON, COUCHE, REVEIL, OFF |

---

## `automation.gestion_des_enceintes` — Gestion des enceintes
> [📄 Voir le YAML](../../automations/gestion_des_enceintes.yaml)

**Statut :** En test | **Evolution :** Aucune

**Principe :** un seul groupe Music Assistant à membres dynamiques, `media_player.enceintes`, rempli selon le mode. Au repos, il ne contient que le Salon.

**Déclencheurs :**
- Changement de `input_select.sonos_action` (ON / OFF / COUCHE / REVEIL)
- Fin de `timer.sonos_timer` — id: Sonos_Timer
- Appui sur `input_button.sonos`

**Conditions (par branche) :**
- COUCHE et REVEIL sont ignorés si l'iPhone de Sylvain est absent (`not_home`). ON et OFF ne dépendent pas de l'iPhone.

**Fonctionnement :**
1. À chaque déclenchement, annule `timer.sonos_timer` s'il est actif.
2. Fin du timer → si l'état est COUCHE ou REVEIL, applique l'action différée : OFF après COUCHE, ON après REVEIL.
3. ON → Salon, Voltage ; Garage aussi sur Voltage si l'écran du bureau est allumé (télétravail).
4. OFF → arrêt, le groupe revient au Salon seul ; aucune radio n'est lancée.
5. COUCHE → Suite parentale + Salle d'eau, Voltage entre 4h et 20h30, sinon Évasion FM ; timer de 90 min.
6. REVEIL → Salon + Suite parentale + Salle d'eau, Voltage ; timer de 80 min (TéléTravail) ou 135 min. Si l'état est déjà REVEIL, seul le timer est relancé : l'arrêt, les volumes, le groupe et la radio ne sont pas modifiés.

**Déroulement commun :**
- Arrête la lecture, remet les enceintes à leur volume par défaut (base `input_number.volume_sonos_base` ; Garage -0.04 ; Salon et Suite parentale +0.01 ; Salle d'eau et Salle de bain = base) et désactive leur sourdine. REVEIL ne touche pas au Garage.
- Compose le groupe : ajout des enceintes voulues, pause de 2 s, puis retrait des autres.
- Pour ON, COUCHE et REVEIL, lance la radio sur le groupe, avec une nouvelle tentative après 5 s.

**Garage :** piloté par Music Assistant (`media_player.garage_3`), mais il ne peut pas être intégré au groupe, probablement à cause de la couche Sonos. Il reçoit donc la radio séparément, sans synchronisation avec les autres pièces. ON, OFF et COUCHE l'arrêtent ; REVEIL ne le touche pas.

**Prérequis :** les enceintes ne doivent appartenir à aucun autre groupe Music Assistant, sinon le retrait (`media_player.unjoin`) est redirigé vers cet autre groupe.

**Entités principales :**
- `media_player.enceintes` : groupe Music Assistant
- `media_player.salon_3`, `media_player.suite_parentale_3`, `media_player.salle_d_eau_3`, `media_player.salle_de_bain_3` : enceintes du groupe
- `media_player.garage_3` : Garage (hors groupe)
- `input_select.sonos_action` / `input_select.sonos` : action demandée et état courant
- `input_select.sonos_delay_action`, `timer.sonos_timer` : action différée
- `input_number.volume_sonos_base` : volume de base
- `input_select.calendrier` : durée du timer de réveil
- `switch.bureau_multiprise_du_bureau_4_moniteur` : écran du bureau (télétravail)
- `device_tracker.iphone_de_sylvain_le_meur` : présence pour COUCHE et REVEIL
