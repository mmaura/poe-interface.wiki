# Les guides

Les guides sont décomposés en deux parties :
* les guides de classes
* les guides d'acts

Chacun d'entre eux peut faire l'objet de personnalisations.

Pour l'ensemble des guides et pour les Helpers:
* Le fichiers images peuvent être png ou jpg.
* Les informations sont rafraîchies utilisant **recharger toutes les données** (Menu 1)

## Le menu

![alt](guides1.png)

* 1 pour recharger la totalité des fichiers Json (tous les guides et plus)
* 2 Créer une copie du guide de classe actuel et demande à votre système de l'ouvrir pour vous permettre d'éditer.
* 3 Créer une copie du guide d'acts actuel et  demande à votre système de l'ouvrir pour vous permettre d'éditer.
* 4 permet de changer le guide de classe appliqué.
* 5 permet de changer le guide d'acts appliqué.

# Les Guides d'acts

Lorsque vous clonez un guide, le nouveau guide contient toutes les informations du guide source.

## Structure du dossier
![alt](guides2.png)

Les dossier acts contiennent les images pour la navigation dans chaque zone. Le fichier guide.json à la racine contient la configuration du guide.

Le nom du dossier dans lequel se trouvent les fichiers n'a pas d'importance, même si la structure doit être dans le dossier **actsguides**

## Structure du fichier

```json
{
  "identity": {
    "name": "1635713005128",
    "lang": "fr",
    "game_version": 3.16
  },
  "acts": [
    {
      "actid": 1,
      "act": "Act I",
      "zones": [
        {
          "name": "The Twilight Strand",
          "image": [
            "none"
          ],
          "altimage": "Your nightmare lies ahead.",
          "note": "Vérifiez que le bon loot filter est activé. Suivez la côte et tuez Hillock. Entrez à Lioneye's Watch."
        },
        {...}
      ]
    },
    {...}
  ]
}
```
**identity.name**: nom du guide, qui sera affiché dans le menu. Doit être unique à l'ensemble des guides d'acts. Ne doit pas être "default". Si vous le changez il faudra **recharger toutes les données** (Menu 1).

**acts.act** et **acts.zones.name** ne doivent pas être modifiés.

**image, altimage** et **note** peuvent être modifiés à votre guide.

# Les guides de classe
Lorsque vous clonez un guide, le nouveau guide contient toutes les informations du guide source.
## Structure du dossier
![alt](guides3.png)

Le fichier guide.json à la racine contient la configuration du guide. Chaque image correspond à la progression au fur et à mesure de chaque act. Le fichier est de la forme **tree-#.(png|jpg)** ou # est le numéro de l'act.
La taille recommandée est de 564px x 410px.

Le nom du dossier dans lequel se trouvent les fichiers n'a pas d'importance, même si la structure doit être dans le dossier **classguides**

## structure du fichier

```json
{
  "identity": {
    "name": "1635714490523",
    "lang": "fr",
    "class": "Templar",
    "url": "https://www.pathofexile.com/forum/view-thread/2554248",
    "game_version": 3.16
  },
  "acts": [
    {
      "act": 1,
      "notes": "N'oubliez pas de faire The Tidal Island pour la avoir la <b>Quicksilver Flask</b>.<br>Essayez d'avoir des bases ES avec de la vie dessus, ainsi que quelques résistances. Les boucliers armor-ES sont également une bonne option en raison de leur résistance élémentaire implicite.",
      "gears": [
        {
          "name": "Sort principal",
          "gem_info": [
            {
              "name": "Smite",
              "note": "principal skill"
            },
            {
              "name": "Summon Holy Relic"
            }
          ]
        },
        {...}
      ]
    },
    {...}
  ]
}
```
**identity.name**: nom du guide, qui sera affiché dans le menu. Doit être unique à l'ensemble des guides de classe. Ne doit pas être "default". Si vous le changez il faudra **recharger toutes les données** (Menu 1).

**gears**: Correspond virtuellement à une pièce d'armure. Par exemple: 

![alt](guides4.png)
```json
{
  "name": "Herald of Purity",
  "notes": "",
  "gem_info": [
  {"name": "Herald of Purity"},
  {"name": "Melee Physical Damage"},
  {"name": "Minion Damage"},
  {"name": "Added Fire Damage"}
  ],
  "chasses": [
    "green",
    "blue"
  ]
}
```
**gears.notes** seront affiché sur le coté de la pièce.
**gears.chasses** tableau de couleurs (blue|green|red|white)

La **liste des courses** se calculera toute seule.
