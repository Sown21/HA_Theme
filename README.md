# S_theme

Thème sombre et épuré pour Home Assistant : cards en dégradé, couleurs qui
changent selon l'état des entités, animations douces.

## Prérequis

- [card-mod](https://github.com/thomasloven/lovelace-card-mod) (HACS), chargé
  via `extra_module_url` dans `configuration.yaml`
- Pour certaines cards : `mini-graph-card`, `bar-card` (HACS)

```yaml
frontend:
  themes: !include_dir_merge_named themes
  extra_module_url:
    - /local/community/lovelace-card-mod/card-mod.js
```

## Installation (HACS)

1. HACS → menu ⋮ → **Dépôts personnalisés**
2. URL : `https://github.com/Sown21/HA_Theme`, type : **Thème**
3. Télécharger **S_theme**, puis lancer l'action `frontend.reload_themes`
4. Profil → Thème → **S_theme**

## Classes disponibles

À ajouter dans une card avec :

```yaml
card_mod:
  class: <classe>
```

| Classe | Card | Effet |
|---|---|---|
| `prise` | tile (switch) | lueur jaune quand allumé |
| `tempo` | tile (couleur Tempo) | teinte Bleu / Blanc / Rouge |
| `tempo-jours` | bar-card | barres arrondies animées |
| `climat` | mini-graph-card | teinte selon la température, nom et valeur sur une ligne, courbe pleine largeur |
| `solaire` | mini-graph-card | intensité selon la production |
| `meteo` | weather-forecast | animation réaliste selon la météo (voir [détail](#animations-météo)) |
| `aspirateur` | tile (vacuum) | couleur + animation selon l'état |
| `aspirateur-carte` | picture-entity (plan) | intégration du plan dans le thème |
| `volet` | tile (cover) | lames selon la position, défilement en mouvement, lumière du jour (reflet violet la nuit) |
| `chauffage` | tile (climate) | air chaud qui monte quand ça chauffe, éco vert (préréglage éco ou consigne ≤ 17 °C), clim givrée |
| `alarme` | tile (alarm_control_panel) | gris désarmée, orange armement / délai, bleu Absent, violet Nuit, rouge clignotant déclenchée (voir [Alarme](#alarme)) |

Des exemples complets sont dans le dossier [`exemples/`](exemples/).

## Dashboard d'exemple

[`exemples/dashboard.yaml`](exemples/dashboard.yaml) : une seule page pour
tablette (1280 × 800), en 3 colonnes. Météo, Tempo, production solaire,
lumières, caméras, aspirateurs, volets, climat, chauffage / clim et alarme.

À coller dans : tableau de bord → ⋮ → **Modifier** → ⋮ → **Éditeur de
configuration brute** (remplace tout).

Cards à installer en plus (HACS) :

- [layout-card](https://github.com/thomasloven/lovelace-layout-card) :
  placement des cards au pixel
- [button-card](https://github.com/custom-cards/button-card) : contrôles
  « Toute la maison », « Tous les volets », « Lumières »
- [mini-graph-card](https://github.com/kalkih/mini-graph-card) et
  [bar-card](https://github.com/custom-cards/bar-card) : graphiques et jours
  Tempo
- [Advanced Camera Card](https://github.com/dermotduffy/advanced-camera-card) :
  caméras (une en grand + miniatures, défilement automatique)

Pour piloter un seul volet : créer une liste déroulante (*Paramètres →
Appareils et services → Entrées*) nommée « Volet choisi », avec les options
indiquées en commentaire dans le fichier.

Les entités du fichier sont celles de la démo Home Assistant (marquées
`TEST`) : remplacez-les par les vôtres.

## Animations météo

La classe `meteo` choisit l'animation selon l'état de l'entité `weather` :

| État | Animation |
|---|---|
| `sunny` | soleil dans le coin, rayons qui tournent lentement, halo qui respire |
| `clear-night` | ciel étoilé qui scintille, étoile filante, clair de lune derrière l'icône |
| `partlycloudy` | soleil + nuages qui passent devant (la nuit : lune + nuages) |
| `cloudy` | nuages en relief sur 2 plans (parallaxe) |
| `fog` | voile laiteux + filaments de brume qui dérivent, plus denses au sol |
| `windy` | filets d'air par rafales + feuilles qui tournoient |
| `windy-variant` | vent + nuages poussés en arrière-plan |
| `rainy` / `pouring` | gouttes effilées sur 2 plans + éclaboussures (averse plus dense et rapide) |
| `hail` | pluie + grêlons qui tombent vite et rebondissent |
| `lightning` / `lightning-rainy` | éclairs ramifiés à rythme irrégulier, flash bleuté (+ pluie) |
| `snowy` / `snowy-rainy` | flocons ❄ qui tombent en se balançant |

**Jour / nuit** : l'animation suit le soleil de Home Assistant (`sun.sun`),
pas seulement la météo. Si l'intégration annonce `sunny` alors qu'il fait
encore nuit (en hiver, tôt le matin), on affiche la nuit claire ; et
`clear-night` en plein jour affiche le soleil. Sans l'intégration Soleil, le
mode jour est gardé.

**Gel** : Home Assistant n'a pas d'état « gel ». Il est déduit de l'attribut
`temperature` de l'entité (≤ 0 °C, ou ≤ 32 °F). Le givre se superpose à
l'animation de la météo, quelle qu'elle soit (soleil, nuages, brouillard, vent,
pluie, neige, orage…) : bordure cyan, bord givré qui respire et amas de
cristaux ❄ qui scintillent dans deux coins opposés.

Les animations respectent le réglage système « réduire les animations ».

Pour tester un état sans attendre la bonne météo : *Outils de développement →
États*, choisir l'entité `weather`, modifier l'état (et l'attribut
`temperature` pour le gel), puis « Définir l'état ».

## Alarme

Pensée pour l'alarme UniFi Protect avec matériel d'alarme (mode Global), qui
crée un panneau d'alarme **par profil**. L'alarme virtuelle
[`exemples/alarme_maison.yaml`](exemples/alarme_maison.yaml) les regroupe en
une seule, `alarm_control_panel.alarme_maison` :

- armer (Absent / Nuit) sans code, désarmer **avec code**, vérifié par
  Home Assistant (pavé numérique affiché automatiquement) ;
- passe « indisponible » si un panneau ne répond pas, au lieu d'afficher à
  tort « désarmée ».

Mise en place :

1. Dans `secrets.yaml` : `alarme_code: "0123"` (votre code, **obligatoirement
   entre guillemets** : sans eux, un code qui commence par 0 est lu en octal,
   `0123` devient 83, et le bon code est toujours refusé).
2. Copier le contenu d'`alarme_maison.yaml` dans `configuration.yaml`
   (s'il y a déjà une ligne `template:`, ne pas la répéter).
3. *Outils de développement → YAML* : vérifier la configuration, puis
   recharger les « Entités de modèle ».
4. La card : [`exemples/alarme.yaml`](exemples/alarme.yaml).

Les lignes marquées `TEST` utilisent l'alarme de la démo
(`alarm_control_panel.security`, code 1234) : remplacez-les par les panneaux
de vos profils UniFi.
