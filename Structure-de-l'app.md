```mermaid
graph LR
    mode[(mode)]
    cyclesHistory[(cyclesHistory)]
    rollingCalendar[(rollingCalendar)]
    startDate[(startDate)]
    mealRules[(mealRules)]

    cyclesTally[/cyclesTally/]
    cycleCalendar[/cycleCalendar/]
    cycleStartDate[/cycleStartDate/]
    selectedMeals[/selectedMeals/]  

    subgraph track mode
    startDate --> cycleCalendar
    startDate --> cycleStartDate --> cycleCalendar
    subgraph history analysis
    cyclesHistory --> cyclesTally
    end
    end
    rollingCalendar --> cycleCalendar

    mealRules --> cyclesTally
    
    mode --> modeSelector{{check mode value}}
    modeSelector -- track: cycleCalendar --> selectedMeals
    modeSelector -- preview: rollingCalendar --> selectedMeals
    cycleCalendar --> modeSelector
    rollingCalendar --> modeSelector
```