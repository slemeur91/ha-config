# Climat (9)

[← Retour README](../../README.md)

## 🔥 Principe du chauffage

La maison dispose de **trois moyens de chauffage** (et de rafraîchissement) :

| Appareil | Rôle | Pilotage par HA |
|---|---|---|
| **Chaudière à gaz Chappée Luna Platinium** | Chauffage principal (plancher chauffant au RDC, radiateurs à l'étage). Chaleur douce, mais forte inertie de chauffe | Automatique : consignes selon les modes de l'agenda (voir ci-dessous) |
| **Poêle mixte granulés / bois** (Jolly Mec) | Chauffage d'appoint, pour compenser l'inertie de la chaudière | Partiel : extinction automatique après une chauffe |
| **Climatisation réversible air-air** (Daikin, 4 unités) | Chauffage d'appoint ou rafraîchissement | Partiel : démarrage en boost / arrêt à la demande, arrêts programmés |

### Chaudière à gaz

La chaudière alimente deux circuits distincts.

| | Rez-de-chaussée | Étage |
|---|---|---|
| **Émetteurs** | Plancher chauffant (basse température) | Radiateurs (haute température) |
| **Régulation** | Module **EMO Life** | 5 têtes thermostatiques **Z-Wave** (Bureau, Chambre, Salle de bain, Salle d'eau, Suite parentale) |
| **Commande de la chaudière** | Par le module EMO Life | Contacteur **EnOcean** (`switch.switch_de_la_chaudiere_switch`) |
| **Pilotage depuis HA** | Thermostat `climate.cellier` : marche/arrêt et consigne de température uniquement | Consignes des 5 têtes thermostatiques et contacteur de la chaudière |
| **Automatisation** | [`Gestion du Chauffage du RDC`](#automationgestion_du_chauffage_du_rdc--chauffage-du-rdc) | [`Gestion du Chauffage de l'Etage`](#automationgestion_du_chauffage_de_l_etage--chauffage-de-létage) |

**Chaîne de commande du RDC :** le module EMO Life est relié à **Amazon Alexa**, qui ne sait piloter que la marche/arrêt et la température. Home Assistant atteint Alexa via l'add-on **Homebridge** et son plugin **[Homebridge Alexa Smart Home](https://github.com/joeyhage/homebridge-alexa-smarthome)** :

```
Home Assistant → Homebridge (plugin Alexa Smart Home) → Alexa → module EMO Life → chaudière (plancher chauffant)
```

**Chaîne de commande de l'étage :** chaque tête thermostatique Z-Wave régule son radiateur ; l'automatisation compare températures et consignes des 5 pièces et allume ou coupe la chaudière via le contacteur EnOcean.

```
Home Assistant → Z-Wave JS UI → 5 têtes thermostatiques
Home Assistant → EnOcean MQTT → contacteur EnOcean → chaudière (radiateurs)
```

### Poêle mixte granulés / bois

Le poêle sert de chauffe d'appoint. Laissé à lui-même après une chauffe, il passe en **Stand-by** au lieu de s'arrêter : l'automatisation [`Gestion du Poêle et de la Climatisation`](#automationgestion_du_poele_et_de_la_climatisation--poêle--climatisation) l'éteint (`climate.poele`) dès qu'il passe en Stand-by après une chauffe. L'allumage et la consigne restent manuels.

### Climatisation réversible air-air

Les 4 unités (Chambre, Suite parentale, Bureau, Séjour) se lancent ou s'arrêtent ensemble avec [`Gestion de la Climatisation - Start en Boost / Stop`](#automationgestion_de_la_climatisation_start_en_boost_stop--gestion-de-la-climatisation--start-en-boost--stop). Pour éviter qu'elles tournent en permanence, des arrêts sont programmés le matin et le soir : `Gestion du Domicile en fonction de la Présence` appuie sur `input_button.climatisation_stop` aux changements de mode de présence. `Gestion du Poêle et de la Climatisation` les éteint aussi quand l'alarme est armée en absence, puis coupe leur contacteur ; `Gestion de l'intégration Daikin selon le Contacteur de la Climatisation` désactive alors l'intégration Daikin pour éviter les erreurs de connexion.

### Planification et HorsGel

Deux automatisations déterminent **le mode de chauffage**, que les automatisations du RDC et de l'étage traduisent ensuite en consignes :

1. **[`Planification de l'Agenda`](../planification.md#automationplanification_de_l_agenda--planification-de-lagenda)** — chaque nuit à 00:15 (et à la désactivation de l'alarme ou sur appui de `input_button.planification_agenda`), elle lit l'agenda de la journée (`calendar.agenda`) et en déduit le **type de journée** :
   - TéléTravail → mode TéléTravail ;
   - jour non travaillé (`binary_sensor.workday_sensor`), ARTT ou congé → mode Repos ;
   - sinon → mode Travail.

   Elle active le sous-agenda **Local Agenda** correspondant (Travail, TéléTravail ou WE-Férié-Repos, dont les événements changent les modes de chauffage au fil de la journée) et positionne `input_select.chauffage_action` sur ce type. Un événement Absent / Vacances active en plus l'agenda Absent.

2. **[`Gestion du HorsGel`](#automationgestion_du_horsgel--gestion-du-horsgel)** — active le HorsGel global (`input_boolean.chauffage_horsgel`) si l'une de ces conditions est vraie, et le lève sinon :
   - période du 16 avril au 14 octobre avec les volets en mode Été ;
   - température extérieure supérieure à 22 °C ;
   - agenda Absent **et** alarme armée en absence ;
   - éloignement de plus de 250 km (`binary_sensor.maison_absence_longue`) **et** alarme armée en absence.

   Elle réagit aussi en cours de journée : changement d'état de l'alarme, de l'éloignement, de l'agenda ou passage de la température extérieure au-dessus / en dessous de 22 °C.

```
Agenda (calendar.agenda) ──► Planification de l'Agenda ──► chauffage_action + sous-agenda Local Agenda ──┐
Alarme / éloignement / météo ──► Gestion du HorsGel ──► chauffage_horsgel ────────────────────────────────┤
                                                                                                          ▼
                                                      Gestion du Chauffage du RDC / de l'Etage ──► consignes
```

### Limites actuelles et pistes

- Le poêle et la climatisation ne sont pas encore pilotés automatiquement : leur usage dépend du **ressenti**, pas seulement de la température des pièces.
- L'**hygrométrie** est probablement à prendre en compte pour approcher ce ressenti ; la méthode reste à définir.
- Le chauffage au gaz reste privilégié pour sa douceur ; son seul défaut est l'inertie de chauffe, que l'appoint (poêle ou climatisation) vient compenser.

### 🔧 Correctifs du plugin Homebridge Alexa Smart Home

Ces correctifs se font dans le **terminal de Homebridge** (interface Homebridge → Terminal). Ils modifient des fichiers installés avec le plugin : à refaire après chaque mise à jour du plugin.

> ✅ Les deux correctifs sont appliqués et vérifiés sur l'installation actuelle. Les procédures ci-dessous servent à les refaire après une mise à jour du plugin, ou à revenir en arrière (section **Pour annuler** de chaque correctif).

#### Correctif 1 — Connexion au compte Amazon (récupération du cookie)

Lors de la connexion au compte Amazon, le proxy de la bibliothèque `alexa-cookie2` renvoie les en-têtes `Content-Security-Policy` d'Amazon, ce qui peut bloquer la page de connexion et empêcher la récupération du cookie. Le correctif supprime ces en-têtes au tout début de la fonction `onProxyRes` du fichier `proxy.js` (vers la ligne 377), avant les `return` qui la font sortir plus tôt.

1. Appliquer la modification :

   ```bash
   f=/homebridge/node_modules/homebridge-alexa-smarthome/node_modules/alexa-cookie2/lib/proxy.js; cp "$f" "$f.orig" && sed -i '/^    function onProxyRes(proxyRes, req, res) {$/a\        delete proxyRes.headers["content-security-policy"]; delete proxyRes.headers["content-security-policy-report-only"];' "$f" && sed -n '376,380p' "$f"
   ```

   La commande sauvegarde d'abord le fichier en `proxy.js.orig`, puis ajoute une seule ligne. Résultat attendu :

   ```
       function onProxyRes(proxyRes, req, res) {
           delete proxyRes.headers["content-security-policy"]; delete proxyRes.headers["content-security-policy-report-only"];
           const url = req.originalUrl || req.url;
   ```

   > ⚠️ Ne lancer la commande qu'une fois : relancée, elle ajoute la ligne en double (sans danger, mais inutile).

2. Redémarrer Homebridge : bouton de redémarrage de l'interface Homebridge, ou dans HA **Paramètres → Apps → Homebridge → Redémarrer**.
3. Se reconnecter au compte Amazon en navigation privée (Firefox, Safari, ou Brave avec les Shields désactivés) sur `http://<IP_Homebridge>:9000/`. Utiliser bien `http` et l'adresse IP, pas le reverse proxy. Un message de succès du type « cookie successfully retrieved » s'affiche à la fin.
4. Vérifier que `climate.cellier` se met de nouveau à jour dans Home Assistant.

**Pour annuler :**

```bash
f=/homebridge/node_modules/homebridge-alexa-smarthome/node_modules/alexa-cookie2/lib/proxy.js; cp "$f.orig" "$f"
```

#### Correctif 2 — Consigne de température envoyée sous forme de texte

Dans `thermostat-accessory.js` (ligne 246), le plugin envoie la consigne simple (mode chauffage) à Alexa sous forme de texte (`newTemp.toString(10)`) au lieu d'un nombre. Le correctif ne modifie que cette ligne, comme la correction officielle. Les lignes 290 à 342, qui concernent le mode double consigne chaud/froid, ne servent pas pour la chaudière et restent inchangées.

1. Appliquer la modification :

   ```bash
   f=/homebridge/node_modules/homebridge-alexa-smarthome/dist/accessory/thermostat-accessory.js; cp "$f" "$f.orig" && sed -i '246s/value: newTemp\.toString(10),/value: newTemp,/' "$f" && sed -n '243,248p' "$f"
   ```

   La commande sauvegarde d'abord le fichier en `thermostat-accessory.js.orig`. La ligne 246 doit ensuite afficher `value: newTemp,`. Si elle contient encore `toString(10)`, la ligne n'est pas celle attendue (version du plugin différente) : ne pas aller plus loin.

2. Redémarrer Homebridge.
3. Tester depuis Home Assistant : régler une consigne sur `climate.cellier` (par exemple 20,5 °C) et vérifier qu'elle tient plus de 2 minutes.

**Pour annuler :**

```bash
f=/homebridge/node_modules/homebridge-alexa-smarthome/dist/accessory/thermostat-accessory.js; cp "$f.orig" "$f"
```

---

## `automation.gestion_de_l_integration_daikin_selon_le_contacteur_de_la_climatisation` — Gestion de l'intégration Daikin selon le Contacteur de la Climatisation
> [📄 Voir le YAML](../../automations/gestion_de_l_integration_daikin_selon_le_contacteur_de_la_climatisation.yaml)

**Déclencheurs :**
- `switch.contacteur_de_la_climatisation` passe à OFF
- `switch.contacteur_de_la_climatisation` passe à ON
- Démarrage de Home Assistant (resynchronisation)

**Fonctionnement :**
- Contacteur OFF → désactive toutes les entrées de l'intégration Daikin (les unités ne sont plus alimentées, évite les erreurs de connexion).
- Contacteur ON → réactive toutes les entrées de l'intégration Daikin.

**Entités principales :**
- `switch.contacteur_de_la_climatisation` : alimentation physique de la clim
- Intégration `daikin` (4 unités)

---

## `automation.gestion_de_la_climatisation_start_en_boost_stop` — Gestion de la Climatisation — Start en Boost / Stop
> [📄 Voir le YAML](../../automations/gestion_de_la_climatisation_start_en_boost_stop.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Appui sur `input_button.climatisation_boost_start`
- Appui sur `input_button.climatisation_stop`

**Fonctionnement :**
1. Boost : pour chacune des 4 clim (Chambre, Suite parentale, Bureau, Séjour), l'allume si éteinte puis (re)lance le préréglage "boost" (même si déjà en boost), en parallèle.
2. Stop : éteint chaque clim encore allumée parmi les 4, en parallèle.

**Entités principales :**
- `climate.climatisation_de_la_chambre`, `climate.climatisation_de_la_suite_parentale`, `climate.climatisation_du_bureau`, `climate.climatisation_du_sejour`
- `input_button.climatisation_boost_start`, `input_button.climatisation_stop`

---

## `automation.gestion_de_la_qualite_de_l_air` — Gestion de la Qualité de l'Air
> [📄 Voir le YAML](../../automations/gestion_de_la_qualite_de_l_air.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- Tout changement de valeur de l'un des 6 capteurs : PM2.5 (moniteur Xiaomi, purificateur Mi Air, Dyson Salon), PM10, VOC et NO2 du Dyson

**Correction du 11/10/2026 :** les déclencheurs étaient des `numeric_state` avec `above: 0`, qui ne s'activaient qu'au passage de 0 à une valeur positive (donc jamais pour le moniteur Xiaomi, le Mi Air et le VOC, qui ne retombent pas à 0). Les seuils sont désormais réévalués à chaque nouvelle mesure.

**Conséquence :** un purificateur allumé à la main alors que l'air est propre est éteint dès la mesure suivante.

**Fonctionnement :**
1. Si seuils de pollution dépassés (PM2.5 > 40, PM10 > 60, VOC > 6 ou NO2 > 6) → allume les purificateurs (Mi Air + Dyson Salon) s'ils sont éteints, active le flag purification.
2. Si tous les seuils sont en dessous des valeurs basses (PM2.5 < 35 — le moniteur Xiaomi étant aussi accepté s'il est indisponible —, PM10 < 45, VOC < 4, NO2 < 4) → éteint les purificateurs, coupe les prises du purificateur et du ventilateur si l'alarme est active et que la purification était en cours, désactive le flag purification.

**Entités principales :**
- `fan.zhimi_m1_6186_air_purifier` / `fan.salon` : purificateurs Mi Air et Dyson
- `input_boolean.purification` : flag état purification
- `sensor.salon_volatile_organic_compounds_index` / `sensor.salon_nitrogen_dioxide_index` : qualité air Dyson

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_boolean.purification` | input_boolean | on/off |

---

## `automation.gestion_du_chauffage_de_l_etage` — Chauffage de l'Étage
> [📄 Voir le YAML](../../automations/gestion_du_chauffage_de_l_etage.yaml)

**Statut :** Finalisé | **Evolution :** Simplification — la branche « chauffage_action = Absent → HorsGel » est retirée : l'absence est désormais gérée par le HorsGel global (« Gestion du HorsGel », distance > 250 km) et `chauffage_action` ne vaut plus Absent. Sans porte ni velux ouvert, horsgel_etage = false.

Précédente : Robustesse — la commande du switch chaudière est envoyée dès que son état n'est pas déjà celui voulu (« différent de on » / « différent de off ») au lieu d'exiger exactement off / on : un état `unknown` (après redémarrage de HA ou de la passerelle EnOcean) ne bloque plus la commande. Ajout d'un déclencheur au retour du switch chaudière (passage de `unavailable`/`unknown` à `on`/`off` stable 15 s) pour recalculer et renvoyer la commande perdue pendant une coupure de la passerelle EnOcean ou un redémarrage.
Antérieure : Correction — `binary_sensor.do_bureau` et `binary_sensor.do_suite_parental` (Somfy Protexial) ont un état principal (on/off) qui ne reflète pas fiablement l'ouverture réelle (il peut rester bloqué sur une valeur alors que l'attribut `Door open` bascule correctement entre `open`/`closed`, cas déjà observé sur `binary_sensor.do_suite_parental`). Leur vérification "porte ouverte" teste désormais l'attribut `Door open` plutôt que l'état principal du binary_sensor. Les 3 velux (`cover.velux_*`) n'ont pas cet attribut et gardent donc leur vérification d'état classique (`open`/`closed`).

**Déclencheurs :**
- Changement de `input_boolean.chauffage_horsgel`, `input_select.chauffage_mode_etage`, `input_select.chauffage_action`
- Fin de `timer.chauffage_timer_etage`
- Changement de température courante d'un des 5 thermostats Z-Wave de l'étage
- Changement d'état des velux ou des détecteurs de portes (avec délai 5 min)
- Retour du switch chaudière après indisponibilité (`unavailable`/`unknown` → `on`/`off` depuis 15 s)

**Fonctionnement :**
1. Calcule en parallèle la variable `horsgel_etage` (vrai si mode HorsGel global ou portes (attribut `Door open`)/velux ouverts) et ajuste les consignes de chaque pièce selon le mode (Confort / Réduit / TéléTravail).
2. Met à jour `input_boolean.chauffage_horsgel_etage` et envoie un mail si changement de mode.
3. Applique la consigne calculée à chacun des 5 thermostats Z-Wave (Bureau, Chambre, Suite parentale, SdE, SdB) ; si au moins un thermostat a été mis à jour, démarre le timer de vérification.
4. Calcule avec hystérésis si la chaudière doit chauffer (comparaison température courante vs consigne sur les 5 zones) et pilote le switch chaudière en conséquence.

**Entités principales :**
- `climate.chauffage_du_bureau/chambre/suite_parentale/salle_d_eau/salle_de_bain_nodeid_*` : thermostats Z-Wave
- `switch.switch_de_la_chaudiere_switch` : commande chaudière
- `timer.chauffage_timer_etage` : délai de vérification
- `counter.chauffage_compteur_etage` / `counter.chauffage_compteur_etage_action` : logique de décision
- `binary_sensor.do_bureau`, `binary_sensor.do_suite_parental` (attribut `Door open`) et `cover.velux_de_la_chambre/salle_de_bain/salle_d_eau` (état) : détecteurs d'ouverture

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_select.chauffage_mode_etage` | input_select | Confort, Réduit, HorsGel |
| `input_select.chauffage_action` | input_select | WE, TéléTravail, Travail, Absent, Repos |
| `input_boolean.chauffage_horsgel` | input_boolean | on/off |
| `input_boolean.chauffage_horsgel_etage` | input_boolean | on/off |
| `timer.chauffage_timer_etage` | timer | — |
| `counter.chauffage_compteur_etage` | counter | — |
| `counter.chauffage_compteur_etage_action` | counter | — |
| `input_number.chauffage_consigne_horsgel_etage` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_consigne_confort_etage` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_consigne_confort_chambre_etage` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_consigne_reduit_etage` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_consigne_reduit_chambre_etage` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_consigne_sdb_etage` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_bureau` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_chambre` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_suiteparentale` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_sdb` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_sde` | input_number | min:0, max:30, step:0.5, unit:°C |

---

## `automation.gestion_du_chauffage_du_rdc` — Chauffage du RDC
> [📄 Voir le YAML](../../automations/gestion_du_chauffage_du_rdc.yaml)

**Statut :** Finalisé | **Evolution :** Simplification — la branche « chauffage_action = Absent → HorsGel » est retirée : l'absence est désormais gérée par le HorsGel global (« Gestion du HorsGel », distance > 250 km) et `chauffage_action` ne vaut plus Absent. Sans porte ouverte, horsgel_rdc = false.

Précédente : Correction — les 4 détecteurs `binary_sensor.do_*` (Somfy Protexial) ont un état principal (on/off) qui ne reflète pas fiablement l'ouverture réelle (il peut rester bloqué sur une valeur alors que l'attribut `Door open` bascule correctement entre `open`/`closed`, cas déjà observé sur `binary_sensor.do_suite_parental`). La vérification "porte/fenêtre ouverte" teste désormais l'attribut `Door open` plutôt que l'état principal du binary_sensor.

**Déclencheurs :**
- Changement de `input_boolean.chauffage_horsgel`, `input_select.chauffage_mode_rdc`, `input_select.chauffage_action`
- Changement d'état des détecteurs de portes RDC (avec délai 5 min)

**Fonctionnement :**
1. Calcule `horsgel_rdc` selon le mode HorsGel global et l'état des portes (attribut `Door open`).
2. En parallèle, ajuste la consigne RDC selon le mode (Confort+ / Confort / Réduit).
3. Met à jour `input_boolean.chauffage_horsgel_rdc` et envoie un mail si changement de mode.
4. Applique la consigne au thermostat du cellier (représentant le RDC) en activant si nécessaire.

**Entités principales :**
- `climate.cellier` : thermostat RDC
- `input_number.chauffage_rdc` : consigne calculée
- `switch.contacteur_de_la_chaudiere` : contacteur chaudière RDC
- `binary_sensor.do_cuisine`, `binary_sensor.do_sejour`, `binary_sensor.do_salon`, `binary_sensor.do_porte_entree` (attribut `Door open`) : détecteurs de portes

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_select.chauffage_mode_rdc` | input_select | Confort+, Confort, Réduit, HorsGel |
| `input_select.chauffage_action` | input_select | WE, TéléTravail, Travail, Absent, Repos |
| `input_boolean.chauffage_horsgel` | input_boolean | on/off |
| `input_boolean.chauffage_horsgel_rdc` | input_boolean | on/off |
| `input_number.chauffage_consigne_horsgel_rdc` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_consigne_confort_rdc` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_consigne_confort_rdc_2` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_consigne_reduit_rdc` | input_number | min:0, max:30, step:0.5, unit:°C |
| `input_number.chauffage_rdc` | input_number | min:0, max:30, step:0.5, unit:°C |

---

## `automation.gestion_du_horsgel` — Gestion du HorsGel
> [📄 Voir le YAML](../../automations/gestion_du_horsgel.yaml)

**Statut :** Finalisé | **Evolution :** Ajout de déclencheurs sur la température extérieure (passage au-dessus / en dessous de 22 °C, sans délai) : la règle « > 22 °C » est désormais appliquée en cours de journée et plus seulement à 00:15.

Précédente : Règle d'absence : HorsGel si l'alarme est armée (absent) ET (agenda Absent OU éloignement > 250 km). Ajout du déclencheur `input_select.calendrier_action` (positionné par « Planification de l'Agenda » juste après 00:15).
Antérieure : Création — remplace le bloc HorsGel (retiré) de « Planification de l'Agenda », la condition d'absence « alarme armée absent ET calendrier Absent » est remplacée par « alarme armée absent ET éloignement de plus de 250 km ». Le positionnement de `input_select.domicile` n'est pas repris (déjà fait par « Gestion de l'Alarme »).

**Déclencheurs :**
- Chaque jour à 00:15
- Changement de `input_select.volets_mode` (Été / Hiver)
- Changement d'état de `alarm_control_panel.alarme`
- Changement de `binary_sensor.maison_absence_longue` (seuil 250 km, hystérésis 5 km, sur `sensor.maison_distance_avec_sylvain_le_meur` de l'intégration Proximity)
- Changement de `input_select.calendrier_action` (agenda Absent)
- `sensor.netatmo_exterieur_temperature` passe au-dessus ou en dessous de 22 °C

**Fonctionnement :**
HorsGel global (`input_boolean.chauffage_horsgel`) activé si l'une des conditions est vraie :
- période du 16 avril au 14 octobre ET `input_select.volets_mode` = Eté ;
- température extérieure > 22 °C ;
- `input_select.calendrier_action` = Absent ET alarme armée (absent) ;
- `binary_sensor.maison_absence_longue` actif (plus de 250 km) ET alarme armée (absent).
Désactivé sinon. Les automatisations « Gestion du Chauffage du RDC / de l'Etage » réagissent au changement et appliquent la consigne du mode en cours.

**Entités principales :**
- `input_boolean.chauffage_horsgel` : HorsGel global
- `binary_sensor.maison_absence_longue` : éloignement > 250 km
- `input_select.calendrier_action` : agenda Absent
- `alarm_control_panel.alarme` : alarme Somfy Protexial
- `sensor.netatmo_exterieur_temperature` : température extérieure
- `input_select.volets_mode` : saison Été / Hiver

---

## `automation.gestion_du_poele_et_de_la_climatisation` — Poêle & Climatisation
> [📄 Voir le YAML](../../automations/gestion_du_poele_et_de_la_climatisation.yaml)

**Statut :** Finalisé | **Evolution :** Aucune

**Déclencheurs :**
- `sensor.poele_status` stable depuis 30 min (tout état)
- `sensor.poele_status` passe à OFF (immédiat)
- `sensor.poele_smoke_temperature` passe sous 78°C
- Changement d'état d'une des 4 climatisations, stable depuis 5 min
- Changement de `input_boolean.alarme`

**Fonctionnement :**
1. Gère le flag `input_boolean.poele` : l'active quand le poêle passe en Ignition ; une fois actif, éteint `climate.poele` si le poêle est en Stand-by et pas encore éteint, puis désactive le flag quand le status vaut OFF.
2. Gère le flag `input_boolean.climatisation` : active si une climatisation tourne, désactive si toutes sont éteintes.
3. Si le flag climatisation est actif, qu'une climatisation tourne encore et que l'alarme est armée (absent) → éteint les climatisations une par une.
4. Si alarme désarmée → rallume le contacteur de la climatisation.
5. Si tout est éteint (poêle OFF + clim OFF + alarme armed_away) → coupe le contacteur de la climatisation.

**Entités principales :**
- `sensor.poele_status` : état du poêle à granulés
- `climate.climatisation_*` : 4 unités de climatisation
- `switch.contacteur_de_la_climatisation` : alimentation physique de la clim
- `input_boolean.poele` / `input_boolean.climatisation` : flags d'état

**Entrées utilisées :**

| Entrée | Type | Config |
|---|---|---|
| `input_boolean.poele` | input_boolean | on/off |
| `input_boolean.climatisation` | input_boolean | on/off |
| `input_boolean.alarme` | input_boolean | on/off |

---

## `automation.notification_d_ouverture_ou_fermeture_des_fenetres` — Notification d'Ouverture ou Fermeture des fenêtres
> [📄 Voir le YAML](../../automations/notification_d_ouverture_ou_fermeture_des_fenetres.yaml)

**Statut :** Finalisé | **Evolution :** Correction — les détecteurs `binary_sensor.do_*` (Somfy Protexial) ont un état principal (on/off) qui ne reflète pas fiablement l'ouverture réelle de la fenêtre (il peut rester bloqué sur "on" alors que l'attribut `Door open` bascule correctement entre `open`/`closed` en continu, cas observé sur `binary_sensor.do_suite_parental`). Toutes les vérifications d'ouverture/fermeture testent désormais l'attribut `Door open` plutôt que l'état principal du binary_sensor.

**Déclencheurs :**
- Changement des températures intérieures/extérieure, de la prévision Météo-France, des consignes CoverAutomatic (froide/chaude A et B), de la consigne de pluie, du mode été/hiver, ou des indicateurs de pluie (prévision + pluviomètre)
- Changement de `input_select.domicile`

**Conditions :**
- `input_select.domicile` = "Présent"

**Fonctionnement :**
1. Calcule pour chaque pièce (Bureau, Suite parentale, Cellier, Rez de chaussée = Cuisine+Salon+Séjour) si une annonce de fermeture ou d'ouverture de fenêtre est justifiée : détection d'ouverture via l'attribut `Door open` (`open`/`closed`) des `binary_sensor.do_*`, comparaison intérieur/extérieur avec hystérésis à deux seuils et mémoire de la dernière annonce ; pour l'ouverture, ajoute une garde anti-pluie (prévision + pas de pluie actuelle) et vérifie que le volet correspondant n'est pas fermé.
2. Regroupe les pièces concernées en deux annonces vocales au maximum par déclenchement (une pour les fermetures, une pour les ouvertures), avec accord singulier/pluriel automatique (ex : "C'est le moment de fermer les fenêtres du Bureau, de la Suite parentale et du Rez de chaussée").
3. Anti-répétition : chaque sens (fermer/ouvrir) est bloqué par pièce si la même annonce a déjà été faite il y a moins de 15 minutes (horodatage par pièce et par sens dans des helpers `input_datetime` dédiés, mis à jour uniquement pour les pièces citées).
4. Choix assumé : l'annonce de fermeture est toujours prononcée, quel que soit `input_boolean.annonces_volets` (protection contre la chaleur ou le froid), alors que l'annonce d'ouverture n'est prononcée que si `input_boolean.annonces_volets` est à on. Dans les deux cas l'horodatage anti-répétition est mis à jour.

**Entités principales :**
- `input_boolean.annonces_volets` : autorise l'annonce d'ouverture
- `sensor.netatmo_*_temperature`, `sensor.detecteur_du_cellier_nodeid_29_temperature_air` : températures
- `binary_sensor.do_*` (attribut `Door open`) : détecteurs d'ouverture
- `number.information_volets_auto_consigne_froide_a/b` et `..._chaude_a/b` (CoverAutomatic) : consignes, profil A en mode Eté, profil B sinon
- `input_number.volet_consigne_risque_de_pluie` : seuil de pluie
- `input_datetime.annonce_fenetre_*` : anti-répétition par pièce/sens
- `script.notification_vocale` : annonce

---

## `automation.notification_de_capteur_deporte_du_chauffage_desactive` — Notification de capteur déporté du chauffage désactivé
> [📄 Voir le YAML](../../automations/notification_du_capteur_deporte_du_chauffage_desactive.yaml)

**Statut :** Finalisé

**Evolution :** Aucune

**Déclencheurs :**

- L'un des 5 capteurs de sonde de température des chauffages de l'étage passe
à « Non Détecté » (off)

- Planification hebdomadaire tous les vendredis à 08h00

- Déclenchement manuel

**Fonctionnement :**

1. Quel que soit le déclencheur → vérifie les 5 capteurs et crée une
notification pour chacun actuellement à off. Le `message_id` évite les
doublons dans l'interface.

**Entités principales :**

- 5 `binary_sensor.*_temperature_sensor` : sondes des chauffages Bureau,
Chambre, Suite parentale, Salle d'eau, Salle de bain

- `script.notification_ha` : création de la notification persistante
