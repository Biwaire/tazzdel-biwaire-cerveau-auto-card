# Tazzdel-Biwaire Cerveau Auto Card

Le cerveau de **tazzdel** en carte Home Assistant : au centre, un cerveau qui s'anime avec la consommation de la maison, et autour les panneaux Solaire, Batteries, Réseau, Maison, Voiture et Ballon. Les flux d'énergie bougent en direct et le cerveau **donne des conseils au fil de la journée**.

La carte **trouve toute seule** ton installation **Zendure** (SolarFlow, Hyper…) ou **Izypower / Isypower** (Titan, Link…), ainsi que ton compteur réseau, ta production solaire, ta voiture, ton ballon, tes thermostats, tes caméras et tes scripts.

| Zendure | Izypower |
|---|---|
| ![Zendure](images/zendure.jpg) | ![Izypower](images/izypower.jpg) |

## Installation

**Marketplace** (Home Assistant 2026.11 et plus) : Paramètres → **Marketplace** → **Ajouter depuis un lien** → `https://github.com/Biwaire/tazzdel-biwaire-cerveau-auto-card` → Installer.

> Home Assistant 2026.10 ou plus ancien : HACS → ⋮ → Dépôts personnalisés, même adresse, type *Tableau de bord*.

**Manuelle** : copie `dist/tazzdel-biwaire-cerveau-auto-card.js` dans `/config/www/`, puis ajoute la ressource `/local/tazzdel-biwaire-cerveau-auto-card.js` (type *Module JavaScript*).

🔄 Après une mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.

## Utilisation

Ajoute la carte **« Tazzdel-Biwaire Cerveau Auto (Zendure, Izypower) »** et laisse tout vide : un assistant s'ouvre et affiche ce qu'il a trouvé. Tu valides et c'est parti.

```yaml
type: custom:tazzdel-biwaire-cerveau-auto-card
```

Tes réglages du menu ☰ sont enregistrés dans Home Assistant : tu les retrouves sur tous tes appareils.

## Ce que fait le cerveau

- **Conseils** : une bulle en haut affiche les conseils du moment, classés par importance (✅ À FAIRE, ⛔ À ÉVITER, 💡 CONSEIL, ⚠ ATTENTION, 🧠 INFO). Ils défilent toutes les 9 secondes. Quelques exemples :
  - surplus de soleil : lancer une machine, brancher la voiture, chauffer le ballon, monter le chauffage d'un degré ;
  - achat en heures pleines : éviter les gros appareils (avec le coût de l'heure), attendre les heures creuses pour le pic du soir ;
  - prévisions : pic de soleil prévu, journée grise, soleil de demain ;
  - soirée et nuit : batteries basses, consommation anormale en pleine nuit ;
  - voiture à sa charge max, ballon froid, batterie hors ligne ou sous son minimum, gros écart entre batteries, bilan du jour.
- **Le cerveau vit** : ses neurones s'allument avec l'activité, et son cœur bat plus vite quand la maison consomme.
- **Panneaux** : solaire, batteries (une barre par batterie), réseau (acheté, revendu, prix), maison (% autonome), voiture et ballon (haut et bas avec 2 sondes). Touche un panneau pour sa courbe sur 24 h.
- **Boutons en bas** : 🌡 chauffage, ▶ scènes et scripts, 📷 caméras, 🗂 tout en un. Touche le ballon pour piloter le chauffe-eau.

Pour des conseils plus justes, ajoute une prévision solaire (Forecast.Solar ou Solcast) : la carte la cherche toute seule, ou indique-la dans l'éditeur.

## Chauffage, chauffe-eau, caméras et scripts

Sans réglage, la carte prend tous tes thermostats (`climate`), ton chauffe-eau (`water_heater`), tes caméras (8 max) et tes scripts et scènes (10 max).

```yaml
heating:                         # vide = tous les thermostats
  - climate.salon
  - climate.pac
heating_power: sensor.xxx_chauffage_puissance   # facultatif
water_heater_entity: water_heater.xxx
water_heater_temp_bottom: sensor.xxx_temperature_bas   # 2e sonde, facultatif
cameras:
  - camera.xxx_piscine
scripts:
  - script.xxx_forcage_ballon
  - scene.xxx_nuit
show_heating: true               # false = cache le bouton
show_cameras: true
show_scripts: true
show_water_heater_control: true
dashboards: "Maison=/lovelace/maison, Énergie=/energy"   # bouton 🗂, facultatif
```

## Prix, heures creuses et seuils

Tout se règle dans l'éditeur visuel (sections « Prix, heures creuses et seuils » et « Affichage et animations ») ou dans le menu ☰ de la carte.

```yaml
price_buy: 0.2516            # €/kWh
price_buy_offpeak: 0.1696    # prix heures creuses (0 = même prix)
price_sell: 0.13
offpeak_periods: "22:00-06:00, 13:00-15:00"   # plusieurs plages possibles
offpeak_entity: binary_sensor.xxx_heures_creuses   # facultatif, passe avant les plages
soc_min: 15                  # alerte batterie par défaut
ev_target: 80                # charge max de la voiture (vert quand atteinte)
ev_target_entity: number.xxx_charge_limit          # facultatif
```

## Réglages dans l'éditeur (facultatif)

Remplis seulement ce qui est mal trouvé. Ce qui est rempli dans l'éditeur passe avant la détection.

```yaml
type: custom:tazzdel-biwaire-cerveau-auto-card
grid: sensor.xxx_total_active_power        # + = achat
solar: sensor.xxx_output_power
ev: sensor.xxx_charging_power
ev_soc: sensor.xxx_state_of_charge
solar_forecast: sensor.xxx_energy_production_tomorrow
water_heater: sensor.xxx_puissance
water_heater_temp: sensor.xxx_temperature
brand: izypower                             # ou zendure (vide = automatique)
batteries:
  - name: Titan
    level: sensor.xxx_pile_average
    power: -sensor.xxx_bat_in_out
    soc_min: 20                             # ou number.xxx_min_soc
  - name: Link
    level: sensor.xxx_pile_average
    power: -sensor.xxx_bat_in_out
```

- Jusqu'à 4 batteries, une barre chacune dans le panneau Batteries.
- Puissance : **+ = décharge**. Un `-` devant le capteur inverse son signe. Deux capteurs se combinent avec `|`, par exemple `sensor.xxx_pack_input_power|-sensor.xxx_output_pack_power` (Zendure).
- `invert_grid: true` / `invert_battery: true` inversent tout le réseau ou toutes les batteries si le sens est faux.

### Capteurs détectés

| Marque | Niveau | Puissance |
|---|---|---|
| Zendure | `…_electric_level` | `…_pack_input_power` (décharge) et `…_output_pack_power` (charge) |
| Izypower | `…_pile_average` | `…_bat_in_out` ou `…_ac_input_and_output` |

## Crédits

Création : **tazzdel** · Intégration en carte : **Biwaire**

## Licence

[CC BY-NC-SA 4.0](LICENSE) : partage et modification autorisés, sans usage commercial, en citant les auteurs et sous la même licence.

## Assistance

L'aide est donnée uniquement pour la version officielle, non modifiée, de ce dépôt.
