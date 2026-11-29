# Planification (2)

[← Retour README](../../README.md)

---

## `automation.gestion_d_un_reveil_exceptionnel` — Gestion d'un Réveil exceptionnel
> [📄 Voir le YAML](../../automations/gestion_d_un_reveil_exceptionnel.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Rôle :** Lance un réveil à une heure exceptionnelle, définie par un événement intitulé exactement « Réveil » dans l'agenda WebDAV (`calendar.agenda`).

**Déclencheurs :**
- Début d'un événement de `calendar.agenda`

**Conditions :**
- Le titre de l'événement est exactement « Réveil »
- L'événement n'est pas « toute la journée » (sinon le réveil aurait lieu à minuit)

**Fonctionnement :**
1. Met `input_boolean.reveil_exceptionnel` à on, puis appelle « Gestion du Réveil » avec `exceptionnel: true`.
2. Le réveil standard du sous-agenda local est neutralisé par « Gestion du Réveil » car « Planification de l'Agenda » a mis `input_boolean.reveil_exceptionnel` à on (00:15, ou appui sur `input_button.planification_agenda` si l'événement est ajouté le jour même). Sans cet appui, le réveil standard est quand même ignoré s'il a lieu après le réveil exceptionnel.
3. Un événement « Pas de réveil » neutralise le réveil standard sans réveil de remplacement (géré par « Planification de l'Agenda »).

**Entités principales :**
- `calendar.agenda` : agenda WebDAV
- `script.gestion_du_reveil` : réveil musical
- `input_boolean.reveil_exceptionnel` : réveil standard remplacé aujourd'hui

---

## `automation.planification_de_l_agenda` — Planification de l'Agenda
> [📄 Voir le YAML](../../automations/planification_de_l_agenda.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Chaque jour à 00:15
- Changement de `input_boolean.alarme` — id: Désactivation Alarme
- Appui sur `input_button.planification_agenda`

**Fonctionnement :**
1. Si déclenché par l'alarme et que `input_select.calendrier_action` vaut Absent → `input_select.calendrier` passe à Absent si l'alarme est active, à Repos sinon.
2. Autres déclencheurs → interroge `calendar.agenda` pour la journée en heure locale (`today_at`, pour ne pas prendre un événement « toute la journée » du lendemain), extrait les résumés d'événements, puis :
   a. Type de journée (toujours calculé) :
      - TéléTravail → TéléTravail ;
      - jour non travaillé (`binary_sensor.workday_sensor` à off), ARTT ou Congé(s) → Repos ;
      - sinon → Travail.
      Active le sous-calendrier correspondant (`calendar.agenda_teletravail` / `_we_ferie_repos` / `_travail`), désactive les deux autres, met `chauffage_action` sur ce type, et `calendrier` / `calendrier_action` aussi si pas d'absence.
   b. Absence (mots-clés Absent / Vacance(s)) → active en plus `calendar.agenda_absent`, `calendrier_action` = Absent, `calendrier` = Absent si l'alarme est armée (absent), sinon Repos. Hors absence → désactive `calendar.agenda_absent`.
   c. Réveil exceptionnel (mots-clés Réveil / Pas de réveil) → `input_boolean.reveil_exceptionnel` à on, sinon off.
   d. Envoie un mail avec le mode retenu.

**Remarque :** lorsque `input_boolean.reveil_exceptionnel` est à on, le réveil standard du sous-agenda est ignoré ; « Gestion d'un Réveil exceptionnel » lance le réveil à l'heure de l'événement « Réveil ». Le HorsGel global est calculé par « Gestion du HorsGel ».

**Entités principales :**
- `calendar.agenda` : source de la planification journalière
- `input_select.calendrier` / `input_select.calendrier_action` / `input_select.chauffage_action` : modes actifs
- `binary_sensor.workday_sensor` : jour travaillé ou non

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_select.calendrier` | input_select | Absent, TéléTravail, Travail, Repos |
| `input_select.calendrier_action` | input_select | Absent, TéléTravail, Travail, Repos |
| `input_select.chauffage_action` | input_select | WE, TéléTravail, Travail, Absent, Repos |
| `input_boolean.chauffage_horsgel` | input_boolean | on/off |
| `input_boolean.alarme` | input_boolean | on/off |
| `input_button.planification_agenda` | input_button | — |
