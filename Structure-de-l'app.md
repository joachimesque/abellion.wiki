## Les routes

### index

Contenu dynamique. C’est la page principale de l’app.

### a-propos, comment, pourquoi

Contenus statiques affichés sur des pages prérendues.

## L’app

L’app est définie dans le module MealCounter. Le module contient un index et des sections.
Selon l’état de l’app, une ou plusieurs de ces sous-sections sont affichées.

- `Settings.svelte` affichée en solo pour modifier les réglages
- `Calendar.svelte` élément principal de l’app, affichée par défaut quel que soit le mode
- `PreviewResults.svelte` élément secondaire de l’app en mode Aperçu (`mode: 'preview'`)
- `TrackResults.svelte` élément secondaire de l’app en mode Suivi (`mode: 'track'`)
- `TrackSuggestions.svelte` élément secondaire de l’app en mode Suivi (`mode: 'track'`), il ne rend rien si l’algo de suggestions n’a rien à montrer

## Les stores

Légende

- Bloc "database" : store primaire
- Bloc "data" : store dérivé d’un ou plusieurs stores
- Bloc "decision" : décision d’après un ou plusieurs stores
- 🗃 : store stocké sur une clé `localStorage`

```mermaid
graph TD
    mode[("mode 🗃")]
    rollingCalendar[("rollingCalendar 🗃")]
    startDate[("startDate 🗃")]
    mealRules[("mealRules 🗃")]

    cyclesHistory[/"cyclesHistory 🗃"/]
    cyclesTally[/cyclesTally/]
    cycleCalendar[/cycleCalendar/]
    cycleStartDate[/cycleStartDate/]
    selectedMeals[/selectedMeals/]

    subgraph mode Suivi
        mealRules --> cyclesTally
        startDate --> cycleCalendar
        startDate --> cycleStartDate --> cycleCalendar

        subgraph Analyse de l'historique
            cyclesHistory --> cyclesTally
            cyclesHistory -.-> cyclesHistory
        end
    end
    rollingCalendar --> cycleCalendar

    selectedMeals --> cyclesHistory

    mode --> modeSelector{{check mode value}}
    modeSelector -- track: cycleCalendar --> selectedMeals
    modeSelector -- preview: rollingCalendar --> selectedMeals
    cycleCalendar --> modeSelector
    rollingCalendar --> modeSelector
    rollingCalendar -..-> rollingCalendar
```

### stores primaires

#### `mode`

Simple texte, accepte `preview` (mode Aperçu) ou `track` (mode Suivi).

Enregistré dans une clé de `localStorage`.


#### `rollingCalendar`

Utilisé dans les deux modes.

Objet de type calendrier contenant (14 * 2 - 1) clés. Chaque clé représente un jour, contient un booléen `is_today` qui indique si c’est la date du jour courant, et une liste `selection` contenant la valeur sélectionnée pour chaque repas, ou `null` si ce repas n’a pas été sélectionné.

Ce calendrier est centré sur le jour actuel (précédé par (14 - 1) jours et succédé par (14 - 1) jours). Il est regénéré à chaque ouverture de l’app, en fonction de l’objet récupéré de `localStorage`.

```json
{
  "2022-08-13": {
    "is_today": false,
    "selection": ["vegetarian", null]
  },
  …
}
```

Enregistré dans une clé de `localStorage`.

#### `startDate`

Utilisé en mode Suivi.

Objet Date du début de l’enregistrement. Défini lors du passage au mode Suivi.

Enregistré dans une clé de `localStorage`.

#### `mealRules`

Utilisé en mode Suivi.

Objet “somme de menus par cycle” qui représente les choix de menus. Il comprend une clé par type de repas, et à chaque clé est affecté un entier qui représente le nombre de repas possibles au cours du cycle.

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

Enregistré dans une clé de `localStorage`.

### stores dérivés

#### `selectedMeals`

Utilisé dans les deux modes.

Objet “somme de menus par cycle” (voir `mealRules`) qui garde en mémoire la sélection pour le calendrier du mode en cours. Mis à jour lors de la mise à jour du calendrier actif selon le mode (`rollingCalendar` en mode Aperçu, `cycleCalendar` en mode Suivi).

#### `cycleStartDate`

Utilisé en mode Suivi.

Objet `Date` calculé à partir de la durée du cycle (14) et la date de début du suivi `startDate`, c’est la date de début du cycle actuel, qui contient le jour actuel.

#### `cycleCalendar`

Utilisé en mode Suivi.

Objet calendrier (voir `rollingCalendar`) pour un cycle de (14) jours qui débute le jour `cycleStartDate`.

#### `cyclesHistory`

Utilisé en mode Suivi, pour l’analyse de l’historique.

Objet mis à jour suite aux updates de `selectedMeals`. Il est composé d’une clé par cycle, chaque clé contient un objet de la dernière valeur de `selectedMeals` pour ce cycle.

Enregistré dans une clé de `localStorage`.

#### `cyclesTally`

Utilisé en mode Suivi, pour l’analyse de l’historique.

Objet mis à jour suite aux updates de `cyclesHistory`, en se basant sur `mealRules`. L’objet contient une clé par type de repas non végéta(l|r)ien. Chaque repas contient un statut, un compte des cycles améliorés, la valeur du cycle qui a eu l’amélioration la moins élevée pour ce repas, un une liste des comparaisons entre la règle et la sélection de repas pour les 4 derniers cycles.

```json
{
  "meat_1": {
    "status": "improved",
    "improvedCyclesCount": 4,
    "minimumImprovement": 3,
    "comparison": [
      5,
      3,
      6,
      4
    ]
  },
  …
}
```
