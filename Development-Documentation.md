## Tech Stack
* Language: C#
* Platform: .NET 10
* UI: Console application

## Solution / Project Layout
* `GratitudeJournalProject/GratitudeJournalProject.sln`
* `GratitudeJournalProject/GratitudeJournal/GratitudeJournal.csproj`
* `Program.cs`: app entry point
* `ConsoleUI.cs`: menu and interaction flows (UC1, UC2)
* `DataManager.cs`: validation, sorting, load/save orchestration
* `Domain.cs`: domain model (`GratitudeEntry`)
* `FileSaver.cs`: file read/write helper


## Runtime Data
* Data file path: `GratitudeJournalProject/data/entries.txt`
* One line per entry with delimiter format:
`date||gratitude1;;gratitude2;;gratitude3||notes||createdAtUtc`


## Implemented Use Cases and FR Mapping
### UC1: Create a gratitude entry
* FR1.1 New entry form: `ConsoleUI.ShowCreateEntry()`
* FR1.2 Save entry: `DataManager.AddEntry() + SynchronizeEntries()`
* FR1.3 Validate entry: `DataManager.ValidateEntry()`

### UC2: View past entries
* FR2.1 History list: `ConsoleUI.ShowHistory()`
* FR2.2 Sort entries by date: `DataManager.GetEntriesSorted(bool newestFirst)`


## Build and Run

From repository root:

    cd GratitudeJournalProject
    dotnet restore GratitudeJournalProject.sln
    dotnet build GratitudeJournalProject.sln
    dotnet run --project GratitudeJournal/GratitudeJournal.csproj


## Iteration 1 Scope Notes
* Implemented: UC1 and UC2 only.
* Not implemented yet: UC3, UC4, UC5.
* No automated tests yet (planned for iteration 2).
