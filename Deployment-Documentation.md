## Prerequisites
* GitHub account access (to download release zip)
* .NET SDK 10 installed
* A terminal (macOS/Linux) or PowerShell (Windows)

Check SDK version:

    dotnet --version

## 1. Download Release Zip
1. Go to: `https://github.com/kevinjagdeo/CS690-GratitudeJournal/releases`
2. Open release tag `v3.0.0`
3. Download `CS690-GratitudeJournal-v3.0.0.zip` from Assets

Or click [this link](https://github.com/kevinjagdeo/CS690-GratitudeJournal/releases/tag/v3.0.0) and download the zip.

## 2. Extract Zip
Extract the zip to a local folder.

Example extracted folder:
* `CS690-GratitudeJournal-v3.0.0/`


## 3. Open Terminal in Project Folder
    cd CS690-GratitudeJournal-v3.0.0/GratitudeJournalProject


## 4. Restore and Build
    dotnet restore GratitudeJournalProject.sln
    dotnet build GratitudeJournalProject.sln


## 5. Run Tests
    dotnet test GratitudeJournalProject.sln


## 6. Run Application
    dotnet run --project GratitudeJournal/GratitudeJournal.csproj


## Successful Deployment Check
If deployment is successful, this menu appears:

    ==================== Gratitude Journal ====================

    Select an option:
    1. New Entry   2. View Entries   3. Edit/Delete Entry   4. Search/Filter   5. Settings   0. Exit


## Data Persistence
On first saved entry, the app creates:
* `GratitudeJournalProject/data/entries.txt`
* `GratitudeJournalProject/data/settings.txt`

Entries and reminder settings persist between runs.


## Troubleshooting
1. If `dotnet` command is not found, install .NET 10 SDK and restart terminal.
2. If restore/build/test fails, rerun:
* `dotnet restore GratitudeJournalProject.sln`
* `dotnet build GratitudeJournalProject.sln`
* `dotnet test GratitudeJournalProject.sln`
3. Make sure terminal is inside:
* `.../GratitudeJournalProject`
