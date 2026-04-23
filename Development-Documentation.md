## Tech Stack
* Language: C#
* Platform: .NET 10
* UI: Console application
* Testing: xUnit (`dotnet test`)

## Solution / Project Layout
* `GratitudeJournalProject/GratitudeJournalProject.sln`
* `GratitudeJournalProject/GratitudeJournal/GratitudeJournal.csproj`
* `Program.cs`: app entry point
* `ConsoleUI.cs`: main menu routing and orchestration
* `EntryUI.cs`: entry-related UI flows (create/view/open/edit/delete/search/filter)
* `ReminderUI.cs`: reminder/settings UI flows
* `ConsoleHelpers.cs`: shared console utility helpers
* `DataManager.cs`: validation, sorting, search/filter logic, load/save orchestration, reminder configuration
* `Domain.cs`: domain models (`GratitudeEntry`, `ReminderSettings`)
* `FileSaver.cs`: file read/write helper

## Test Project Layout
* `GratitudeJournalProject/GratitudeJournal.Tests/GratitudeJournal.Tests.csproj`
* `DataManagerTests.cs`: core logic tests for entries/reminders/search/filter
* `FileSaverTests.cs`: file persistence helper tests
* `DomainTests.cs`: domain model constructor/property tests
* `ConsoleHelpersTests.cs`: console helper input tests
* `EntryUITests.cs`: create/delete/search-filter UI flow tests
* `ReminderUITests.cs`: reminder settings/trigger UI flow tests
* `TestWorkingDirectoryScope.cs`: test helper for isolated temp working directories
* `ConsoleIoScope.cs`: test helper for console input/output redirection

## Runtime Data
* Data file path: `GratitudeJournalProject/data/entries.txt`
* One line per entry with delimiter format:
`date||gratitude1;;gratitude2;;gratitude3||notes||createdAtUtc`

* Reminder settings path: `GratitudeJournalProject/data/settings.txt`
* Reminder settings format:
`enabledFlag||HH:mm`

## Implemented Use Cases and FR Mapping
### UC1: Create a gratitude entry
* FR1.1 New entry form: `EntryUI.ShowCreateEntry()` / `EntryUI.ShowCreateEntryForDate()`
* FR1.2 Save entry: `DataManager.AddEntry() + SynchronizeEntries()`
* FR1.3 Validate entry: `DataManager.ValidateEntry()`

### UC2: View past entries
* FR2.1 History list: `EntryUI.ShowHistory()`
* FR2.2 Sort entries by date: `DataManager.GetEntriesSorted(bool newestFirst)`

### UC3: Edit or delete a past entry
* FR3.1 Open existing entry: `EntryUI.ShowHistory()` and `EntryUI.ShowEditDeleteMenu()`
* FR3.2 Edit entry: `EntryUI.EditEntry()` + `DataManager.UpdateEntry()`
* FR3.3 Delete entry: `EntryUI.DeleteEntry()` + `DataManager.DeleteEntry()`

### UC4: Daily reminder to add a journal entry
* FR4.1 Configure reminder time: `ReminderUI.ShowSettings()` + `DataManager.ConfigureReminder()`
* FR4.2 Trigger notification: `ReminderUI.CheckAndTriggerReminder()` + `DataManager.ShouldTriggerReminder()`
* FR4.3 Open current date on click/tap (console equivalent): `ReminderUI.CheckAndTriggerReminder()` calling `EntryUI.ShowCreateEntryForDate()`

### UC5: Search or filter entries
* FR5.1 Keyword search: `EntryUI.ShowSearchFilterMenu()` + `DataManager.SearchEntries()` keyword filter
* FR5.2 Date range filter: `EntryUI.ShowSearchFilterMenu()` + `DataManager.SearchEntries()` date filtering + `DataManager.IsValidDateRange()`
* FR5.3 Combined filters: `EntryUI.ShowSearchFilterMenu()` + `DataManager.SearchEntries()` combined keyword and date range filtering

## Build, Run, and Test

From repository root:

    cd GratitudeJournalProject
    dotnet restore GratitudeJournalProject.sln
    dotnet build GratitudeJournalProject.sln
    dotnet test GratitudeJournalProject.sln
    dotnet run --project GratitudeJournal/GratitudeJournal.csproj

## Iteration 3 Scope Notes
* Implemented: UC1, UC2, UC3, UC4, UC5.
* All planned functional requirements are now implemented.
* Automated tests are included and pass with `dotnet test`.
