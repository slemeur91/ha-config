# 🎛️ Entrées (helpers) par catégorie

[← Retour README](../README.md)

> Les entrées sont classées avec les mêmes noms de catégories que les automatisations. Le chauffage garde deux sous-catégories (**Chauffage Etage**, **Chauffage RDC**) pour regrouper ses nombreuses consignes. Les entrées propres à une automatisation sont aussi détaillées dans sa section (« Entrées utilisées »).

| Catégorie | Nb |
|---|---|
| [Alarme](#alarme) | 7 |
| [Automatisation](#automatisation) | 5 |
| [Chauffage Etage](#chauffage-etage) | 24 |
| [Chauffage RDC](#chauffage-rdc) | 7 |
| [Climat](#climat) | 17 |
| [Électroménager](#électroménager) | 29 |
| [Énergie](#énergie) | 13 |
| [HiFi](#hifi) | 37 |
| [Lumières](#lumières) | 1 |
| [Notifications](#notifications) | 11 |
| [Planification](#planification) | 4 |
| [Présence](#présence) | 9 |
| [Surveillance HA](#surveillance-ha) | 5 |
| [Volets](#volets) | 18 |
| **Total** | **187** |

---

## Alarme

| Entrée | Nom |
|---|---|
| `counter.compteur_alarme` | Compteur Alarme |
| `counter.compteur_sabotage` | Compteur Sabotage |
| `input_boolean.alarme` | Alarme |
| `input_button.alarme_activee` | Alarme Activée |
| `input_button.alarme_desactivee` | Alarme Désactivée |
| `timer.alarme_declenchement` | Alarme Déclenchement |
| `timer.alarme_sabotage` | Alarme Sabotage |

## Automatisation

| Entrée | Nom |
|---|---|
| `input_boolean.session_de_teletravail` | Session de télétravail |
| `input_select.arrosage` | Arrosage |
| `input_select.ipad_menu` | iPad Menu |
| `timer.arrosage_timer` | Arrosage Timer |
| `valve.arrosage` |  |

## Chauffage Etage

| Entrée | Nom |
|---|---|
| `binary_sensor.bureau_chauffage_du_bureau_en_chauffe` | Chauffage du Bureau - En chauffe |
| `binary_sensor.chambre_chauffage_de_la_chambre_en_chauffe` | Chauffage de la Chambre - En chauffe |
| `binary_sensor.salle_d_eau_chauffage_de_la_salle_d_eau_en_chauffe` | Chauffage de la Salle d'eau - En chauffe |
| `binary_sensor.salle_de_bain_chauffage_de_la_salle_de_bain_en_chauffe` | Chauffage de la Salle de bain - En chauffe |
| `binary_sensor.suite_parentale_chauffage_de_la_suite_parentale_en_chauffe` | Chauffage de la Suite parentale - En chauffe |
| `counter.chauffage_compteur_etage` | Chauffage Compteur Etage |
| `counter.chauffage_compteur_etage_action` | Chauffage Compteur Etage Action |
| `input_boolean.chauffage_horsgel_etage` | Chauffage HorsGel Etage |
| `input_number.chauffage_bureau` | Chauffage Bureau |
| `input_number.chauffage_chambre` | Chauffage Chambre |
| `input_number.chauffage_consigne_confort_chambre_etage` | Chauffage Consigne Confort Chambre Etage |
| `input_number.chauffage_consigne_confort_etage` | Chauffage Consigne Confort Etage |
| `input_number.chauffage_consigne_horsgel_etage` | Chauffage Consigne HorsGel Etage |
| `input_number.chauffage_consigne_reduit_chambre_etage` | Chauffage Consigne Réduit Chambre Etage |
| `input_number.chauffage_consigne_reduit_etage` | Chauffage Consigne Réduit Etage |
| `input_number.chauffage_consigne_sdb_etage` | Chauffage Consigne SdB Etage |
| `input_number.chauffage_sdb` | Chauffage SdB |
| `input_number.chauffage_sde` | Chauffage SdE |
| `input_number.chauffage_suiteparentale` | Chauffage Suite parentale |
| `input_select.chauffage_mode_etage` | Chauffage Mode Etage |
| `sensor.temperature_de_la_chambre` | Température de la Chambre |
| `sensor.temperature_de_la_salle_d_eau` | Température de la Salle d'eau |
| `sensor.temperature_de_la_salle_de_bain` | Température de la Salle de bain |
| `timer.chauffage_timer_etage` | Chauffage Timer Etage |

## Chauffage RDC

| Entrée | Nom |
|---|---|
| `input_boolean.chauffage_horsgel_rdc` | Chauffage HorsGel RDC |
| `input_number.chauffage_consigne_confort_rdc` | Chauffage Consigne Confort RDC |
| `input_number.chauffage_consigne_confort_rdc_2` | Chauffage Consigne Confort+ RDC |
| `input_number.chauffage_consigne_horsgel_rdc` | Chauffage Consigne HorsGel RDC |
| `input_number.chauffage_consigne_reduit_rdc` | Chauffage Consigne Réduit RDC |
| `input_number.chauffage_rdc` | Chauffage RDC |
| `input_select.chauffage_mode_rdc` | Chauffage Mode RDC |

## Climat

| Entrée | Nom |
|---|---|
| `input_boolean.annonces_volets` | Annonces Volets |
| `input_boolean.chauffage_horsgel` | Chauffage HorsGel |
| `input_boolean.climatisation` | Climatisation |
| `input_boolean.poele` | Poële |
| `input_boolean.purification` | Purification |
| `input_button.climatisation_boost_start` | Climatisation Boost Start |
| `input_button.climatisation_stop` | Climatisation Stop |
| `input_datetime.annonce_fenetre_bureau_fermer` | Annonce fenêtre Bureau - fermer |
| `input_datetime.annonce_fenetre_bureau_ouvrir` | Annonce fenêtre Bureau - ouvrir |
| `input_datetime.annonce_fenetre_cellier_fermer` | Annonce fenêtre Cellier - fermer |
| `input_datetime.annonce_fenetre_cellier_ouvrir` | Annonce fenêtre Cellier - ouvrir |
| `input_datetime.annonce_fenetre_suite_parentale_fermer` | Annonce fenêtre Suite parentale - fermer |
| `input_datetime.annonce_fenetre_suite_parentale_ouvrir` | Annonce fenêtre Suite parentale - ouvrir |
| `input_datetime.annonce_fenetres_rdc_fermer` | Annonce fenêtres RDC - fermer |
| `input_datetime.annonce_fenetres_rdc_ouvrir` | Annonce fenêtres RDC - ouvrir |
| `input_number.volet_consigne_risque_de_pluie` | Volet - Consigne risque de pluie |
| `input_select.chauffage_action` | Chauffage Action |

## Électroménager

| Entrée | Nom |
|---|---|
| `binary_sensor.alerte_du_filtre_du_refrigerateur` | Alerte du filtre du réfrigérateur |
| `input_boolean.cycle_lave_linge_en_cours` | Cycle Lave Linge en Cours |
| `input_boolean.cycle_lave_vaisselle_en_cours` | Cycle Lave Vaisselle en Cours |
| `input_boolean.cycle_seche_linge_en_cours` | Cycle Sèche Linge en Cours |
| `input_boolean.defaut_temperature_refrigerateur` | Défaut température réfrigérateur |
| `input_datetime.dernier_cycle_lave_linge_debut` | Dernier Cycle Lave Linge Début |
| `input_datetime.dernier_cycle_lave_linge_fin` | Dernier Cycle Lave Linge Fin |
| `input_datetime.dernier_cycle_lave_vaisselle_debut` | Dernier Cycle Lave Vaisselle Début |
| `input_datetime.dernier_cycle_lave_vaisselle_fin` | Dernier Cycle Lave Vaisselle Fin |
| `input_datetime.dernier_cycle_seche_linge_debut` | Dernier Cycle Sèche Linge Début |
| `input_datetime.dernier_cycle_seche_linge_fin` | Dernier Cycle Sèche Linge Fin |
| `input_number.dernier_cycle_lave_linge_conso_a_la_fin` | Dernier Cycle Lave Linge Conso à la Fin |
| `input_number.dernier_cycle_lave_linge_conso_au_debut` | Dernier Cycle Lave Linge Conso au Début |
| `input_number.dernier_cycle_lave_vaisselle_conso_a_la_fin` | Dernier Cycle Lave Vaisselle Conso à la Fin |
| `input_number.dernier_cycle_lave_vaisselle_conso_au_debut` | Dernier Cycle Lave Vaisselle Conso au Début |
| `input_number.dernier_cycle_seche_linge_conso_a_la_fin` | Dernier Cycle Sèche Linge Conso à la Fin |
| `input_number.dernier_cycle_seche_linge_conso_au_debut` | Dernier Cycle Sèche Linge Conso au Début |
| `sensor.consommation_dernier_lave_linge` | Consommation dernier Lave Linge |
| `sensor.consommation_dernier_lave_vaisselle` | Consommation dernier Lave Vaisselle |
| `sensor.consommation_dernier_seche_linge` | Consommation dernier Sèche Linge |
| `sensor.cout_cycle_lave_linge` | Coût Cycle Lave Linge |
| `sensor.cout_cycle_lave_vaisselle` | Coût Cycle Lave Vaisselle |
| `sensor.cout_cycle_seche_linge` | Coût Cycle Sèche Linge |
| `sensor.duree_cycle_lave_linge` | Durée Cycle Lave Linge |
| `sensor.duree_cycle_lave_vaisselle` | Durée Cycle Lave Vaisselle |
| `sensor.duree_cycle_seche_linge` | Durée Cycle Sèche Linge |
| `sensor.etat_lave_linge` | État Lave Linge |
| `sensor.etat_lave_vaisselle` | État Lave Vaisselle |
| `sensor.etat_seche_linge` | État Sèche Linge |

## Énergie

| Entrée | Nom |
|---|---|
| `input_boolean.coupure_edf_en_cours` | Coupure EDF en cours |
| `input_number.prix_manuel_du_kwh_elec` | Prix manuel du kWh Elec |
| `input_number.prix_manuel_du_kwh_gaz` | Prix manuel du kWh GAZ |
| `input_number.prix_manuel_du_m3_eau` | Prix manuel du m3 Eau |
| `sensor.climatisation_consommation` | Climatisation consommation |
| `sensor.climatisation_puissance` | Climatisation puissance |
| `sensor.delta_max_in` | DELTA Max IN |
| `sensor.delta_max_out` | DELTA Max OUT |
| `sensor.exterieur_production_export_reseau_estime` | Export réseau estimé |
| `sensor.gazpar_cheptainville_energie` | Énergie |
| `sensor.production_energie` | Energie |
| `sensor.production_onduleur_negative` | Production négative |
| `sensor.production_puissance` | Puissance |

## HiFi

| Entrée | Nom |
|---|---|
| `button.rotel_mute` | ROTEL - Mute |
| `button.rotel_off` | ROTEL - OFF |
| `button.rotel_on` | ROTEL - ON |
| `button.rotel_v_moins` | ROTEL - V moins |
| `button.rotel_v_plus` | ROTEL - V plus |
| `button.rotel_video1` | ROTEL - Video1 |
| `button.rotel_video2` | ROTEL - Video2 |
| `button.rotel_video3` | ROTEL - Video3 |
| `button.tv2_hdmi3` | TV2 - HDMI3 |
| `button.tv2_mute` | TV2 - Mute |
| `button.tv2_off` | TV2 - OFF |
| `button.tv2_on` | TV2 - ON |
| `button.tv2_on_off` | TV2 - ON-OFF |
| `button.tv2_v_moins` | TV2 - V moins |
| `button.tv2_v_plus` | TV2 - V plus |
| `button.tv_hdmi3` | TV - HDMI3 |
| `button.tv_mute` | TV - Mute |
| `button.tv_off` | TV - OFF |
| `button.tv_on` | TV - ON |
| `button.tv_on_off` | TV - ON-OFF |
| `button.tv_v_moins` | TV - V moins |
| `button.tv_v_plus` | TV - V plus |
| `button.zappiti_explorer` | Zappiti - Explorer |
| `button.zappiti_mute` | Zappiti - Mute |
| `button.zappiti_on_off` | Zappiti - ON-OFF |
| `button.zappiti_v_moins` | Zappiti - V moins |
| `button.zappiti_v_plus` | Zappiti - V plus |
| `input_button.hifi` | HiFi |
| `input_button.sonos` | Sonos |
| `input_number.volume_sonos_base` | Volume SONOS Base |
| `input_select.hifi` | HiFi |
| `input_select.hifi_action` | HiFi Action |
| `input_select.hifi_source` | HiFi Source |
| `input_select.sonos` | Sonos |
| `input_select.sonos_action` | Sonos Action |
| `input_select.sonos_delay_action` | Sonos Delay Action |
| `timer.sonos_timer` | Sonos Timer |

## Lumières

| Entrée | Nom |
|---|---|
| `light.lumieres_entree_et_garage` | Lumières Entrée et Garage |

## Notifications

| Entrée | Nom |
|---|---|
| `input_boolean.brouillage_reseau` | Brouillage Réseau |
| `input_boolean.detection_fumee` | Détection Fumée |
| `input_boolean.etat_zapittinas` | Etat ZapittiNAS |
| `input_boolean.fuite_cellier` | Fuite Cellier |
| `input_boolean.fuite_cuisine` | Fuite Cuisine |
| `input_boolean.fuite_sdb` | Fuite SDB |
| `input_boolean.luminosite_armoire` | Luminosité Armoire |
| `input_boolean.luminosite_grenier` | Luminosité Grenier |
| `input_boolean.temperature_armoire` | Température Armoire |
| `input_select.poubelles` | Poubelles |
| `valve.vanne_d_arrivee_d_eau_nodeid_25_switch` | nodeID_25_switch |

## Planification

| Entrée | Nom |
|---|---|
| `input_boolean.reveil_exceptionnel` | Réveil exceptionnel |
| `input_button.planification_agenda` | Planification Agenda |
| `input_select.calendrier` | Calendrier |
| `input_select.calendrier_action` | Calendrier Action |

## Présence

| Entrée | Nom |
|---|---|
| `binary_sensor.maison_absence_longue` | Absence longue |
| `input_boolean.invites` | Invités |
| `input_boolean.seul_a_la_maison` | Seul à la Maison |
| `input_select.domicile` | Domicile |
| `input_select.presence_action` | Présence Action |
| `input_select.presence_bureau` | Présence Bureau |
| `input_select.presence_chambre` | Présence Chambre |
| `input_select.presence_salon` | Présence Salon |
| `input_select.presence_suite_parentale` | Présence Suite parentale |

## Surveillance HA

| Entrée | Nom |
|---|---|
| `sensor.liste_capteurs_linkquality_en_erreur` | Liste capteurs Linkquality en erreur |
| `sensor.nombre_de_capteurs_linkq` | Nombre de capteurs Linkq |
| `sensor.nombre_de_capteurs_linkq_en_erreur` | Nombre de capteurs Linkq en erreur |
| `sensor.zigbee2mqtt_lance_depuis` | Zigbee2mqtt Lance Depuis |
| `sensor.zigbee_linkquality_moyenne` | Zigbee Linkquality Moyenne |

## Volets

| Entrée | Nom |
|---|---|
| `binary_sensor.fenetre_de_la_suite_parentale` | Fenêtre de la Suite parentale |
| `binary_sensor.fenetre_du_bureau` | Fenêtre du Bureau |
| `binary_sensor.fenetre_du_cellier` | Fenêtre du Cellier |
| `binary_sensor.porte_d_entree` | Porte d'Entrée |
| `binary_sensor.porte_de_la_cuisine` | Porte de la Cuisine |
| `binary_sensor.porte_du_salon` | Porte du Salon |
| `binary_sensor.porte_du_sejour` | Porte du Séjour |
| `binary_sensor.velux_chambre_ferme` | Velux Chambre Fermé |
| `binary_sensor.velux_de_la_salle_d_eau_ferme` | Velux de la Salle d'eau Fermé |
| `binary_sensor.velux_de_la_salle_de_bain_ferme` | Velux de la Salle de bain Fermé |
| `binary_sensor.volet_chambre_ferme` | Volet Chambre Fermé |
| `binary_sensor.volet_de_la_salle_d_eau_ferme` | Volet de la Salle d'eau Fermé |
| `binary_sensor.volet_de_la_salle_de_bain_ferme` | Volet de la Salle de bain Fermé |
| `counter.compteur_soleil` | Compteur Soleil |
| `cover.store_pergola_virtual` | Store Pergola (virtuel) |
| `input_boolean.volets_soleil` | Volets Soleil |
| `input_select.volets_mode` | Volets Mode |
| `sensor.temperature_chambre_max` | Température chambre (max) |
