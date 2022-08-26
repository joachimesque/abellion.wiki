## `cyclesHistory`

[Structure de l’app : cyclesHistory](https://github.com/joachimesque/abellion/wiki/Structure-de-l'app#cycleshistory)

Objet “historique” contenant une clé par cycle passé, à chacune de ces clés est affecté un objet “somme de menus par cycle”. Le nom des clés de cycles est un encodage `YYYY-MM-DD` de la date de début du cycle.

```json
{
  "2022-08-13": {
    "vegan": 2,
    "vegetarian": 10,
    "meat_1": 4,
    "meat_2": 0,
    "fish_1": 3,
    "fish_2": 0
  },
  …
}
```


## `mealRules`

[Structure de l’app : mealRules](https://github.com/joachimesque/abellion/wiki/Structure-de-l'app#mealrules)

Objet “somme de menus par cycle”

```json
{
  "vegan": 2,
  "vegetarian": 10,
  "meat_1": 4,
  "meat_2": 0,
  "fish_1": 3,
  "fish_2": 0
}
```

## `mode`

[Structure de l’app : mode](https://github.com/joachimesque/abellion/wiki/Structure-de-l'app#mode)

String `"preview"` ou `"track"`.

## `rollingCalendar`

[Structure de l’app : rollingCalendar](https://github.com/joachimesque/abellion/wiki/Structure-de-l'app#rollingcalendar)

Objet "calendrier" contenant une clé par jour. Chaque jour contient un booléen `is_today` qui indique si c’est la date du jour courant, et une liste `selection` contenant la valeur sélectionnée pour chaque repas, ou `null` si ce repas n’a pas été sélectionné.

Le nom des clés de cycles est un encodage `YYYY-MM-DD` de la date de début du cycle.

```json
{
  "2022-08-13": {
    "is_today": false,
    "selection": ["vegetarian", null]
  },
  …
}
```

## `startDate`

[Structure de l’app : startDate](https://github.com/joachimesque/abellion/wiki/Structure-de-l'app#startdate)

Objet Date stocké sous forme d’entier correspondant au Date.time().

`1660293160382`
