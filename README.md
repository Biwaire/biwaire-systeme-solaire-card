# Biwaire Système Solaire Card

Un système solaire dans Home Assistant : **une planète par batterie** (jusqu'à 9, avec Pluton). Elle est sombre quand la batterie est vide, puis elle verdit et devient habitable à mesure qu'elle se charge. Chaque planète a son propre aspect.

![Aperçu](images/apercu.jpg)

La carte reprend tout le fonctionnement de la **Biwaire Maison Card** : mêmes tuiles en haut (Solaire, Maison, Batteries, Extérieur, Réseau, jusqu'à 3 voitures, ECS, chauffage, piscine, caméras), mêmes panneaux avec la flèche ▾, mêmes commandes (chauffage, chauffe-eau, piscine, réglages des batteries, scripts), même alerte de dépassement réseau et même éditeur visuel. **Ta configuration de la carte Maison fonctionne telle quelle.**

## Deux décors au choix

Le décor classique reste celui par défaut : rien ne change pour ceux qui ont déjà la carte. Pour passer au décor **Cosmos** (galaxies, nébuleuses, comète autour du Soleil), choisis « Décor de fond » dans l'éditeur visuel, ou en YAML :

```yaml
decor: cosmos   # classique (par défaut) ou cosmos
```

La **Lune** est présente dans les deux décors, à côté de la Terre : elle tourne autour d'elle en mode orbite, et reste près d'elle sinon. Le décor Cosmos ajoute aussi une **ceinture d'astéroïdes** en anneau autour du Soleil (mode orbite). Chacune se coupe avec une case dans l'éditeur, ou `moon: false` / `belt: false` en YAML. Tu peux aussi activer la ceinture avec le décor classique (`belt: true`).

**Pluton** est la 9ᵉ planète : elle apparaît à partir de 9 batteries, ou dès que tu coches « Afficher toutes les planètes (Pluton compris), même sans batterie » (décors classique et Cosmos).

![Décor Cosmos](images/apercu-cosmos.jpg)

## Aperçus

Fenêtre Lumières (PC / tablette) :

![Lumières](images/apercu-lumieres.jpg)

Carte liée (ici la carte de borne) ouverte sans quitter la carte :

![Carte liée](images/apercu-carte-liee.jpg)

Petit smartphone en portrait, chaque tuile ouvre sa propre fenêtre :

![Fenêtre smartphone](images/apercu-fenetre-smartphone.jpg)

*Les valeurs affichées sont des données de démonstration.*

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

### Tuiles du haut : flèches de défilement

Les tuiles restent sur **une seule ligne** : de petites flèches ‹ › apparaissent juste en dessous quand il y en a plus que la place disponible, et tu peux aussi les faire glisser au doigt ou à la souris (elles se calent toutes seules, aucune tuile coupée). Appui long sur une tuile puis glisser pour changer son ordre.

### Smartphone et tablette (mode portrait)

Sur un téléphone ou une tablette tenue debout, la carte change de disposition toute seule : 4 tuiles en haut (les autres défilent avec les flèches), le système solaire (avec l'image d'origine) au milieu, puis les cartes du bas rangées par deux. À droite, sous les tuiles : la flèche, le menu et le curseur de vitesse. Rien à régler : sur grand écran ou en paysage, tu retrouves la disposition habituelle.

Le fond change aussi en portrait : une image d'espace verticale, nette, à la place de l'image paysage floutée.

En plein écran, la carte remplit toute la hauteur de l'écran : les orbites s'agrandissent pour occuper la place. Hors plein écran, elle fait pareil si elle est seule sur sa page (vue de type « Panneau »).

![Aperçu portrait](images/apercu-portrait.jpg)

Le bouton ⛶, en haut à droite au-dessus des tuiles, passe la carte en plein écran. Il devient alors un ✕ au même endroit : touche-le pour sortir. Si tu fais pivoter ton téléphone en plein écran, la carte reprend la disposition paysage. Sur ordinateur, le bouton est en bas à droite.

Pour la forcer : éditeur visuel, « Disposition de la carte » (Automatique / Toujours en portrait / Toujours en paysage), ou `layout: portrait` / `layout: landscape` dans le YAML. En portrait, l'inclinaison des anneaux est choisie toute seule selon la place (26° au maximum) ; règle `tilt` pour la fixer toi-même.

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

### Les lumières

Un petit bouton menu (icône liste) apparaît en haut à droite, sous les tuiles, dès que tu choisis des lumières ou des prises dans l'éditeur visuel (rubrique « Lumières et prises », le champ propose les entités pendant la saisie). Il ouvre la fenêtre **Lumières et prises** : un onglet par pièce, des cartes avec un interrupteur pour allumer/éteindre d'un appui, « Tout allumer / Tout éteindre » et le bouton **⚙ Luminosité et couleurs**, qui ouvre le détail où, pour chaque lumière :
- un interrupteur pour allumer / éteindre (et « Tout allumer / Tout éteindre » en haut)
- un curseur de **luminosité**
- un curseur de **blanc chaud ↔ froid**
- des pastilles de **couleur** et un sélecteur pour toutes les couleurs

Tu peux aussi y mettre tes **prises connectées et disjoncteurs** (entités `switch.…`, par exemple pour le sapin et les guirlandes de Noël) : ils ont leur interrupteur. Seuls les réglages que ta lumière sait faire sont proposés (une lampe sans couleur n'affiche pas les couleurs). Un appui sur le nom ouvre la fiche de la lumière dans Home Assistant.

**Par pièce** : dans l'éditeur, rubrique « Lumières et prises », bouton « Ajouter » sous « Pièces » : un nom + les lumières de la pièce, autant de pièces que tu veux. La fenêtre affiche alors un onglet par pièce (Extérieur, Chambre…), plus « Autres » pour les lumières sans pièce et « Toutes ». « Tout allumer / Tout éteindre » agit sur la pièce affichée.

```yaml
light_rooms:
  - name: Extérieur
    entities:
      - switch.xxx_guirlandes
      - light.xxx_terrasse
  - name: Chambre
    entities:
      - light.xxx_chambre_1
```

Sans pièce, tout reste dans une seule liste :

```yaml
lights:
  - light.xxx_salon
  - switch.xxx_sapin_noel
  - entity: light.xxx_bureau
    name: Bureau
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

Tu n'as pas 9 batteries mais tu veux voir tout le système solaire ? Coche **« Afficher toutes les planètes (Pluton compris), même sans batterie »** dans l'éditeur (rubrique Batteries), ou ajoute :

```yaml
all_planets: true
```

Les planètes sans batterie s'affichent quand même (grises, sans niveau ni texte) et tournent aussi si l'option `orbit` est activée. Tes batteries gardent leur planète.

Tu veux que ces planètes sans batterie soient entièrement vertes, comme éclairées ? Coche **« Planètes sans batterie : les afficher toutes vertes »** (à utiliser avec l'option précédente), ou ajoute :

```yaml
all_planets: true
empty_green: true
```

### Animations

Le Soleil pulse et des étoiles scintillent. En option, les planètes tournent autour du Soleil (elles passent devant puis derrière lui) sans jamais se toucher. Chaque planète reste sur son anneau, dans l'ordre du système solaire : Mercure sur l'anneau le plus proche du Soleil, Neptune sur le plus éloigné. Les anneaux sont bien séparés et ne se touchent jamais. Une traînée lumineuse éclaire l'anneau que chaque planète est en train de suivre. À partir de 5 planètes, les watts ne sont plus affichés sous chaque planète, pour garder de la place ; ils restent dans la carte Batteries en bas :

```yaml
orbit: true
```

Quand les planètes sont en mouvement, un **curseur de vitesse** (🐢 / 🐇) apparaît à droite de la carte, au-dessus du bouton plein écran : 100 % au milieu, plus lent en bas, plus rapide en haut. Un double-clic revient à la vitesse de départ. Le réglage est gardé sur chaque appareil.

La vitesse de départ et l'affichage du curseur se règlent dans l'éditeur, ou avec :

```yaml
orbit_speed: 50       # vitesse de départ en % : 100 = normale (un tour en 70 secondes), 50 = deux fois plus lent (de 10 à 500)
opacity_top: 100      # transparence des tuiles du haut en % (100 = comme avant, moins = plus transparent)
opacity_bottom: 55    # transparence des cartes du bas en % (55 par défaut, 0 = totalement transparent)
speed_slider: false   # pour cacher le curseur de la carte
```

Les anneaux lumineux sont dessinés par la carte et légèrement inclinés, pour donner de la profondeur : les planètes qui passent derrière le Soleil montent un peu plus haut. Tu peux régler l'inclinaison (12° par défaut quand les planètes tournent, 0 pour des anneaux à plat). L'inclinaison marche aussi quand les planètes ne tournent pas : sans réglage, les anneaux restent à plat ; avec `tilt`, ils s'inclinent même sans l'option `orbit`, et les planètes suivent l'inclinaison (elles restent alignées sur les anneaux) :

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

## Nom de la voiture 1

Dans l'éditeur visuel, la rubrique **Première voiture** (comme pour la deuxième et la troisième) te permet de choisir son nom et ses capteurs (batterie, autonomie, recharge, verrou). En YAML : `car_name: Ma voiture`. Vide, elle s'appelle « Voiture ». La deuxième et la troisième voiture ont déjà leur propre nom.

## Les lunes des autres planètes

![Les lunes des planètes](images/apercu-lunes.jpg)

En **mode orbite**, la carte affiche les principales lunes : Phobos et Déimos (Mars), Io, Europe, Ganymède et Callisto (Jupiter), Titan (Saturne), Triton (Neptune) et Charon (Pluton). Uranus a aussi les siennes : Miranda, Ariel, Umbriel, Titania et Obéron. Elles tournent autour de leur planète, dans le même sens que les planètes.

- Passe la souris sur une lune, ou touche-la sur tablette et téléphone, pour afficher sa description.
- **Activées par défaut.** Pour les couper : éditeur visuel, réglage **Satellites** → *Aucune*, ou en YAML `satellites: off`.
- Elles s'affichent sur tous les écrans (elles sont petites sur un téléphone) et se cachent en mode lumière réduite.

## La Lune qui s'éclaire selon la phase

Dans les deux décors, la Lune est à côté de la Terre (elle tourne autour d'elle en **mode orbite**). Elle prend maintenant la vraie forme de la phase du moment (croissant, quartier, gibbeuse, pleine lune) et s'éclaire d'un halo de plus en plus grand. Elle est éclairée à droite quand elle grandit, à gauche quand elle décroît (hémisphère nord).

1. Ajoute l'intégration native **Moon** : Paramètres → Appareils et services → Ajouter une intégration → *Moon*. Elle crée `sensor.moon_phase` (les 8 phases).
2. Facultatif, pour une forme exacte jour après jour : installe l'intégration personnalisée **Lunar Phase** (HACS), qui ajoute un capteur d'éclairage en % (par exemple `sensor.xxx_moon_illumination_fraction`). Sans lui, la carte utilise les 8 formes de la phase.
3. La carte détecte les capteurs toute seule. Sinon, choisis-les dans l'éditeur visuel (**Phase de la Lune**, **Éclairage de la Lune**) ou en YAML.
4. Couleur : **automatique** par défaut. Avec un capteur de hauteur de la Lune en degrés (l'intégration **Lunar Phase** en fournit un, par exemple `sensor.xxx_moon_altitude`), elle est blanche quand la Lune est haute et passe au jaune puis à l'orange en descendant vers l'horizon. Sans capteur de hauteur, elle reste blanche. Tu peux aussi imposer blanche, jaune, orange ou rouge.

```yaml
moon_phase: sensor.moon_phase
moon_light: sensor.xxx_moon_illumination_fraction   # facultatif, en %
moon_altitude: sensor.xxx_moon_altitude   # facultatif, en degrés
moon_color: auto          # auto (défaut), blanc, jaune, orange ou rouge
moon_red: input_boolean.lune_rouge   # facultatif
```

La couleur automatique se base sur la hauteur de la Lune dans le ciel, pas sur une éclipse.

**Lune rouge (éclipse)** : aucun capteur ne la fournit. Crée un interrupteur `input_boolean` (Paramètres → Appareils et services → Entrées → Bouton bascule), choisis-le dans **Lune rouge** et allume-le les soirs d'éclipse : la Lune devient rouge à pleine intensité.

## Planètes immobiles ou en orbite

Dans le décor **Cosmos**, sans le mode orbite, les planètes ne bougent pas mais restent placées comme en orbite : sur des anneaux inclinés autour du Soleil, bien répartis. Active **orbite** pour les voir tourner (le curseur de vitesse apparaît alors). Le décor classique ne change pas.

## Décor : tout peut se couper

Chaque élément du décor a sa case dans l'éditeur visuel (« Affichage et options »), ou son option en YAML. Tout est affiché par défaut ; mets `false` pour cacher :

```yaml
asteroids: false    # astéroïdes qui dérivent
comets: false       # comètes et étoiles filantes
stars: false        # étoiles qui scintillent
sun_sparkle: false  # étincelles autour du Soleil
orbit: false        # planètes qui tournent (elles restent fixes)
```

## Déplacer les tuiles et les cartes

Fais un appui long (une demi-seconde) sur une tuile du haut ou sur une carte du bas, puis glisse-la à l'endroit voulu : les autres se décalent pour lui faire de la place, et l'ordre est retenu sur cet appareil. Un simple appui ouvre toujours les détails. Cela marche aussi en portrait : les cartes du bas se déplacent dans la grille, sur deux colonnes. Pour le couper, décoche « Déplacer les tuiles du haut » ou « Déplacer les cartes du bas » dans l'éditeur, ou en YAML :

```yaml
move_tiles: false   # tuiles du haut fixes
move_cards: false   # cartes du bas fixes
```

## Cacher des tuiles ou des cartes

Tu n'as pas besoin de toutes les tuiles ? Dans l'éditeur visuel (« Affichage et options »), coche celles que tu veux cacher : « Tuiles du haut à cacher » (Solaire, Maison, Batteries, Extérieur, Réseau, Voiture, Voiture 2, Voiture 3, Eau chaude, Chauffage, Piscine, Caméras) et « Cartes du bas à cacher » (Batteries, Météo, Réseau, Maison, Voitures). Les autres s'étalent pour prendre la place. En YAML :

```yaml
hide_tiles: [sol, ext, cam]   # sol, hou, bat, ext, grd, ev, ev2, ev3, ecs, pac, pool, cam
hide_cards: [ev, grd]         # bat, ext, grd, hou, ev
```

En paysage comme en portrait, les cartes qui restent gardent la taille qu'elles avaient et se placent au centre, à gauche ou à droite (option « Position des cartes du bas »).

Les cartes du bas qui restent gardent leur taille d'origine. Tu choisis où elles se placent avec « Position des cartes du bas » dans l'éditeur (au centre par défaut, à gauche ou à droite), ou en YAML : `bottom_align: left` (ou `right`, `center`).

Pour tout cacher d'un coup en bas, l'option `bottom_cards: false` existe toujours.

## Nom des planètes, des étoiles et de tout le décor (pour les petits et les grands)

À la souris, une petite bulle donne le nom de ce qui est sous le pointeur, avec une courte phrase pour comprendre : les planètes, le Soleil, les astéroïdes, les étoiles filantes, les étoiles, les galaxies et les nébuleuses du fond.

Au doigt : reste appuyé sur une étoile, le Soleil, une galaxie, une nébuleuse, etc. : la bulle reste affichée tant que ton doigt est posé, puis encore deux secondes. Ça marche aussi en portrait, sur tout le décor, y compris sur les étoiles brillantes du fond. Sur une planète, un appui court ouvre les détails comme avant, et un **appui long** affiche son nom.

<table>
<tr><td width="50%"><img src="images/apercu-nom-planete.jpg" alt="Une planète"><br><sub>Une planète</sub></td><td width="50%"><img src="images/apercu-nom-soleil.jpg" alt="Le Soleil"><br><sub>Le Soleil</sub></td></tr>
<tr><td width="50%"><img src="images/apercu-nom-nebuleuse.jpg" alt="Une nébuleuse"><br><sub>Une nébuleuse</sub></td><td width="50%"><img src="images/apercu-nom-asteroides.jpg" alt="Des astéroïdes"><br><sub>Des astéroïdes</sub></td></tr>
<tr><td width="50%"><img src="images/apercu-nom-etoile.jpg" alt="Une étoile"><br><sub>Une étoile</sub></td><td width="50%"><img src="images/apercu-nom-galaxie.jpg" alt="Une galaxie (décor Cosmos)"><br><sub>Une galaxie (décor Cosmos)</sub></td></tr>
<tr><td width="50%"><img src="images/apercu-nom-comete.jpg" alt="La comète (décor Cosmos)"><br><sub>La comète (décor Cosmos)</sub></td><td></td></tr>
</table>

```yaml
planet_names: false   # pour cacher toutes les bulles (affichées par défaut)
```

## Mode léger (iPhone, iPad, tablettes Android et appareils lents)

Sur un appareil modeste, l'animation peut saccader (une tablette Android d'entrée de gamme, par exemple), ou la page de Home Assistant peut se recharger toute seule sur certains iPhone quand la carte demande trop de mémoire. Le mode léger a **trois niveaux** : tu prends le plus faible qui règle ton problème.

| Niveau | Ce qui est allégé |
|---|---|
| `faible` | plus de flous derrière les tuiles ni de lueur sur les anneaux |
| `moyen` | + animation à 30 images par seconde, moins de cailloux dans la ceinture, une étoile qui scintille sur deux, plus de filtre sur le fond |
| `max` | + 20 images par seconde, plus de ceinture d'astéroïdes, plus d'étoiles qui scintillent ni d'étoiles filantes, plus d'étincelles sur le Soleil, un astéroïde sur deux |

Il n'est **pas activé par défaut** : sur un ordinateur ou un appareil récent, tu gardes tous les effets. Dans l'éditeur visuel : « Affichage et options » → « Mode léger ». En YAML :

```yaml
light: moyen   # faible, moyen ou max (absent = désactivé)
```

L'ancien réglage `light: true` fonctionne toujours : il correspond à `faible`.

Un appareil récent n'en a peut-être pas besoin : essaie d'abord sans, puis monte d'un niveau seulement si ça saccade ou si la page se recharge.

Si ça saccade encore en `max`, désactive aussi dans l'éditeur « Planètes qui tournent » et « Éclairs animés » (en YAML : `orbit: false`, `effects: false`).

## Cartes liées (ouvrir une autre carte sans quitter celle-ci)

Tu peux ajouter des boutons qui ouvrent une autre carte (par exemple ta carte de borne) dans une fenêtre, sans quitter la carte Système Solaire. Chaque bouton apparaît comme une tuile en haut. Dans l'éditeur visuel : **Cartes liées** → *Ajouter* → un nom, puis la configuration de l'autre carte. En YAML :

```yaml
linked_cards:
  - name: Borne
    card:
      type: custom:biwaire-borne-card
      # … la configuration de l'autre carte, comme dans son propre éditeur
```

L'autre carte doit être installée dans Home Assistant. Elle reste branchée en direct et se ferme avec la croix ou en touchant à côté.

## Petit smartphone en portrait

Sur un petit écran de smartphone tenu à la verticale (moins de 600 px de large), chaque tuile ouvre sa fenêtre au centre de l'écran, comme dans la carte Energy Scene : titre en capitales, texte agrandi, fond assombri, et on la ferme avec la croix ou en touchant à côté. Sur tablette et sur ordinateur, rien ne change.
