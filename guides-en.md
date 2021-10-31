# The guides

The guides are broken down into two parts:
* class guides
* act guides

Each of them can be personalized.

For all guides and for Helpers:
* Image files can be png or jpg.
* Information is refreshed using **reload all data** (Menu 1)

## The menu

![alt](guides1.png)

* 1 to reload all Json files (all guides and more)
* 2 Create a copy of the current class guide and ask your system to open it for you to edit.
* 3 Create a copy of the current act guide and ask your system to open it for you to edit.
* 4 changes the applied class guide.
* 5 allows to change the applied act guide.

# Acts Guides

When you clone a guide, the new guide contains all of the information from the source guide.

## Folder structure
![alt](guides2.png)

The acts folder contains the images for navigation in each area. The guide.json file at the root contains the guide configuration.

The name of the folder in which the files are located does not matter, although the structure must be in the **actsguides** folder

## File structure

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
**identity.name**: name of the guide, which will be displayed in the menu. Must be unique to all act guides. Must not be "default". If you change it you will have to **reload all the data** (Menu 1).

**acts.act** and **acts.zones.name** should not be changed.

**image, altimage** and **note** can be changed at your guide.

# Class guides
When you clone a guide, the new guide contains all of the information from the source guide.
## Folder structure
![alt](guides3.png)

The guide.json file at the root contains the guide configuration. Each image corresponds to the progression during each act. The file is of the form **tree-#.(png|jpg)** where # is the number of the act.
The recommended size is 564px x 410px.

The name of the folder in which the files are located does not matter, although the structure should be in the **classguides** folder

## File structure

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
**identity.name**: name of the guide, which will be displayed in the menu. Must be unique to all class guides. Must not be "default". If you change it you will have to **reload all the data** (Menu 1).

**gears**: Virtually matches one piece of armor. For example:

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

**gears.notes** will be displayed on the side of the coin.
**gears.chasses** color chart (blue|green|red|white)

The **shopping list** will calculate itself.
