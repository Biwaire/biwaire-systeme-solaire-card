# Biwaire Système Solaire Card

Un système solaire dans Home Assistant : **une planète par batterie** (jusqu'à 8). Elle est sombre quand la batterie est vide, puis elle verdit et devient habitable à mesure qu'elle se charge. Chaque planète a son propre aspect.

![Aperçu](images/apercu.jpg)

La carte reprend tout le fonctionnement de la **Biwaire Maison Card** : mêmes tuiles en haut (Solaire, Maison, Batteries, Extérieur, Réseau, jusqu'à 3 voitures, ECS, chauffage, piscine, caméras), mêmes panneaux avec la flèche ▾, mêmes commandes (chauffage, chauffe-eau, borne, piscine, réglages des batteries, scripts), même alerte de dépassement réseau et même éditeur visuel. **Ta configuration de la carte Maison fonctionne telle quelle.**

## Installation

**Home Assistant 2026.11 ou plus récent** : Paramètres → Marketplace → Ajouter depuis un lien → `https://github.com/Biwaire/biwaire-systeme-solaire-card`.

**Home Assistant 2026.10 ou plus ancien** : HACS → Dépôts personnalisés → même lien (type *Dashboard*) → Télécharger.

🔄 Après la mise à jour, vide le cache du navigateur (Ctrl + F5) ou de l'application Home Assistant.

## Utilisation

```yaml
type: custom:biwaire-systeme-solaire-card
brand: zendure
```

Laisse la détection automatique faire, puis corrige dans l'éditeur visuel ou en YAML les capteurs qui ne sont pas bons.

Pour reprendre ta carte Maison : copie sa configuration et remplace seulement la ligne `type:`. La photo du véhicule (`vehicle.image`) n'est pas utilisée ici.

### Les voitures (jusqu'à 3)

```yaml
entities:
  ev: sensor.xxx_puissance_borne
  ev_soc: sensor.xxx_voiture_batterie
  ev_range: sensor.xxx_voiture_autonomie
car2:
  name: Voiture 2
  soc: sensor.xxx_voiture2_batterie
  range: sensor.xxx_voiture2_autonomie
car3:
  name: Voiture 3
  soc: sensor.xxx_voiture3_batterie
```

### Les cartes du bas

En bas, des cartes en verre fumé : **Batteries** (niveau et puissance de chaque batterie), **Météo** (avec les prévisions Solcast), **Réseau** (achat ou vente), **Maison** (part du soleil, des batteries et du réseau) et **Voiture**. Un clic ouvre le même panneau que la tuile du haut. Pour les masquer : `bottom_cards: false`.

### Les planètes

Chaque batterie prend par défaut la planète libre la plus proche du Soleil. Pour choisir sa place, mets `planet:` de 1 à 8, de gauche à droite : 1 Mercure, 2 Vénus, 3 Terre, 4 Mars, 5 Jupiter, 6 Saturne, 7 Uranus, 8 Neptune. Le même choix existe dans l'éditeur, rubrique de chaque batterie.

```yaml
batteries:
  - name: Batterie 1
    level: sensor.xxx_niveau_1
    planet: 3
  - name: Batterie 2
    level: sensor.xxx_niveau_2
    planet: 8
green_from: 15   # la planète commence à verdir (%)
green_full: 95   # la planète est entièrement verte (%)
```

### Animations

Les planètes flottent doucement, le Soleil pulse et des étoiles scintillent. En option, les planètes tournent autour du Soleil (elles passent devant puis derrière lui) sans jamais se toucher. À partir de 5 planètes, les watts ne sont plus affichés sous chaque planète, pour garder de la place ; ils restent dans la carte Batteries en bas :

```yaml
orbit: true
```

Les anneaux lumineux sont dessinés par la carte et légèrement inclinés, pour donner de la profondeur : les planètes qui passent derrière le Soleil montent un peu plus haut. Tu peux régler l'inclinaison (12° par défaut, 0 pour des anneaux à plat) :

```yaml
tilt: 16
```

**Le Soleil qui pétille** : quand la production solaire dépasse un seuil, le Soleil s'illumine, lance des étincelles et des éruptions. Plus la production monte, plus ça pétille. Le capteur de production est détecté automatiquement (tu peux le corriger dans l'éditeur).

```yaml
sun_sparkle: true      # false pour désactiver
sun_threshold: 1000    # seuil en watts (1000 par défaut ; 0 = toujours actif, pratique pour tester la nuit)
```

**Les astéroïdes** du décor dérivent lentement en tournant sur eux-mêmes, et des étoiles filantes passent de temps en temps. Pour les désactiver :

```yaml
asteroids: false
```

Toutes les animations se mettent en pause quand la carte n'est pas visible à l'écran.

## Licence

[CC BY-NC-SA 4.0](LICENSE) : partage et modification autorisés, sans usage commercial, en citant l'auteur et sous la même licence.

## Assistance

Le support est donné uniquement pour la version officielle, non modifiée, de ce dépôt.

## 💬 Communauté

Une question, une idée, besoin d'aide ? Rejoins le groupe Facebook **Cartes Home Assistant et entraide Biwaire & Tazzdel** : https://www.facebook.com/share/g/1CZotd3ZxV/
