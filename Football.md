The aim is to expand the program that supports the "Weather Challenge" to also process a football statistic.

## Micro Iteration 1 - Add Modell

In this iteration, we create the model for the football records and fit the `Record` interface to the new id type `String`. As consequence, `TemperatureRecord` needed a slight adaption to the interface.
Furthermore, we added support for the new model in the `RecordFactory`.

Nevertheless, we started by implementing the test cases for creating a `FootballRecord`. Then create full model and make the adaptions as described above. Honestly, we also directly implemented the interface `Record` and related tests for the `FootballRecord` in this iteration.

We avoided to implement the `Record` interface as generic interface regarding the `getId()` interface to reduce complexity of the code.

**TLDR: Changes**
- add model for `FootballRecord`
- add support for `FootballRecord` to `RecordFactory`
- changed interface slightly: changed `getId()` from `int` to `String`
- implement interface `Record` for `FootballRecord`


```mermaid
classDiagram
    class TemperatureRecord{
        -id: int
        -minTemperature: int
        -maxTemperature: int
        -lowerTemperatureLimit: int
        -upperTemperatureLimit: int
        +TemperatureRecord(id: int, minTemp: int, maxTemp: int)
        -validateTemperatureLimits(minTemp: int, maxTemp: int) boolean
        -validateTemperatureValues(minTemp: int, maxTemp: int) boolean
        +getId(): String
        +getMinTemperature(): int
        +getMaxTemperature(): int
    }

    class FootballRecord{
        -team: String
        -goals: int
        -goalsAllowed: int
        +TemperatureRecord(id: int, minTemp: int, maxTemp: int)
        -validateGoals(goals: int, goalsAllowed: int) boolean
        +getId(): String
        +getGoals(): int
        +getGoalsAllowed(): int
    }

    class RecordFactory{
        +createRecord(id: int, minTemp: int, maxTemp: int) TemperatureRecord
        +createRecord(id: String, goals: int, goalsAllowed: int) FootballRecord
    }

    class Record{
        <<interface>>
        +getId() String
        +getDifference() int
    }

    class RecordReader{
        <<interface>>
        +readRecords(filepath: String, hasHeader:boolean) List<Record>
    }

    class CSVRecordReader{
        +readRecords(filepath: String, hasHeader:boolean) List<Record>
    }

    class RecordCollection{
        +RecordCollection(records: Record)
        +getRecordWithMinimalDifference() String
    }

    TemperatureRecord --> Record : implements
    FootballRecord --> Record : implements
    RecordFactory --> TemperatureRecord : creates
    RecordFactory --> FootballRecord : creates
    CSVRecordReader --> RecordReader : implements
    CSVRecordReader -- RecordFactory
    
    RecordCollection "1" *-- "n" Record
```

## Micro Iteration 2 - Integrate the model into the reader

Therefore, we slightly changes the interface. First, we decided that the header parameter makes no sense in our sample. Furthermore, we require now a type.

> Please note, that we usually would have added the type in the Task Weather. However, to show the refactoring steps in more detail. I decided to go with the most simple solution for Task Weather to expand it in this task.


**TLDR: Changes**  
- remove parameter `hasHeader` to `RecordReader`
- add parameter `type` to `RecordReader`
- adapt `CSVRecordReader`
  - add control structure for types `football` and `weather`
  - adapt to interface changes

```mermaid
classDiagram
    class TemperatureRecord{
        -id: int
        -minTemperature: int
        -maxTemperature: int
        -lowerTemperatureLimit: int
        -upperTemperatureLimit: int
        +TemperatureRecord(id: int, minTemp: int, maxTemp: int)
        -validateTemperatureLimits(minTemp: int, maxTemp: int) boolean
        -validateTemperatureValues(minTemp: int, maxTemp: int) boolean
        +getId(): String
        +getMinTemperature(): int
        +getMaxTemperature(): int
    }

    class FootballRecord{
        -team: String
        -goals: int
        -goalsAllowed: int
        +TemperatureRecord(id: int, minTemp: int, maxTemp: int)
        -validateGoals(goals: int, goalsAllowed: int) boolean
        +getId(): String
        +getGoals(): int
        +getGoalsAllowed(): int
    }

    class RecordFactory{
        +createRecord(id: int, minTemp: int, maxTemp: int) TemperatureRecord
        +createRecord(id: String, goals: int, goalsAllowed: int) FootballRecord
    }

    class Record{
        <<interface>>
        +getId() String
        +getDifference() int
    }

    class RecordReader{
        <<interface>>
        +readRecords(filepath: String, type: String) List<Record>
    }

    class CSVRecordReader{
        +readRecords(filepath: String, type: String) List<Record>
    }

    class RecordCollection{
        +RecordCollection(records: Record)
        +getRecordWithMinimalDifference() String
    }

    TemperatureRecord --> Record : implements
    FootballRecord --> Record : implements
    RecordFactory --> TemperatureRecord : creates
    RecordFactory --> FootballRecord : creates
    CSVRecordReader --> RecordReader : implements
    CSVRecordReader -- RecordFactory
    
    RecordCollection "1" *-- "n" Record
```

## Micro Iteration 3 - Call the programm for the football data set

We added a test case to run main using the `football.csv`.

