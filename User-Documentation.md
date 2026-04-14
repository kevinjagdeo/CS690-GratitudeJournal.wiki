## Overview
This version supports:

* UC1: Create a gratitude entry
* UC2: View past entries
* UC3: Edit or delete a past entry
* UC4: Daily reminder to add a journal entry

The app is console-based and stores entries locally so they remain available after restart.

This user guide applies to release v2.0.0 installed from the GitHub release zip (CS690-GratitudeJournal-v2.0.0.zip).


## Main Menu
When the app starts, you will see:

    ==================== Gratitude Journal ====================

    Select an option:
    1. New Entry   2. View Entries   3. Edit/Delete Entry   4. Settings   0. Exit
    >

* Enter `1` for UC1
* Enter `2` for UC2
* Enter `3` for UC3
* Enter `4` for UC4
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


## UC3: Edit or Delete a Past Entry

### Goal

Open an existing entry, then update or delete it.

### Steps

1. From main menu, enter `3`.
2. App displays:
* `[Select Entry to Edit/Delete]`
3. Select an entry by number:
* `[Enter # to open entry, 0 to go back] >`
4. After opening, choose:
* `1. Edit entry`
* `2. Delete entry`
* `0. Back`

### Edit Entry Flow

1. Choose `1. Edit entry`.
2. App shows `[Edit Entry]` and allows updates to:
* Date
* Gratitude items
* Notes
3. Press Enter on a field to keep current value.
4. Updated entry is validated and saved.

Success Message

    Entry updated successfully.

If validation fails, app shows errors and does not save changes.

### Delete Entry Flow

1. Choose `2. Delete entry`.
2. Confirm at prompt:
* `Are you sure you want to delete this entry? [Y/N] >`
3. If `Y`, entry is deleted from storage.
4. If `N`, delete is canceled.

Success Message

    Entry deleted.


## UC4: Daily Reminder to Add a Journal Entry

### Goal

Allow the user to configure a reminder time and prompt them to create today’s entry when reminder is due.

### Steps

1. From main menu, enter `4`.
2. App opens:
* `[Reminder Settings]`
3. Options:
* `1. Configure reminder time`
* `2. Disable reminder`
* `0. Back`

### Configure Reminder Time

1. Choose `1`.
2. Enter time in `HH:mm` format (example: `21:30`).
3. If valid, reminder is enabled and saved.

Success Message

    Reminder configured.

If invalid time format is entered, app shows an error and does not save.

### Trigger Notification

When reminder is enabled and due, app shows:

    [Reminder]
    Time to write today's gratitude entry.
    Open today's entry now? [Y/N] >

### Open Current Date from Reminder

If user enters `Y` at reminder prompt, app opens a new entry flow directly for today’s date:
* `[New Entry - YYYY-MM-DD]`

This is the console equivalent of “open current date on click/tap.”


### Notes

* If there are no saved entries, UC2 shows: No entries found.
* Data persists in local file storage between runs.
* Reminder settings also persist between runs.
