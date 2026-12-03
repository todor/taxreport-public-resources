# Release history — taxreport.bg

[Български](CHANGELOG.bg.md) | **English**

The release history may include versions that are still awaiting review or publication on the Chrome Web Store.

## 1.0.0

Initial release of taxreport.bg for transferring prepared JSON v1 data into editable fields in Appendices 5, 6, 8, 9 and 13 of the Bulgarian annual personal income tax declaration under Article 50 of the Personal Income Tax Act for tax year 2025. The extension does not calculate taxes or submit the declaration.

### Filling and confirmation

- **Fill** transfers data for review, **Confirm** saves the whole appendix through NRA's confirmation, and **Fill & Confirm** combines both actions. You can also confirm existing data without a previous extension Fill.
- **Fill & Confirm All** opens and processes appendices containing report data in sequence, retaining the usual conflict choices. **Clear, Fill & Confirm All** provides full replacement: after explicit approval, it replaces all editable data in those appendices, including data absent from the file. Other appendices are preserved.
- For individual **Fill**, **Confirm** or **Fill & Confirm**, you can approve appendix activation or try without it where NRA allows. Bulk operations activate the report's required appendices after the initial approval. Other selected appendices are preserved; additional appendices required by NRA outside the approved scope need separate activation approval and are not filled or cleared.
- **Clear** removes all editable data in the selected appendix, including data absent from the file, with approval when data is present. Standalone clearing neither activates nor confirms. In Appendix 8, **Positions** and **Dividends** can be filled and cleared independently while preserving other data; confirmation always covers the whole appendix.

### Existing data and conflicts

- Ordinary filling preserves data absent from the file, fills empty fields and skips matching values without a prompt. When a value differs, compare the NRA and imported values and choose to keep the current value, use the imported value or cancel the operation.
- For tables, the default **Add only missing** preserves existing rows and adds only missing occurrences of each record. **Add all** preserves existing rows and adds every imported row, including duplicates, while **Replace rows** replaces all rows only in the selected table. Matching tables are not filled again and need no conflict prompt.
- Table choices and choices for differing individual fields can independently apply to remaining conflicts in the current operation, including bulk processing. They do not carry over to the next operation.

### Files, views and progress

- Load the file before or after connecting to the declaration. Whole-file validation rejects invalid or unsupported data, unknown fields and blocking errors. Warnings and manual-review findings require acknowledgement; counts of excluded data are also shown when supplied in the file.
- When loading Appendix 6, punctuation and symbols disallowed by NRA are removed from payer names. Letters and digits are neither removed nor transliterated; unsupported letters where Cyrillic is required, or a name left empty after cleanup, block the whole file. The original file is unchanged.
- A summary shows the year, appendices and data to fill in compact expandable cards. Replacing the file starts with fresh results; removing it clears loaded data and results from the extension without deleting the original or NRA data.
- Progress shows the current appendix, table, stage and verified processed rows against the total. Results distinguish filled, cleared, confirmed, partial and manually changed data, as well as failed actions. **Stop** remains available while waiting for your choice.
- Popup and side panel share the file, results, ongoing operation and pending choices when switching, closing and reopening views. Your preferred view is remembered. Started work continues with the popup closed and while browsing other tabs; the panel lets you monitor and stop it.
- The extension stays connected to one verified declaration regardless of the active tab. **Return to declaration** takes you to the connected tab, where new actions can be started. Explicitly connecting another tab retains the file and resets results; it is unavailable during processing.
- Keyboard controls and a layout for narrow panels make review easier. Notifications leave the list in place, while progress and **Stop** stay visible when scrolling. First use opens the side panel; the installed version links to the version history in Bulgarian. **Ръководство** (User guide) opens the guide for the installed version in a new tab, initially in Bulgarian with a link to the English version.

### Data protection and compatibility

- Form editing is blocked during processing and while waiting for choices. A detected manual edit, reload, closure or navigation away from the connected declaration stops further writes. **Stop** interrupts at the next safe opportunity; earlier changes and saves may remain, with no automatic rollback, retry or resume.
- After a verified reload of the same declaration, the file, connection and last verified saved statuses are retained. Unsaved values and unfinished operations are not restored.
- A warning about unsaved edits before file replacement or extension-driven navigation to another appendix helps avoid losing them. Manual changes to processed data are marked and require approval before standalone **Confirm**. Filling checks entered values; confirmation retains NRA validation and reports success using NRA's response and a fresh reading of saved state. Open NRA dialogs pause actions until fresh verification. Confirmation does not certify tax correctness or an exact match with the file; review saved data before submitting.
- Files are processed locally without being sent to taxreport.bg or external processing services. Filling transfers the relevant values into the NRA form; loaded extension data is cleared when the browser restarts.
- Only original declarations for tax year 2025 are supported. Amending declarations are unsupported and are not detected automatically; files for other years are rejected. Chrome 141 or later is required.
- The first connection requires an online check that the installed version is authorized; later connections can also work offline with a valid check from the last 72 hours. A version below the required minimum, suspended automation or ended free access blocks new connections with an explanation and an option to recheck. A new check does not interrupt already connected work.
