# Using taxreport.bg

[Български](user-guide.bg.md) | **English**

taxreport.bg is a Google Chrome extension that transfers prepared data into your annual tax return in the National Revenue Agency (NRA) portal. Instead of entering the values by hand, load a file and choose the appendices to fill. You can then review the entries and save them in the NRA portal.

Your data must already be prepared by a tax tool, service or other source that provides a compatible export. The extension **does not calculate taxes, sign your tax return or submit it**.

This guide covers version **1.0.0** and initial annual Article 50 personal income tax declarations for **2025**. The interface is in Bulgarian; the guide gives the on-screen labels with English explanations.

## Contents

- [What the extension does](#what-the-extension-does)
- [What you need](#what-you-need)
- [First steps](#first-steps)
- [Fill and confirm](#fill-and-confirm)
- [Work with existing data](#work-with-existing-data)
- [Clear data or replace it completely](#clear-data-or-replace-it-completely)
- [Select appendices in Part III](#select-appendices-in-part-iii)
- [Read statuses and progress](#read-statuses-and-progress)
- [Load or change a file](#load-or-change-a-file)
- [Connect to your declaration](#connect-to-your-declaration)
- [Stop and return to your work](#stop-and-return-to-your-work)
- [Troubleshooting](#troubleshooting)
- [Access to the extension](#access-to-the-extension)
- [Privacy and support](#privacy-and-support)

## What the extension does

The extension supports the appendices below. Before you start, check with your data source that the report is complete and the income is in the correct categories.

| Appendix | Data you can transfer |
| --- | --- |
| 5 | The two tables for transfers of rights, property and financial assets, and advance and final mandatory personal health-insurance contributions |
| 6 | Income from other sources, such as interest and compensation for lost profits, with payer details where required, plus mandatory personal health-insurance contributions and withheld tax |
| 8 | Shares and ownership interests, permanent establishment, fixed base, foreign property, dividends and liquidation distributions, and the other supported income subject to final tax |
| 9 | The three double-taxation-relief tables |
| 13 | Exempt income, income subject to final tax, inherited or gifted cash and property, restituted property, and income from gathering wild mushrooms and fruit. Part V excludes foreign-source income declared in Appendix 8. |

The health-insurance fields in Appendices 5 and 6 are for mandatory personal contributions under Article 40(5) of the Health Insurance Act (ЗЗО). The [JSON v1 reference](json-format.en.md#appendix-5) explains the conditions for these fields.

Complete any other appendices separately and provide the required supporting documents. Review the entire tax return before submitting it. The [JSON v1 reference](json-format.en.md) lists all accepted data in detail.

## What you need

- **Google Chrome 141 or later** with the taxreport.bg extension installed.
- **A prepared JSON v1 file for taxreport.bg, for the correct taxpayer and for 2025.** JSON is a format for exchanging data between programs; you do not need to edit the file or understand its structure to use it. The extension cannot load CSV, Excel or PDF files.
- Access to the [NRA portal](https://portal.nra.bg/home.html), with an initial Article 50 declaration for 2025 open for editing.

**Before filling, check the taxpayer and declaration type in NRA.** Corrective declarations are not supported or automatically identified, so check the type yourself. The extension rejects files for other years but cannot match a file to the selected taxpayer: the format contains no taxpayer name or identifier.

Install taxreport.bg from the Chrome Web Store, then open it from Chrome’s Extensions menu. You can pin its icon beside the address bar for easier access. For installation help, email **support@taxreport.bg**.

The extension first opens in Chrome’s side panel, beside the webpage. The control at the top switches between the panel and a popup. You can switch between them without losing your loaded file or progress during the current Chrome session. The version link at the bottom opens the release history.

You can use a file from any producer that follows the [JSON format](json-format.en.md). The [example file](../examples/example-tax-engine-2025.json) is an actual export from the taxreport.bg tax-reporting engine, generated using synthetic test inputs. It shows one possible export, rather than every accepted field. It is not a template for your own tax return.

## First steps

Screenshots illustrate the extension interface with sample data. The actions described are available in both the side panel and the popup.

To open the guide from the extension, select **„Ръководство“** (User guide) next to the version number at the bottom of the side panel or popup. The guide for your installed version opens in a new tab while any ongoing processing continues. The link is available even before you load a file or connect to a declaration.

### Get the file and open your declaration

In the program or service that prepared your tax data, download a **JSON export for the taxreport.bg extension** and save it on your computer. The filename may vary; check its stated purpose and the `.json` file extension.

Sign in to the NRA portal as usual. Select the taxpayer and open their **initial Article 50 declaration for 2025**.

### Connect the declaration

Open taxreport.bg from Chrome’s Extensions menu and select **„Свържи този таб“** (Connect this tab). The message **„Свързан с декларацията за 2025 г.“** (Connected to the declaration for 2025) shows the year read from the form. Also check the taxpayer’s name in NRA: only you can establish whether the file belongs to that person.

<img src="../images/first-use-f3e900371b399ab7ce080ee09ac2fd7c543026f6aea88ad2b3e579dff25c106e.png" width="486" alt="taxreport.bg initial screen with the „Свържи този таб“ (Connect this tab) button">

*Open the correct declaration in NRA, then select „Свържи този таб“ to connect it.*

### Load the file

Select **„Избери файл“** (Choose file) and open the prepared file. Read any analysis notice before continuing. See [analysis notices](#analysis-notices) for what to do.

Once the file loads, the extension lists the appendices it contains data for. **Loading the file does not change anything in NRA.**

<img src="../images/loaded-connected-ac86a9c1da75553cf8750cad513c60d9a160524cb07d8808ecaa11ff7f2c13af.png" width="486" alt="Loaded file in taxreport.bg with Appendix 8 expanded and controls for working with its data">

*Each appendix in the file is listed separately. Expand it to see its actions; Appendix 8 is expanded here.*

### Fill, review and save

1. Expand the appendix you want to start with and select **„Попълни“** (Fill). If it already contains data, the extension may ask [what to keep or replace](#work-with-existing-data). If it asks to select the appendix in Part III, see [what activation means](#select-appendices-in-part-iii).
2. Review the entries in the NRA form. When you are ready to save the appendix, select **„Потвърди“** (Confirm). For later appendices, you can also use **„Попълни и потвърди“** (Fill and confirm) to perform both steps in sequence.
3. Before signing and submitting, review **the entire tax return** in the NRA portal, including data outside the file and required supporting documents. Sign and submit separately in the portal.

## Fill and confirm

**Fill** transfers values into the form. **Confirm** saves the whole appendix in the NRA portal. You can fill and review the entries before confirming them. You submit the tax return separately in the portal.

Expand the appendix in the extension to see its controls. Hover over an icon to read its tooltip. After filling, the main button may change to **„Потвърди“** (Confirm), with **„Попълни“** (Fill) available through the adjacent icon.

| Your goal | Control and result |
| --- | --- |
| Enter data and review it before saving | **„Попълни“** transfers the appendix data after you decide what to do with existing values. It checks the entered values after filling. It does not confirm the appendix in NRA. |
| Save the current appendix | **„Потвърди“** confirms **the whole appendix**, including data not filled from the file. You can use it without filling first. |
| Enter data and save it straight away | **„Попълни и потвърди“** fills the appendix first. It proceeds to confirmation only if filling succeeds. |
| Process all appendices with data in the file | **„Попълни и потвърди всички“** (Fill and confirm all) asks you to approve the action with **„Започни“** (Start), then processes the appendices one at a time. Where needed, it asks what to do with existing data and selects the required appendices in Part III. It processes only appendices with data in the file. |

To report successful confirmation, the extension waits for NRA’s successful response, then checks the saved declaration for the appendix’s confirmed status. It does not compare each saved field with the file or the values before saving, or audit NRA’s calculations. Review the saved contents, including any values you kept or edited manually.

When the status is **„Променено ръчно“** (Changed manually), standalone **„Потвърди“** first asks **„Потвърди променените данни?“** (Confirm the changed data?). Continuing saves the values currently in NRA, including any that differ from the file.

<img src="../images/bulk-menu-20c26f0f852214e577459d6e92e1f3b8d932c0bc899cce97fd1143cb9d849d7d.png" width="486" alt="„Други общи действия“ (Other bulk actions) menu for appendices in the file">

*Bulk actions process the appendices with data in the file one after another.*

### Separate controls in Appendix 8

The [loaded interface](#load-the-file) shows the separate controls for **„Притежавани позиции“** (Held positions) and **„Дивиденти“** (Dividends). Each table has its own Fill button and trash icon when it is included in the file. These controls affect only that table.

The whole-appendix controls include all supported Appendix 8 data from the file, including groups without separate buttons. **Confirmation always saves the whole of Appendix 8**, including other values currently in it.

NRA has separate **„Акции“** (Shares) and **„Дялове“** (Ownership interests) tables. The extension labels the latter **„Дялови участия“** (Ownership interests).

## Work with existing data

Ordinary Fill preserves fields and tables that are not included in the file. If imported data differs from what is already in NRA, you will be asked how to proceed.

### When a table already contains data

Decide whether you want to add missing rows, add every row from the file again or replace the table:

| Choice | When to use it | Result |
| --- | --- | --- |
| **„Добави само липсващите“** (Add only missing) — default | You want to add what is missing | Keeps existing rows and adds only missing rows or missing copies of identical rows from the file. |
| **„Добави всички“** (Add all) | You deliberately want another copy of every imported row | Keeps existing rows and adds every row from the file, even if it is already present. This can create duplicates. |
| **„Замени редовете“** (Replace rows) | You want this table to contain only the file’s data | Deletes all existing rows in this table, including rows absent from the file, and inserts the file’s rows. |
| **„Отказ“** (Cancel) | You want to inspect or correct something first | Stops this action. Earlier changes may remain. |

The extension compares every editable cell without requiring rows to be in the same order. It also checks how many times each row occurs.

For example, the file has **two identical A rows**, while NRA has **one A row and a different B row**. Add only missing adds one more A and keeps B. Add all adds two more A rows and keeps B. Replace rows leaves only the two A rows from the file and removes B.

If the table matches the file exactly, the extension neither asks a question nor rewrites the table. A blank numeric cell and zero can sometimes count as equal because of the way NRA displays them. All other values, including text, are also compared. The comparison itself does not change the file or existing entries.

To avoid answering separately for each table, select **„Използвай този избор и за останалите таблици“** (Use this choice for the remaining tables). Your choice lasts until this action ends, including in other appendices during a bulk action. You choose again for the next action. Individual fields have their own separate choice.

<img src="../images/table-conflict-985bc919025bc7f762be1e8b35d2c453ae9b446a244d930a4549bda424dc6f0d.png" width="486" alt="Table-row choices: Add only missing, Add all or Replace rows">

*Choose whether to add to the existing rows or replace the entire table.*

### When an individual field differs

When an individual field differs, **„Запази текущата“** (Keep current) leaves its NRA value in place. **„Използвай от файла“** (Use from file) replaces it with the imported value. **„Отказ“** stops the action. If you ask the extension to remember this choice, it applies only to the remaining individual fields with different values during that action.

<img src="../images/scalar-conflict-8bfb33a8cac11ccd081fa1e8b3a4a9ed1fa584b2265d67ae78e6e6d3f1fa8a15.png" width="486" alt="Individual-field dialog with Keep current and Use from file choices">

*Keep the current NRA value or use the value from the file.*

### When the file contains blank values

Omitting data and explicitly leaving a value blank have different effects:

- A field or table that is not included at all stays unchanged during ordinary Fill.
- An explicitly blank field (`null` in JSON) requests clearing its value. If NRA contains a different value, the extension still asks you to choose. The number `0` means zero, rather than a missing value.
- An explicitly empty table is also covered by a remembered choice: **„Замени редовете“** clears it, while **„Добави само липсващите“** and **„Добави всички“** keep its existing rows.

If you keep some current values, not all the file’s data will be transferred. The appendix can then be successfully confirmed with those retained values. Review the result as well as the status.

## Clear data or replace it completely

Use these actions when you want to remove existing data. **Review everything that will be affected before proceeding. Deleted data is not restored automatically.**

### Clear without saving

The **„Изчисти“** (Clear) trash icon for an appendix removes **all editable data in that appendix**, including fields and tables absent from the file. If it already contains data, you must approve clearing it.

Clear removes the data, not the appendix itself. It does not change the Part III selection or confirm the appendix. The cleared state remains unsaved until confirmation. If you then select **„Потвърди“**, the cleared state is saved in the NRA portal.

The separate trash icons for **„Притежавани позиции“** and **„Дивиденти“** in Appendix 8 clear only their respective table. There is no standalone action to clear data from all appendices at once.

### Replace with the file’s data and save

Open the **„Други общи действия“** (Other bulk actions) arrow and choose **„Изчисти, попълни и потвърди всички“** (Clear, fill and confirm all). The **„Изчистване и замяна на данните“** (Clear and replace data) dialog lists the appendices to be processed.

If you continue, the extension clears all editable data in the first listed appendix, fills it from the file and saves the result in the NRA portal. It then repeats these steps for the next appendix. **Data absent from the file is removed from the listed appendices, and the replacement data is saved in the NRA portal.** Other appendices stay unchanged.

If you stop the action or it fails, earlier appendices may already be saved and the current one may be partly changed. There is no automatic return to the previous data.

<img src="../images/replace-warning-e15948e9b11086c7f5ef5635dbf380d471994874d8444907c860d0532637df29.png" width="486" alt="Warning before clearing and replacing data in the listed appendices">

*Full replacement removes data absent from the file, then saves the result.*

## Select appendices in Part III

In Part III of the declaration, you select the appendices you will use. The extension can make and save these selections with your approval. Its dialogs call this **activation**.

For an individual **„Попълни“**, **„Потвърди“** or **„Попълни и потвърди“**, you may choose **„Активирай“** (Activate) or **„Без активиране“** (Without activation). Activation opens Part III and saves your approved selection. **Unsaved changes in the current form may be lost when moving to Part III.**

Without activation, the extension attempts your original action if NRA allows access to the appendix. If it is locked, check the selection in Part III. An action can succeed with a warning that the appendix is still unselected.

Approving **„Попълни и потвърди всички“** or full replacement also allows the required selections in Part III for the appendices being processed. This applies even when the file contains only one appendix. Standalone **„Изчисти“** does not activate appendices.

### If NRA requires more appendices

If NRA requires additional appendices, the extension lists them and asks for separate approval with **„Активирай“**. During an individual action, **„Пропусни“** (Skip) continues without further activation. During a bulk action, **„Отказ“** stops before clearing or filling starts.

Approval for these additional appendices **only selects them in Part III**. It does not open, fill or clear them.

**NRA may save approved selections even when it reports an error.** The extension identifies the selections already saved; declining further activation does not remove them. Check Part III and resolve the NRA errors before trying again.

### If you confirm an appendix that is already open

If the appendix is already open and available for editing, standalone **„Потвърди“** may save it before making your approved selections in Part III. If activation fails or is stopped, read the message and check the result: the appendix itself may already have been confirmed successfully.

## Read statuses and progress

Each appendix’s status tracks your work **with the loaded file during the current connection to the declaration**. It describes the result of your actions; it does not establish that the tax figures are correct or the tax return is complete.

| Status | What it tells you |
| --- | --- |
| **„За попълване“** (Ready to fill) | The extension has not yet recorded a successful fill, clear or confirmation with this file and connection. NRA may contain earlier data or changes from an interrupted or failed attempt. |
| **„Попълнено“** (Filled) | All data supplied for this appendix in the file has been filled, but the changes are not yet confirmed. |
| **„Частично попълнено“** (Partly filled) | Only some of the supplied data has been filled. Read the action’s result message and inspect the form to find out why. |
| **„Изчистено“** (Cleared) | All sections shown for this appendix in the extension have been cleared, but the change is not yet confirmed. A whole-appendix Clear also removes data outside the file. |
| **„Частично изчистено“** (Partly cleared) | Some data has been cleared and some has not been processed. If the appendix also has filled sections, its overall status is „Частично попълнено“ (Partly filled). |
| **„Променено ръчно“** (Changed manually) | Your edits were detected after the extension’s work. The next confirmation saves the current values, which may differ from the file. |
| **„Потвърдено“** (Confirmed) | NRA responded successfully and the extension checked the appendix’s confirmed status in the saved declaration during this connection. It does not mean that every file value was transferred, that the tax is correct or that the tax return was submitted. |

Read the status alongside the message for your latest action. An appendix can keep an earlier **„Потвърдено“** status after a later attempt fails. It records the earlier successful save, not proof that your latest changes were saved.

Partial filling is not always an error. You may have chosen to fill just one table or keep some current values. Work may also have stopped before it finished. Check the action you chose, its result message and the data in NRA.

**„Без попълване от файла“** (Without filling from the file) means the appendix was confirmed without filling from this file, including after Clear. **„Някои части не са попълнени от файла.“** (Some sections were not filled from the file) means not all supplied data was transferred.

You can also confirm directly in NRA. If you have already used the extension to work on that appendix, it may detect the save and update the status. If you have not, confirming in NRA does not change its status from **„За попълване“** to **„Потвърдено“**.

<img src="../images/completed-c0f7450e40034e000ecfb85a5cee90cf6ee5bf644f35e1f42ac9d875180b5823.png" width="486" alt="Appendix showing „Потвърдено“ (Confirmed) status">

*„Потвърдено“ (Confirmed) records a successful NRA save. Review the saved contents and the whole tax return.*

### Progress while an action runs

The bottom of the extension shows the appendix being processed and progress by row. **„Подготовка…“** (Preparing…) and **„Проверка на потвърждението…“** (Checking confirmation…) are stages without a row count. **„Изчаква избор“** (Waiting for a choice) asks you to answer the displayed question. **„Спиране…“** (Stopping…) means you should wait for the action to stop.

Progress shows how far the current action has reached, rather than its final outcome. Once it ends, read the success, error or interruption message alongside the appendix status. An earlier successful step does not mean every later step finished.

<img src="../images/running-79f2970645a702df73b6faaee0fcc1c530edcd940f5438826318915e60083486.png" width="486" alt="Action in progress with a row count and „Стоп“ (Stop) button">

*Follow progress while an action runs, or request a stop.*

## Load or change a file

You can load a file either before or after connecting to the declaration. The [first steps](#load-the-file) explain how to load it. Loading checks and prepares the data without filling or saving anything in NRA. An accepted file with no data to fill may show **„Няма данни за попълване“** (No data to fill).

Invalid JSON, unsupported fields, invalid values or an unsupported year prevent the new file from loading. If you already have another file loaded, you can continue using it.

### Analysis notices

The program that prepared the file may report how many errors, warnings, items needing manual review or excluded inputs it found. The extension displays these counts; it does not perform the analysis itself. Return to the program or service that supplied the file for the detailed results.

| Notice | What to do |
| --- | --- |
| **„Грешки при анализа“** (Analysis errors) | The file is rejected. Correct the problems in the program that prepared the data, or ask the file’s supplier for a corrected file. |
| **„Провери резултатите от анализа“** (Review the analysis results), with warnings or items for manual review | Read the detailed results and assess each item. When you have completed your review, select **„Прегледах резултатите — продължи“** (I have reviewed the results — continue). This acknowledgement applies only to the loaded file. |
| A count of excluded inputs | Check which inputs were excluded and why. To finish loading, select „Прегледах резултатите — продължи“ in the review dialog. You can then work with the file. |
| No reported problems, or no analysis information | Check the report as usual. No notice, or a zero count, does not prove that all income is included or that the tax figures are correct. |

### Change or remove the file

Choose **„Смени файла“** (Change file) to load a different file. Appendix statuses return to **„За попълване“** (Ready to fill). If the extension detects unsaved changes, it warns you before continuing. Choose **„Остани тук“** (Stay here) to cancel the change and review or save your entries. **„Отхвърли промените и продължи“** (Discard changes and continue) allows the file change despite the risk of losing those edits.

The **X / „Премахни файла“** (Remove file) removes the loaded data and statuses from the extension immediately, without another question. The tab stays connected. **The data in your tax return and the original file on your computer remain unchanged.** You cannot change or remove the file while an action is running.

## Connect to your declaration

The connection determines which declaration the extension works with. To connect for the first time, follow [the first steps](#connect-the-declaration).

You do not need to open a particular appendix first. Once the declaration menu has loaded, you can start from **„Указания“** (Instructions); the extension will open the appendix it needs. If controls are unavailable, wait for the page to load and answer any NRA dialogs. The declaration must be open for editing. Before acting, the extension checks that it is still working with that declaration.

### Work with several tabs

**Open the connected declaration tab to start an action or answer a question from the extension.** Use „Към декларацията“ to return to it. An action already in progress can continue while you use another tab, and „Стоп“ remains available.

Switching tabs does not change the connected declaration. From another website, **„Към декларацията“** (Go to declaration) returns to the connected tab. From another NRA tab, **„Свържи този таб“** offers to change the connection, subject to your approval. The file stays loaded, but every appendix returns to **„За попълване“** (Ready to fill). You cannot change the connection while an action is running.

If you close the connected tab, or the extension detects that you have left the declaration, it stops work and disconnects. The file may stay loaded. Connect again before the next action, including after selecting a different taxpayer. After a reload, the extension may restore the connection if it verifies that the same declaration is open, but **it does not resume the interrupted action automatically**.

## Stop and return to your work

### Stop an action

Select **„Стоп“** (Stop) and wait. An NRA action that has already started, including a save, may finish before processing stops. **Data already entered, confirmed appendices and saved Part III selections are not undone.** Check what changed and what was saved in the NRA portal before continuing.

Use **„Стоп“** to stop work. Closing the panel or popup may leave an action running, including while you use another tab. Reopen the extension to check progress or stop it. Switching between panel and popup does not start another action.

Do not edit the NRA form while the extension is working. It protects the area it is processing from edits. Manual intervention, a changed form or declaration, or an unexpected field may interrupt the action.

### Unsaved changes and reloads

If the extension needs to open another part of the declaration, **„Възможни незапазени промени“** (Possible unsaved changes) warns that current edits may be lost. Cancel to stay and review or confirm them yourself. **„Продължи“** (Continue) allows navigation despite this risk. If an NRA dialog the extension does not recognize remains open, answer it in the portal.

Reloading the page interrupts the current action and discards unconfirmed Filled, Cleared and Changed manually statuses. When the connection to the same declaration is restored, previously confirmed appendices return to their last verified **„Потвърдено“** status. This can refer to a save before later unconfirmed edits; it does not mean those edits were saved. The other appendices return to **„За попълване“**. **The extension does not restore unsaved values or resume automatically.**

After a reload, NRA may show the last saved data. If a save was interrupted, check its result rather than assuming all changes were undone.

Restarting Chrome, or disabling, reloading or updating the extension, clears the current session’s data. Load the file and connect again.

### Continue after an error

1. Open the affected appendix in NRA and check which changes were actually saved.
2. Correct any errors NRA reports.
3. Start a new action in the extension. Ordinary Fill checks existing data again; **„Добави само липсващите“** helps avoid adding the same rows twice.

Before retrying **full replacement**, review all affected data: the action will clear the data in the affected appendices again. Stopping or failure does not automatically undo all changes.

## Troubleshooting

| What happens | What to check |
| --- | --- |
| You cannot connect, or see **„Тази страница не се поддържа“** (This page is not supported) | Open an initial Article 50 declaration for 2025 that is available for editing. Wait for it to load, answer NRA dialogs and select the correct tab. If already connected, use **„Към декларацията“**. |
| Access is restricted or the access check fails | Check your internet connection and read the displayed explanation. Update if required, or use **„Провери отново“** when available. See [access to the extension](#access-to-the-extension). |
| **„Неподдържана данъчна година“** (Unsupported tax year), or a year mismatch | Obtain a file for 2025 and open the supported declaration for that year. Editing only the year in the file does not make its data compatible. |
| **„Неподдържан файл“** (Unsupported file) | Contact the provider of the software that generated the file and ask them to check it against the [JSON format specification](json-format.en.md), including exact field names, complete rows and numeric values. Changing an Excel file’s extension to `.json` does not convert it. |
| **„Невалидно име на платец“** (Invalid payer name) | Correct the Appendix 6 payer name in the program that creates the file. It must meet NRA’s Cyrillic rules. The extension removes some punctuation and symbols, but does not convert Latin letters to Cyrillic. |
| Analysis errors or warnings | Review the detailed results at the file’s source. Request a corrected file if needed. Acknowledge the review only after checking the reported items. |
| An appendix is locked or activation fails | Check Part III and NRA’s message. Before trying again, check which selections have already been saved. |
| Filling stops while adding a row | Read the message and inspect the table. NRA may refuse a new row while keeping rows already added. There is no established maximum that applies to all tables. Check the result before retrying. |
| Fields are missing or changed; confirmation cannot be verified | Stop and inspect the form and NRA’s message. Visible values or a button press do not establish that data was saved. Contact support if the supported form remains unusable. |
| A file is loaded but no actions are available | Check for **„Няма данни за попълване“**, an unfinished analysis review, no connection, a different active tab instead of the connected declaration, another action in progress or an open NRA dialog. |

## Access to the extension

When you connect, the extension checks whether this version can be used. If an update is required, access is temporarily restricted or access has ended, it explains what to do next. The [license](../../license.en.md) sets out the terms of use.

You do not need an activation code, and there is no screen for entering one. Buying another taxreport.bg product includes extension access only if the offer explicitly says so.

If access is restricted, follow the displayed explanation. **„Провери отново“** (Check again) checks whether access is now permitted. After a successful check, you must still choose to connect yourself.

An online check is not needed every time you connect: the extension can temporarily use the last access rules it received. Once they expire, or if no rules are stored, you need an internet connection and a successful check. Refreshing the rules does not disconnect a declaration that is already connected. See the [privacy policy](../../privacy.en.md) for details.

## Privacy and support

The file is read and data is compared in your browser. The extension does not send tax files, identifiers or declaration content to taxreport.bg. Confirmation and saving may send data to NRA. Access rules are downloaded from GitHub without declaration data; GitHub receives the usual internet connection information.

Chrome keeps the loaded data, filename and progress for the current browser session. The extension does not add its own encryption. Closing the interface or disconnecting does not remove the file. **„Премахни файла“** clears the loaded data; uninstalling removes the extension’s storage. Both leave the original file and saved NRA data in place. Access settings that contain no tax data may remain stored locally after the session ends.

On supported NRA pages, the extension may observe form activity before you connect to the declaration. See the [privacy policy](../../privacy.en.md) for details.

For help, email **support@taxreport.bg**. Include the extension and Chrome versions, the action you chose, the displayed message and a short description of how the problem occurs. Do not send tax files, personal identifiers or screenshots containing sensitive data. If more information is needed, support will explain what to provide about the problem.

- [JSON v1 reference](json-format.en.md)
- [Example file with synthetic data](../examples/example-tax-engine-2025.json)
- [License](../../license.en.md) · [Privacy policy](../../privacy.en.md) · [Release history](../../CHANGELOG.en.md)
