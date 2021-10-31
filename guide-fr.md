# Les guides

Les guides sont décomposés en deux parties :
* les guides de classes
* les guides d'acts

Chacun d'entre eux peut faire l'objet de personnalisations.

## Le menu

![alt](guides1.png)

* 1 pour recharger la totalité des fichiers Json (tous les guides et plus)
* 2 Créer une copie du guide de classe actuel et demande à votre système de l'ouvrir pour vous permettre d'éditer.
* 3 Créer une copie du guide d'acts actuel et  demande à votre système de l'ouvrir pour vous permettre d'éditer.
* 4 permet de changer le guide de classe appliqué.
* 5 permet de changer le guide d'acts appliqué.

# Les Guides d'acts

Lorsque vous clonez un guide, le nouveau guide contient toutes les informations du guide source.

## structure du dossier
![alt](guides2.png)

Les dossier acts contiennent les images pour la navigation dans chaque zone. Le fichier guide.json à la racine contient la configuration du guide.

Le nom du dossier dans lequel se trouvent les fichiers n'a pas d'importance, même si la structure doit être dans le dossier **actsguides**

## structure du fichier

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
**identity.name**: nom du guide

doit être unique à l'ensemble des guides. Ne doit pas être "default". si vous le changez il faudra **recharger toutes les données** (Menu 1).

**acts.act** et **acts.zones.name** ne doivent pas être modifiés.
