## Tech Stack
* Language: C#
* Platform: .NET 10
* UI: Console application

## Solution / Project Layout
* `GratitudeJournalProject/GratitudeJournalProject.sln`
* `GratitudeJournalProject/GratitudeJournal/GratitudeJournal.csproj`
* `Program.cs`: app entry point
* `ConsoleUI.cs`: menu and interaction flows (UC1, UC2, UC3, UC4)
* `DataManager.cs`: validation, sorting, load/save orchestration, reminder configuration
* `Domain.cs`: domain models (`GratitudeEntry`, `ReminderSettings`)
* `FileSaver.cs`: file read/write helper


## Runtime Data
* Data file path: `GratitudeJournalProject/data/entries.txt`
* One line per entry with delimiter format:
`date||gratitude1;;gratitude2;;gratitude3||notes||createdAtUtc`

* Reminder settings path: `GratitudeJournalProject/data/settings.txt`
* Reminder settings format:
`enabledFlag||HH:mm`


## Implemented Use Cases and FR Mapping
### UC1: Create a gratitude entry
* FR1.1 New entry form: `ConsoleUI.ShowCreateEntry()`
* FR1.2 Save entry: `DataManager.AddEntry() + SynchronizeEntries()`
* FR1.3 Validate entry: `DataManager.ValidateEntry()`

### UC2: View past entries
* FR2.1 History list: `ConsoleUI.ShowHistory()`
* FR2.2 Sort entries by date: `DataManager.GetEntriesSorted(bool newestFirst)`

### UC3: Edit or delete a past entry
* FR3.1 Open existing entry: `ConsoleUI.ShowEditDeleteMenu()` and entry open flow in `ShowHistory()`
* FR3.2 Edit entry: `ConsoleUI.EditEntry()` + `DataManager.UpdateEntry()`
* FR3.3 Delete entry: `ConsoleUI.DeleteEntry()` + `DataManager.DeleteEntry()`

### UC4: Daily reminder to add a journal entry
* FR4.1 Configure reminder time: `ConsoleUI.ShowReminderSettings()` + `DataManager.ConfigureReminder()`
* FR4.2 Trigger notification: `ConsoleUI.CheckAndTriggerReminder()` + `DataManager.ShouldTriggerReminder()`
* FR4.3 Open current date on click/tap (console equivalent): `ConsoleUI.ShowCreateEntryForDate()` from reminder prompt


## Build and Run

From repository root:

    cd GratitudeJournalProject
    dotnet restore GratitudeJournalProject.sln
    dotnet build GratitudeJournalProject.sln
    dotnet run --project GratitudeJournal/GratitudeJournal.csproj


## Iteration 2 Scope Notes
* Implemented: UC1, UC2, UC3, UC4.
* Not implemented yet: UC5.
* No automated tests yet.
