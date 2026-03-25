## Overview
This version supports:

* UC1: Create a gratitude entry
* UC2: View past entries

The app is console-based and stores entries locally so they remain available after restart.

This user guide applies to release v1.0.0 installed from the GitHub release zip (CS690-GratitudeJournal-v1.0.0.zip).


## Main Menu
When the app starts, you will see:

    ==================== Gratitude Journal ====================

    Select an option:
    1. New Entry   2. View Entries   0. Exit
    >

* Enter `1` for UC1
* Enter `2` for UC2
* Enter `0` to exit


## UC1: Create a Gratitude Entry

### Goal
Create and save a gratitude entry for a date.

### Steps

1. From main menu, enter `1`.
2. Enter date in `yyyy-MM-dd` format, or press Enter for today.
3. App shows:
* `[New Entry - YYYY-MM-DD]`
* `What are you grateful for today?`
4. Enter up to 3 gratitude lines (prompt is `>` each time).
5. Enter optional notes (or press Enter to skip).
6. Confirm save at prompt:
* `[Save? Y/N] >`
7. If `Y`, entry is validated and saved.
8. Press Enter to return to main menu.

Success Message

    Entry saved! Press Enter to go back to the main menu.

If Not Saved

If you enter `N`, app shows:

    Entry was not saved. Press Enter to go back to the main menu.

If validation fails, app shows errors and returns to menu after Enter.

### Validation Rules

* Date cannot be in the future.
* At least 1 gratitude item is required.
* Maximum 3 gratitude items allowed.
* Each gratitude item must be 200 characters or fewer.
* Notes must be 500 characters or fewer.


## UC2: View Past Entries

### Goal

View previously saved entries and open one for details.

### Steps

1. From main menu, enter `2`.
2. Choose sort:
* `1` = Newest first (default)
* `2` = Oldest first
3. App displays:
* `[Recent Entries - Newest to Oldest]` or
* `[Recent Entries - Oldest to Newest]`
4. Each row appears as:
* `# 003 | 2026-03-01 | "First gratitude item"`
5. At prompt:
* `[Enter # to open entry, 0 to go back] >`
6. Enter an entry number to open full details, or `0` to return.


### Entry Detail View

When opened, app shows:
* Entry number
* Date
* All gratitude items
* Notes (if present)
* Saved timestamp (UTC)


### Notes

* If there are no saved entries, UC2 shows: No entries found.
* Data persists in local file storage between runs.



