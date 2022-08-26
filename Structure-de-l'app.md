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

```mermaid
graph TD
    mode[(mode (localStorage))]
    rollingCalendar[(rollingCalendar (localStorage))]
    startDate[(startDate (localStorage))]
    mealRules[(mealRules (localStorage))]

    cyclesHistory[/cyclesHistory (localStorage)/]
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
        end
    end
    rollingCalendar --> cycleCalendar

    selectedMeals -.-> cyclesHistory
    
    mode --> modeSelector{{check mode value}}
    modeSelector -- track: cycleCalendar --> selectedMeals
    modeSelector -- preview: rollingCalendar --> selectedMeals
    cycleCalendar --> modeSelector
    rollingCalendar --> modeSelector
```

### stores primaires

#### `mode`

Simple texte, accepte `preview` (mode Aperçu) ou `track` (mode Suivi).

Enregistré dans une clé de `localStorage`.


#### `rollingCalendar`

Utilisé dans les deux modes.

Enregistré dans une clé de `localStorage`.

#### `startDate`

Utilisé en mode Suivi.

Enregistré dans une clé de `localStorage`.

#### `mealRules`

Utilisé en mode Suivi.

Enregistré dans une clé de `localStorage`.

### stores dérivés

#### `selectedMeals`

Utilisé dans les deux modes.

Objet qui garde en mémoire la sélection pour le calendrier du mode en cours.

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

#### `cycleStartDate`

Utilisé en mode Suivi.

Objet `Date` calculé à partir de la durée du cycle (14) et la date de début du suivi `startDate`, c’est la date de début du cycle actuel, qui contient le jour actuel.

#### `cycleCalendar`

Utilisé en mode Suivi.

Objet calendrier (voir `rollingCalendar`) pour un cycle de (14) jours qui débute le jour `cycleStartDate`.

#### `cyclesHistory`

Utilisé en mode Suivi, pour l’analyse de l’historique.

Enregistré dans une clé de `localStorage`.

Objet mis à jour suite aux updates de `selectedMeals`. Il est composé d’une clé par cycle, chaque clé contient un objet de la dernière valeur de `selectedMeals` pour ce cycle.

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
