# iDive for IBM i User Guide

**Desktop 1.1.5** is part of the iDive v2.0 Beta for macOS, Windows and Linux.
Use this guide from **Help → iDive User Guide** or [download the PDF](iDive-User-Guide.pdf).

Use a test system and replace MYLIB, MYSRC and PICKLES with your own names.

1. [First connection and query](#first-connection-and-query)
2. [Connections and ACS import](#connections-and-acs-import)
3. [Source and SQL Scripts Editor](#source-and-sql-scripts-editor)
4. [Source members and the Editor](#source-members-and-the-editor)
5. [Find and compare source members](#find-and-compare-source-members)
6. [Language associations and RPG III](#language-associations-and-rpg-iii)
7. [Saving source and change dates](#saving-source-and-change-dates)
8. [Finding changes and inspecting objects](#finding-changes-and-inspecting-objects)
9. [Object Explorer and source links](#object-explorer-and-source-links)
10. [Running SQL scripts](#running-sql-scripts)
11. [SQL and result rows](#sql-and-result-rows)
12. [Jobs and library lists](#jobs-and-library-lists)
13. [Command Entry](#command-entry)
14. [Compiling and building](#compiling-and-building)
15. [Compiler settings and commands](#compiler-settings-and-commands)
16. [Starting a 5250 session](#starting-a-5250-session)
17. [5250 keys and screen settings](#5250-keys-and-screen-settings)
18. [5250 watermarks and screen captures](#5250-watermarks-and-screen-captures)
19. [IFS files and archives](#ifs-files-and-archives)
20. [Spooled files](#spooled-files)
21. [Messages and active jobs](#messages-and-active-jobs)
22. [Printer configuration](#printer-configuration)
23. [Signature capture](#signature-capture)
24. [Troubleshooting and updates](#troubleshooting-and-updates)
25. [AI Agent Support](#ai-agent-support)

## First connection and query

### Connect to your IBM i

1. Choose the [desktop download](README.md#downloads) for your computer. Install the macOS app from the DMG, use the Windows MSI, or follow the instructions in the Linux archive. The iPad edition has a separate release schedule.
2. In Quick Connect, enter the host name, user profile and password. Choose the **Secure TLS** setting your administrator recommends. For a first test, leave Default Schema blank unless your site uses a particular schema.
3. Choose **Connect**. Check the active connection tab before you start typing. Each connection has its own jobs, open files and results.

If **Change Password...** fails, iDive displays the full error. **Try Again** returns you to the form with the current password filled in. Check it and enter the new password twice. **Cancel** stops the change. iDive sends another request only when you submit the form.

Errors in the status bar also appear in the lower-right corner for 10 seconds. Hover over a message to keep it visible or choose **×** to dismiss it.

### Run a read-only test

Open **Editor** and choose **Show SQL Scripts** if the working tab is hidden. Paste the statement below. Put the cursor inside it and click **Run**.

```sql
SELECT CURRENT SERVER AS SERVER_NAME,
       CURRENT USER AS USER_NAME
  FROM SYSIBM.SYSDUMMY1;
```

You should see one row in **Results**. The server value is the database name reported by SQL. It can differ from the connection label or partition name. If the output area is hidden, choose **Show Output Panel** on the connection row.

### Find the panels you need

Use **Settings → Startup Panels** to arrange the tabs along the bottom. Choose the **Start Up Panel** at the top to set which panel opens after you connect. A connection can specify its own startup panel. If that panel is hidden, iDive opens Editor if visible, otherwise the first visible tab.

Before sign-on, you can open **Session Log** and **Connections**, plus **Settings** when enabled. Editor appears after you connect or open a local file.

Under **User Class**, choose a starting layout or keep **Custom**. Existing installations start on Custom with their saved choices intact. **Power User** enables every panel, Editor feature and User Extra. Selecting Custom keeps the current choices. Changing an individual setting or moving a tab also switches the selection to Custom.

After sign-on, the two Developer layouts and Power User include **Connections** and **Settings**. The other user classes hide both. **Systems Admin** starts on Admin with Editor hidden.

### Customize the visible panels

In **Custom Configuration**, drag a panel name or use its up and down arrows to change the order. Use the switches to show or hide tabs. Changes take effect immediately and are saved for future launches. Hidden tabs keep their positions. Hiding **Session Log** leaves logging enabled.

**Enable Command Entry** is shared by all workspaces that have a command input. It has no separate bottom tab. The Developer, Systems Admin and Power User classes enable it. SQL User, Data Analyst and the two 5250 classes disable it.

For a terminal workstation, choose **5250 End-User** for just the terminal, or **5250 End-User with Print/Peripherals** to include the Peripherals tab. Use **User Extras** to add personal spooled files, the IFS home folder, personal messages, QSYSOPR messages or SQL Scripts. Choose **Done** to leave Settings if the layout hides that tab. On desktop, check a panel in **View** to show it and bring it forward. Uncheck it to hide it. These changes last for the current window. **Window** manages separate windows. On iPad, tap the gear on the bottom bar if Settings is hidden.

In Custom, **My Messages** and **QSYSOPR Messages** show the saved queues for the active connection or the profile selected in Quick Connect. Choosing a user class sets both switches globally. Changing one switch overrides just that choice for all connections. Choose **Use connection queues** to restore both choices from each profile.

### Choose Editor features

The **Editor** panel has two independent switches. Turn on **Editor** in **Custom Configuration** for source members, Source Explorer and the full Object Explorer. Turn on **SQL Scripts** in **User Extras** to work with SQL scripts. With only SQL Scripts enabled, the **Schemas** button opens tables, views and columns on demand.

The tab reads **Editor** whenever source editing is enabled and **SQL Scripts** in SQL-only mode. It stays hidden when both switches are off. The Editor row controls the shared tab’s position even in SQL-only mode.

Use the toolbar to open and close the explorers. iDive remembers each connection’s choices. To start with a specific panel state every time, choose it in **Connections → Startup Items**.

Editor and SQL Scripts changes take effect immediately without closing open documents. Personal folder and queue choices take effect the next time you connect. User Extras take priority over saved startup folders and queues while keeping the original connection settings. User Class controls the interface. IBM i authorities still govern access to the system.

The buttons beside the connection tabs follow the active panel. Hiding and showing the Editor Output Panel restores the tab you were using. In the Editor they control Source Explorer, the Output Panel and Object Explorer. In IFS Files the left button controls the folder list. In Spooled Files it controls the filters above the list.

## Connections and ACS import

### Connect when iDive opens

In **Connections**, select a saved connection and turn on **Auto-connect at Startup** at the bottom of the **Connection** group. This switch starts off. For unattended sign-on, enable **Save password** and save the password in the operating system’s credential vault. If the password is unavailable, Quick Connect waits for you to sign on.

Enable this for as many locations as you need. Each opens in its own connection tab, in saved list order. Use **Connections → Startup Items → Startup Panel** to choose what opens on each system. Make sure the panel is visible in **Settings → Startup Panels**.

Turn on **Primary Connection** just below the **Connection** group to bring that tab and its startup panel to the front. If another connection is primary, choose **OK** to switch or **Cancel** to keep it. Only connections with **Auto-connect at Startup** open automatically. If the primary connection isn't among them, the first startup tab stays active.

- **5250 workstation** — Choose **5250** as the startup panel. Under **5250 Sessions**, enable **AutoConnect** for each display you want to start, including displays on background connections. Leave **Bypass Signon** off to show the IBM i sign-on screen. Turn it on to request automatic sign-on where the host permits it.
- **Administrator** — Choose **Systems Admin** as the startup panel. In **Startup Items**, choose **Active View** below **Admin Views**. For example, choose **Active Jobs** on one system and **Job Scheduler** on another. The first time you open Admin on a connection, it loads that view with its configured filters. Later visits return to the view you last selected on that connection. **First listed view** follows the order of your list.

### Bring over an ACS display

1. Use **Connections → Import…** to select IBM Access Client Solutions display profiles with the `.hod` extension. Browse to their folder if they do not appear in the initial list.
2. Review the host, user, TLS, workstation ID, code page and AutoConnect choice. **User for blank entries** fills missing user IDs. Give each iDive connection a name that distinguishes its purpose.
3. Read **Notes** before importing. **Connection only** means the host profile can be created but the display settings could not be transferred. Check the workstation ID and code page.
4. Import the selected rows. Open the new connection and review **5250 Sessions**. Each imported display creates a new connection. Existing connections remain in place.

iDive imports workstation ID patterns, compatible code pages, display colors, text watermarks and Telnet port settings. Printer sessions, passwords, single sign-on settings, macros and certificates stay in ACS. **Bypass Signon** starts off.

### Set ports for this connection

Open **Connections → Security and Ports**. **Secure TLS** applies to host services. **Telnet TLS** applies to 5250 displays and printers. Leave it at `*TLS` to follow Secure TLS, or choose `*ON` or `*OFF` independently. With `*OFF`, Telnet traffic is unencrypted.

**Telnet Port** uses 992 with TLS or 23 without it when set to `*AUTO`. For a secure display on port 10992, choose `*ON` and enter `10992`. A port number alone does not enable TLS.

Expand **Server Port Assignment** to override individual host services. With `*AUTO`, iDive asks the Server Mapper and falls back to the standard port. An explicit port stays fixed even if you change TLS. Clear it to restore `*AUTO`. Save and reconnect. See [IBM i host requirements](HOST_REQUIREMENTS.md) for the port table.

### Move settings between computers

In **Settings**, find **Connections, Settings & History**. Choose **Save Connections and Settings to Host** on the original computer. On the other computer, connect to the same IBM i with the same profile and use **Import Connections and Settings from Host**. Import merges profiles and history. It replaces application settings but keeps local folder paths. Check the reported connections and 5250 session counts. Enter passwords separately.

To share your working script, choose **Host IBM i IFS and Local PC** in **Auto Recall**. The next chapter explains how to compare copies.

## Source and SQL Scripts Editor

The Editor status bar shows the active system and IBM i release on the right. The Output Panel opens with **Joblog**, **Command Entry** (when enabled) and **Results** in that order. Reopening the panel restores the last active tab.

### What is the SQL Script tab?

**SQL Script** is the connection’s working tab for SQL and CL. Use **Show SQL Scripts** or **Hide SQL Scripts** on the toolbar to open or close it. Your other source tabs stay open.

### Create a separate SQL script

1. Click **+** beside the Editor tabs to open **Untitled 1** or the next available number. The **+** in Source Explorer adds source files to the list.
2. Type or paste your SQL. To give the tab a name, right-click it and choose **Rename Tab…**. Try `Daily checks`.
3. Choose **File → Save As…**. Use **Save to scripts folder** for this connection’s local scripts, or **Save to my PC…** to pick your own folder and file name.

### What does iDive save automatically?

In **Connections → Auto Recall**, turn on **Recall Last SQL/CL Script** and choose a save location. iDive saves the working script on disconnect, reconnect or normal exit and restores it when you connect again. Use **File → Save** to save now.

| Save location | Where the working script goes |
| --- | --- |
| Host IBM i IFS and Local PC | The first connection to the host keeps a local copy and one in the `iDive` folder under your IBM i home directory. Additional connections to that host use local copies. |
| Local File (PC only) | iDive saves and restores the working script on this computer. |

Additional SQL tabs use local storage unless you choose a destination. **Auto Recall never writes your edits back to a source member or a named IFS file.** Use Save for those tabs.

### When the host and local copies differ

Choose **Copy From Host into new file/tab** to compare the two. **Copy From Host into iDive SQL Scripts** replaces the working text. **Ignore** keeps your text in place. To retrieve the host copy later, choose **Connections → Load Script from Host**.

## Source members and the Editor

**Settings → Editor → Editor Preferences → Highlight on Hover** shades the line under the pointer. Find and date search results use green highlighting.

### Load a member through Source Explorer

1. Show **Source Explorer** from the Editor’s connection row. Choose **Source members**. Enter `QRPGLESRC` in **Source File** and `MYLIB` in **Library**. Click **Refresh source member list**.
2. Use **+** to select more files. Enter `PICK*` in **Member**. Turn on **Group** to see **Filter Results** above the complete lists. Turn it off to filter each file separately.
3. Expand the file and double-click a member to edit it. For read-only access, right-click and choose **Browse**. If nothing matches, clear the filters and check the library.
4. Open another member and drag its tab to a split target to compare them. Drag tabs within a group to reorder them.

Use `*LIBL` to search every copy of `QRPGLESRC` in library-list order. Enter `PICKLES` in **Member** to show only files with matching members. Recall past **Filter** values from the field’s history.

**Source File** accepts names or prefixes such as `Q*`. Use `*ALL` only with a named library or `*CURLIB`. Each entry is checked separately, so `MYLIB/*ALL, QRPGLESRC` works with `*LIBL`.

### Open an IFS or PC file

Choose **IFS files** in Source Explorer and double-click a file. For a PC file, use **File → Open… → This computer**. The **Open** dialog also accepts an IFS path or a library, source file and member.

### Prompt, edit and save

Place the cursor on a CL command and press **F4**. The prompter opens in a separate tab. Review the parameters. Press Enter to return the formatted command to the member, or cancel to leave it unchanged. In CL source, **Shift+Enter** splits the current line.

Use **File → Save All** to save modified tabs on this connection. Check the Editor status line for errors.

### Copy a column of fixed-format RPG

Hold **Option** on Mac or **Alt** on Windows or Linux and drag across the field names. Copy, then click the upper-left destination cell in another member in the same window and paste. Spaces in the block overwrite existing characters. Text to the right stays in place. One **Undo** reverses the entire paste. For text from another application, use **Paste as Columns**.

## Find and compare source members

Click **Find Source Member…** beside **Member** in Source Explorer. The finder starts with the same library. To search your entire library list, use `*LIBL` and set **Source File** to `*ALL`. The Explorer filters stay in place.

From a source link in Object Explorer, **Find Source Member…** starts with `*ALLUSR`. Use `QRPGLESRC` for a quick search or `Q*` to widen it. Searching `*ALL` files in `*ALLUSR` can take a long time.

### Search by name

In this dialog, **Member** searches for an exact name. Use `PICKLES*` to include variants. Click **Find**. You can cancel while the search runs and use the results already returned. Check the status for skipped files or incomplete results.

### Read the results

**Member Created** and **Last Changed** describe the individual member. **Created By** shows the user profile that created the containing source file. **Created On** shows the system where that file was created. Neither identifies who added or changed the individual member. When you start from an object with a recorded source timestamp, **Timestamp Match** flags identical member change times to the second. A match is a useful clue, but does not establish that the source is identical.

Type in **Live Filter** in the header to narrow results across all columns as they arrive. The count shows how many members match. Press **Esc** in the filter to clear it without repeating the search.

### Work with the results

Select rows and choose **Edit**, **Browse** (read-only), or **Add to Source Explorer** above the results. Double-click a member to edit it. Select exactly two members to **Compare** their host copies. Right-click for actions on selected members or all results, or to copy a member link. **All** includes every member matching the filter, even beyond the rows currently displayed. It becomes available when the search ends.

Compare shows each member’s source change dates (SRCDAT) beside its line numbers when available. Only source text counts toward the differences. To compare another pair, reopen **Find Source Member…** with the same Explorer criteria. The last search, filter, sort order, scroll position and selected rows return for that connection. Choose **Find** to refresh the results from IBM i. Disconnecting clears the saved results.

**Add to Source Explorer** places the members under **Pinned Members** with their library and file names. Pins for a saved connection are stored locally and survive a refresh. Right-click a pin to unpin it or clear the group.

## Language associations and RPG III

### Use your own suffix or source type

If your shop uses `RPGLENC` for RPG IV include members, you can give them RPG IV editing features without renaming files or changing member attributes.

1. Open **Settings → Editor** and scroll to **Language Associations**.
2. Choose **+ Add New Language Association**. Enter `RPGLENC` in **Suffix or source type**.
3. Choose **RPG IV (RPGLE)** under **Language** and click **Add**. Open a member of that type or a file such as `prices.rpglenc` to check the result.

Only your custom entries appear here. They apply on this device regardless of case. Change a row’s language to revise it or choose **Remove** to restore automatic detection. Compiler selection still uses the actual source type.

### Built-in examples

The Editor and IFS Viewer recognize these names automatically. Perl, Python and PHP support covers syntax highlighting. You need a separate interpreter to run those scripts.

| Language | File suffixes or member types |
| --- | --- |
| RPG III | `RPG`, `RPG38`, `SQLRPG` |
| RPG IV | `RPGLE`, `RPGLEINC`, `SQLRPGLE` |
| Perl | `.pl`, `.pm`, `.perl` |
| Python | `.py`, `.pyw`, `.python` |
| PHP | `.php`, `.phtml`, `.php3`, `.php4`, `.php5`, `.php7`, `.php8` |

### Edit and compile RPG III

Use **Tab** and **Shift+Tab** to move between fixed fields. The guides follow the specification in column 6. On a C specification, the operation occupies columns 28–32 and the result field occupies 43–48. Use **Ref Files** to inspect F specifications. A member-only `/COPY` uses `QRPGSRC`.

For System/38 source, keep the member type `RPG38` or use the IFS suffix `.rpg38`. **Compile**, **Compile…**, **iBuild…** and **Auto Build** use the same `CRTRPGPGM` compiler as `RPG`. iDive marks the temporary member for an IFS compile as `RPG38` so the compiler sees the correct source type.

## Saving source and change dates

### Where will Save write my changes?

**File → Save** writes to the active tab’s destination. Open `MYLIB/QRPGLESRC(PICKLES)` and press **Cmd+S** on Mac or **Ctrl+S** on Windows or Linux to save back to that member.

**File → Save As…** changes the tab’s destination. After saving to your PC, Save updates the PC copy. To send edits back, choose **Save As… → Save to source member**.

| Destination | What to enter |
| --- | --- |
| Save to my PC… | Choose a folder and file name, such as `PICKLES.rpgle`. |
| Save to IFS | Enter the full path, such as `/home/USER/checks.sql`. |
| Save to source member | Enter the source file, library, member, source type and optional text description. Check the member option before saving. |

Use `*CREATE` for a new member. It fails if the member exists. `*REPLACE` **clears the member first.** Use `*ADD` only to append the entire tab after the existing records.

### See which lines changed

Right-click a member tab and choose **Show Source Change Dates**. This displays the IBM i change date (`SRCDAT`) beside each record. iDive tracks dates even when you hide them.

Unchanged lines keep their dates when saved to the same member, even if you insert lines above them. New or edited records get the IBM i date at save time. Undated lines stay undated until edited. In fixed-format source, leading spaces count. Trailing padding is ignored.

### Keep the dates when making a copy

- **Another member.** Use **Save As… → Save to source member** and enter a new member name. Unchanged lines keep their dates. To assign the current IBM i date to every line in a copy, right-click the tab, choose **Duplicate** and uncheck **Retain change dates** when saving.
- **PC copy.** When you save `PICKLES.rpgle` to your PC, keep `PICKLES_RPGLE_CHG_DATES.json` beside it. Move both together. Reopen the source in iDive to carry its dates back to a member. If another editor changes the text, iDive ignores the mismatched dates file.
- **IFS copy.** A plain IFS text file carries no per-record change dates. Use a duplicate member or the paired PC files when you need that history.

## Finding changes and inspecting objects

### Which lines changed last week?

1. Open an IBM i source member. Click the calendar with a magnifying glass beside **Find and Replace**. You can also choose **Find → SRCDAT** or right-click the source or date column and choose **Find by Change Date (SRCDAT)…**.
2. Choose **Between**. Enter `261221` and `261227` to find records changed from December 21 through 27, 2026, including both dates. You can also enter dates as `2026-12-21`. Two-digit years cover 1940 through 2039.
3. Choose **Find**. Use the arrows to step through matches. **Matches Only** hides other lines and keeps the original line numbers. This view is read-only. **Show All** or closing the search restores the full member. Saving always includes every line.

Use **On**, **Before**, **After**, **On or before** or **On or after** for a single date. Choose **Undated** for records without a date or **Unsaved changes** to review work in progress.

### Inspect or change a data area

Search for `*DTAARA` and choose **View Data Area…**. The dialog opens read-only. Select **Value** or **Hex** before choosing **Edit**. Resize the dialog for long values.

| Type | How to enter a value |
| --- | --- |
| Character | Short text is padded with blanks. In Hex, enter two digits for every byte. Some values can only be edited in Hex. |
| Decimal | Use a period for the decimal point. `Dec(7, 2)` allows seven digits, two of them fractional. |
| Logical | Choose 0 for false or 1 for true. |

**Save** updates the host and verifies the result. If someone else changed the data area, refresh and review the current value before trying again.

## Object Explorer and source links

### Check a field before you use it

Opening a source member keeps your selected Object Explorer tab. In **Ref Files**, filter by file type and use Search below Filters to find a field. **Data** includes physical and logical files. Use the file name and library for a quick jump, or use **+** to add a file explicitly. Open the file’s **Copy as** menu to generate RPG columns, SQL columns or a data structure. Use the key list for just the key fields.

Use **Ref Objects** to review files, programs, service programs, data areas and functions. The origin column distinguishes references found in source, the compiled object or both. Dynamic SQL can hide dependencies.

### Which service programs does a program use?

Open **Object Explorer → Objects**. Search for a program or service program and expand it. **Service programs** counts the visible bindings. An asterisk indicates omitted QSYS references. iDive hides the branch if no entries remain. Expand **Attributes** to check the creation system and IBM i version when available.

Expand a binding directory (`*BNDDIR`) to see its modules and service programs in entry order. This requires the `QSYS2.BINDING_DIRECTORY_INFO` table function.

### When was an object last used?

In **Object Explorer → Objects**, expand the object and then **Attributes** to see **Last used**. A date matching the local calendar day is marked **(Today)**. `NULL` means IBM i supplied no usable date.

### Copy a source member reference

In **Object Explorer**, right-click a source member link in the outline or table. **Copy Link** copies the displayed name, such as `DEVLIB/QRPGLESRC(ORDERS)`. **Copy Member Name** copies just `ORDERS`. Both work even if the original library is gone.

If the source has moved to another library, choose **Change Source Library**. After iDive finds the member, **Copy Link** uses the library shown on the updated link.

## Running SQL scripts

### Try two statements in one tab

Open **SQL Script** or click **+** for a separate script. Paste these two read-only statements. A semicolon ends each statement, so a query can span several lines.

```sql
SELECT CURRENT USER AS USER_NAME
  FROM SYSIBM.SYSDUMMY1;
SELECT CURRENT DATE AS RUN_DATE
  FROM SYSIBM.SYSDUMMY1;
```

1. Click inside the second query and choose **Run Selected**. Look for the date in **Results**.
2. Click inside the first query and choose **Run to End**. Both queries run in order.
3. Click inside the second query and choose **Run All**. Both run again, starting at the top.

### Choose how much to run

| Toolbar action | What runs |
| --- | --- |
| Run Selected | One complete statement at the cursor or the start of the selection. Highlighting several statements still selects just the first one. |
| Run to End | The current statement and the statements that follow it. |
| Run All | Every statement in the active tab, starting with the first. |

To run the current statement from the keyboard, enable **Ctrl+Enter** or **Ctrl+R** in Settings. Both shortcuts are off by default. On Mac use **Cmd** in place of **Ctrl**.

### Refresh and detach SQL results

Use **Refresh results** (the small play button beside Pin) to rerun the SQL
that produced the displayed result, including its original parameter values.
Moving the cursor or editing the script does not change what Refresh runs.
The filter stays in place. To run edited SQL, use **Run Selected** instead.

On desktop, **Detach results** opens a copy of the fetched rows in its own
window. The original **Results** tab stays available. You can refresh the
detached copy independently. Closing its window returns it as a pinned tab.
**Pin** keeps a copy in a tab from the start.

**Pivot View** displays each column as a row. It works on an unpinned
result with one through nine rows after all rows have loaded. Filtering a
larger result down to nine visible rows does not change this limit.

### Mix CL and SQL

Prefix a CL command with `CL:` and end it with a semicolon. For example, type `CL: DSPLIBL;` on its own line. Press **F4** on the command to prompt it. Accepting the prompt puts the command back in the script. You choose when to run it.

### Stop at a checkpoint

Put `STOP;` on a line by itself before a statement you want to review. A batch ends at STOP or the first failure. Check **Joblog** for messages. To continue, place the cursor in the next statement you want to execute and choose **Run to End**. Review what has already run before repeating a change.

## SQL and result rows

### Generate a query from a file

In **Object Explorer → Schemas**, expand a schema, then a table or view. Turn on **System names** if you prefer IBM i object names. The filter searches names and descriptions already loaded. Right-click a file and choose **Display Properties** for formats, keys and other available details.

Choose **Generate SELECT**. Review the SQL before clicking Run. For example, if the IBM sample file is installed, try this with SQL naming.

```sql
SELECT CUSNUM, LSTNAM, CITY, STATE
  FROM QIWS.QCUSTCDT
  ORDER BY CUSNUM
  FETCH FIRST 10 ROWS ONLY;
```

Double-click column names to insert them at the cursor with commas. Use the generation setting to choose where a whole statement goes.

| Choice | Destination |
| --- | --- |
| At Cursor | If the cursor is inside a statement, iDive inserts the new SQL after that statement and adds a missing semicolon. |
| At EOF | The end of the current SQL tab. |
| New Tab | A separate tab for each generated statement. |

Generated INSERT, UPDATE and MERGE statements are drafts. Check the target, parameter markers, source rows and matching keys. For UPDATE, test the intended condition in a SELECT before replacing the `WHERE 1 = 0` guard.

If you use manual transactions, issue `COMMIT` or `ROLLBACK` in the same job before disconnecting. Check the connection’s transaction settings before running changes.

### Read a wide result

Double-click a row to open **Row Details**. If double-click already opens a file, message or job, right-click and choose **Row Details…**. A focused row also accepts **Option+Return** on Mac or **Alt+Enter** on Windows and Linux. **Copy All** copies the displayed column names and values. Open large objects separately for their full contents.

## Jobs and library lists

### Which job should I change?

A single iDive connection can use several IBM i jobs. Each job has a current library, a library list and its own QTEMP. A command run in one job can succeed while a later operation in another job still cannot find the object.

| Where you make the change | What it affects |
| --- | --- |
| Editor → Change Library List | The active Editor job and the Source and Object Explorers. |
| Command Entry → Change Library List | Only the job selected in the Job list. |
| Editor → Change Library List → Compilers | Library list and SQL settings for compilation. |
| Editor → Compiler Settings | Compiler commands, options and IFS include paths. |
| 5250 command line | The interactive job for that display session. |

### Make a temporary change

1. Choose **Change Library List**. The dialog reads the current job values. To work from another list, choose a source under **Retrieve LIBL from…** and check the values before applying them.
2. Enter the **Current Library** and **User Library List**. Separate libraries with spaces, commas or Shift+Enter. Use `*CRTDFT` for no current library. SQL jobs also offer SQL Path and Default Schema.
3. Leave **Remember settings for this connection** off for a temporary change. Turn it on to save supported defaults for that job group. Choose **Apply**.

**Job Desc** reads a job description. **QSYSVAL** reads QUSRLIBL. Both leave the current library unchanged. **Explorers** asks which list to use if the two jobs differ.

### Share QTEMP with an SQL query

For CL in the Editor, look under **Connections → CL Support → CL Processing**. On supported releases, choose **SQL Job** and reconnect to run CL alongside SQL in that job. With a separate CL job, library changes and QTEMP objects stay there.

## Command Entry

### Run a command without editing your script

**Settings → Command Entry → Enable Command Entry** and **Startup Panels → Custom Configuration → Enable Command Entry** control the same switch. Turning it off immediately disables Command Entry for every connection, including the View menu and Copy to Command Entry. Joblog remains available. This switch does not restrict commands in the Editor or a 5250 session.

**Connections → Startup Items → Command Entry** controls whether the Editor opens with a Command Entry tab. The default, `*SETTINGS`, remembers your last choice for this connection and uses the User Class default on first use. Choose **On** or **Off** for a fixed startup choice, or `*LAST` to recall the last choice without the class default. Turning off Enable Command Entry overrides this preference without erasing it.

Choose **View → Command Entry** in the Editor, IFS, Spooled Files, Messages or Admin to open the command input. Choose it again to close it. You can also right-click the Output Panel button beside the connection tabs and choose **Command Entry** or **Show Command Entry**. Choose the **Job** before running a command. New connections start with CmdEntry.

1. Turn on **Auto Last** if you want to see newly created printed output. The green dot means it is on.
2. Type `DSPLIBL` and press **Enter**. In a server job, a display command may produce a spooled file. Auto Last opens the newest file from a successful CL command. SQL skips this check. **Last SPLF** opens the last listing on demand.
3. Type `CHGLIBL` with no parameters and press **F4** to inspect the selected job’s list. Cancel to leave it alone. Accepting the prompt puts the command back in the input area for review.

The status line shows a completion message or the first error. Click a message ID for details. Click an earlier command to retrieve it without running it. Right-click the command to copy its text, copy the job ID or open that job’s log.

**Restricted commands.** Command Entry and SQL Scripts block `PWRDWNSYS` and `ENDSYS` in CL, including either name in the `CMD` or `RQSDTA` parameter of `SBMJOB`. This check leaves 5250 sessions and ordinary SQL statements unchanged.

### Find a command

Type `WRKJOB*` and press F4 to list commands beginning with WRKJOB, including the exact name. Try `GO CMDWRK` for the WRK family. For an exact command without a wildcard, F4 opens its prompt. Finding a command does not make an interactive-only command usable in a server job.

| Key | Action |
| --- | --- |
| Enter / Shift+Enter | Run the input / add a line. |
| F4 / F6 | Prompt or find a command / open history. |
| F9 / F8 | Retrieve the previous / next command. |
| F10 | Display the selected job’s joblog. |

For CL, CALL or a single SQL SELECT, CREATE or DROP, you can also use **Copy to Command Entry** from the Editor. If the input area already contains text, insert before it, add after it, replace it or cancel. Review the draft before pressing Enter.

## Compiling and building

### Choose a compile action

Save your source first. Check the target object and library before running any compiler command. If you use a test library, confirm the resolved library behind `*CURLIB`.

| Action | When to use it |
| --- | --- |
| Compile (F7) | Use the default compiler for the active member. Replacement rules still apply. |
| Compile… (Shift+F7) | Prompt the compiler command and review its parameters. |
| iBuild… | Choose an iBuild script for a defined sequence of steps. |
| Auto Build… | Review the suggested steps for one member. |
| Auto Build All… | Review the open members together. Select the ones to build and check the order. |

### Review the build and locate errors

In an Auto Build plan, check each proposed command and use **F4** to change its arguments. Pay particular attention to module and bind steps. In a build dialog, `*CURRENT` leaves the job list alone. `*BUILD` applies Compiler Settings and allows a one-time override.

Open **Diagnostics** after the run. Click a message with a source location to jump to it. Use the compiler joblog for the rest of that build’s messages and **Last Spooled File** for its listing. A manually entered compiler command can also collect diagnostics when supported.

## Compiler settings and commands

### Prepare the compiler job

Open **Change Library List → Compilers** in the Editor. With **Use Editor Library List** on, iDive reads the main Editor job’s current library and user list at compile time. Turn it off to enter or retrieve a separate list. **Additional Compile-time Libraries** can go before or after either list. Existing entries keep their positions.

Under **SQL Processor Settings**, leave **Use Editor SQL Settings** on to follow the Editor defaults, or turn it off to supply a compiler SQL path and default schema. **OK** remembers the compiler choices for the connection. It leaves the running job alone. **Apply** on **Editor and Explorers** updates those jobs immediately. If you have edited both tabs, the second tab stays open for review.

### Customize compiler commands

Open the **Compiler Settings** gear and select **Compiler Commands**. Choose a source type and a command, such as CRTBNDRPG or CRTRPGMOD for RPGLE. Select **This connection** for a local override or **Application defaults** to change the default across connections. **Restore Default** removes the override at the selected level when you choose **OK**.

Use **Prompt (F4)** to edit parameters. Expand **Substitution Variables** for the available names or **Resolved Command Preview** to check the command before saving. Keep the source and target variables so the template works for other members. The CRTPGM template is shared across Auto Build rebinds. The preview uses example bindings. Review actual modules and service programs in Auto Build. Your own iBuild scripts retain their commands.

Under **Options → All Compilers**, choose whether to log compiler commands, when to replace existing objects and which library receives the output. **Target Release** defaults to `*CURRENT`. Choose `*PRV` for the previous IBM i release. iDive adds `TGTRLS` to supported compile and bind commands.

Under **SQL RPG Options**, choose the preprocessor level (`RPGPPOPT`) for SQLRPGLE. An explicit `TGTRLS` or `RPGPPOPT` in a command takes precedence over the corresponding setting. **IFS Include Paths** shows examples for each language.

## Starting a 5250 session

### Open your first display

1. Connect to IBM i, choose **View → 5250** if the tab is hidden, or click the **5250** tab. For future launches, enable **Settings → Startup Panels → 5250 display**.
2. Use the **Configuration** gear on a disconnected tab. To add a session, choose **+ → New Session…**. Give it a name such as Order Entry and select a display. For a first test, leave Workstation ID and Printer blank.
3. Choose **Save and Connect** to start immediately or **Save** to store the settings for later. **Connect Once** opens a temporary session without saving it. **Cancel** leaves your tabs unchanged. Sign on at the IBM i display if prompted.

**Display** and **Screen Size** work together. Choose **3477-FC (27x132)**, the default, for standard and wide screens. IBM i applications choose which size to use. Choose **3179-2 (24x80)** for standard screens only. Both support color. Changing either setting updates the other. For the two Japanese **5555-C01** options, you can change screen size while keeping your selected code page. Reconnect to apply a change.

Use the printer icon **Open Peripherals** on the 5250 toolbar to switch to that connection’s Peripherals panel. If the tab is hidden, the shortcut shows it for this window without changing your startup settings.

### Decide when to connect

| Switch | What it does |
| --- | --- |
| AutoConnect | Starts this session on the first visit to 5250, including automatic startup when 5250 is the connection’s startup panel. |
| Auto-Reconnect | Retries network failures after a display has connected. A normal host close ends the session. |
| Bypass Signon | Requests sign-on with the iDive profile when IBM i permits it. A host can still require manual sign-on. |

All three start off for new sessions. Retry delays are 2, 5, 10, 20 and then 30 seconds. **Cancel** stops retries. Buffered input is discarded. Check the job and screen before resuming work.

### Use more than one display

Connected tabs show the workstation and system, for example `COZDEV@COZSYS1`. Hover over a tab to see its saved name and connection status. Disconnected tabs show their saved names. The toolbar also shows the active system. Hover over the status line to see the screen size (24×80 or 27×132), Telnet port and TLS setting.

**Run the Same** opens a second session with similar settings. For predictable device names, `DEV*` requests DEVA, DEVB and so on. `DEV*==` adds two variable positions for name collisions. A resolved ID is limited to ten characters. To associate a printer, connect it in **Peripherals → Printers** first, then select it in the display configuration before you connect.

Drag tabs to rearrange them. Right-click a session tab to choose **Run the Same**, **Detach** or **Close Session**. These actions apply to the tab you clicked. Close a detached window to return the session to its original panel.

To finish, use `SIGNOFF` in the interactive job. **End Connection** disconnects one display and leaves its tab open. **Close Session** or **×** closes the tab as well. Saved configurations remain available under **+**, even when the panel reads **No session active**. The main **Disconnect** button closes every display on that connection, including detached ones.

## 5250 keys and screen settings

### Use familiar keys

| Default key | 5250 action |
| --- | --- |
| Enter | Send Enter to the host. |
| Numeric keypad Enter or Ctrl+Enter | Field Exit. |
| Numeric keypad + / - | Field Plus / Field Minus. |
| F1 through F12 | Send the corresponding function key. Add Shift for F13 through F24. |
| Esc / Shift+Esc | Attention / System Request. |
| Ctrl pressed and released alone | Reset. |
| Insert or the INS button | Toggle insert and overtype. |

Use the keyboard icon to change assignments. Select a key in the diagram or choose **Press a key…**, then choose its 5250 action. Mappings apply to all sessions on this device. Click a function-key label in host text to use it. **More…** advances a page when hotspots are enabled.

### Copy a rectangle

Drag across the display and copy with **Command+C** on Mac or **Ctrl+C** on Windows or Linux. Spaces inside the selection are preserved. Paste into the Editor as columns, or position the 5250 cursor in an input field and paste. Each new line begins in the same column on the next row. If any part would overwrite protected text, the whole paste is rejected. Press Reset and check the starting field.

### Make the display your own

**Settings → Telnet 5250** controls fonts, colors, cursors and keyboard type-ahead. The default buffer holds 64 keys. **X Input Locked** can mean a host wait or an input error. Read the message before pressing Reset, which clears pending keys.

For system-specific colors or a watermark, use **Connections → 5250 Shared Attributes**. The watermark identifies the original connection. After a nested TELNET or passthrough, verify the system on the host screen. Use **Clean Mode** to hide the upper toolbars. The key strip has a separate visibility button.

## 5250 watermarks and screen captures

### Identify the session

Use **Settings → Telnet 5250** for your usual watermark. For a different layout on one system, open **Connections → 5250 Shared Attributes** and choose **Customize**.

Choose the system name, user profile, connection name, host address, date or time. Select a corner and slope. **Scale** follows the screen font (0.5× to 10×, default 2.6×). The size shown comes from the last screen or the preview. **Points** sets a size from 8 to 96 pt. Both modes shrink long labels to fit.

The clock shows local time. **User Profile** identifies the iDive connection even if you signed on to the display with a different profile. After a Telnet hop, check the remote system on the host screen.

### Copy or save the full screen

Click the **5250** monitor icon to copy the screen. It starts in **Image** mode. Use its arrow and choose **Copy to Clipboard** → **Image**, **Text**, **HTML** or **MD (Markdown)**. Your choice copies the screen immediately. The checkmark shows which format the button will use next time on this device.

To save a file, use the arrow and choose **Capture screen as…**. Saving leaves your clipboard choice unchanged.

| Format | When to use it |
| --- | --- |
| Image (PNG) | Keep the exact screen appearance when pasting into a slide. |
| JPG | Save a compressed image to a file. |
| Text | Preserve fixed columns, blank rows and trailing spaces in UTF-8. The suggested file name includes the system and time. |
| HTML | Paste formatted text into apps that accept HTML or paste the source into a plain-text editor. Saved pages keep the background color inside the capture. |
| Markdown | Include a caption and a fixed-width text block in a report or issue. |

Images and HTML include a stamp such as `Captured: 2026-12-31 15:05:09  MYSYS` in the selected corner, even when the live watermark is off.

**Check the whole capture before sharing it.** It includes display rows and columns outside the visible window. Hidden fields, the cursor, selection, live watermark and iDive controls are omitted. To copy only part of the display, drag a rectangle and use the keyboard copy shortcut.

## IFS files and archives

### Find a file without scrolling

Choose **IFS Files → Go**, enter a folder such as `/home` and open it. Type in the filter. Pause or press Enter to apply it. Plain text searches displayed columns. Combine comparisons with spaces or commas. Every condition must match.

| Example | What you see |
| --- | --- |
| `name:pickles` | Names containing pickles. Use quotes around names with spaces. |
| `type=file nl>=25` | Files with at least 25 characters in the name, including the suffix. |
| `name=George size>50kb size<100k` | Matching files strictly between those sizes. K and KB are equivalent. |
| `type=dir` | Folders only. |
| `md=today cc=1208` | Entries modified today with CCSID 1208. Today uses your local date. |

To download several files at once, select the rows and drag from anywhere on a selected file row to Finder or Windows Explorer.

For an exact path, select rows and use **Copy Path**. **Copy Entry Name** omits the parent directories. **Copy for Paste** prepares a file operation. When dragging between IFS folders, hold **Option** on Mac or **Ctrl** on Windows or Linux to copy instead of moving.

By default, **Root I/O Access** is off. You can browse `/` and work inside named folders where authorized. Choose a subfolder before uploading.

### Inspect the contents

Use **Properties** to check suffix, CCSID and other attributes. In CSV Preview, adjust **Header Rows** when the first lines contain a company name or stacked headings. In Hex, click a byte to highlight its text equivalent. **Line Mode** keeps each record on one row and shows its CR or LF bytes.

### Work inside a ZIP

Choose **Open ZIP Directory** for a large archive. **Up One Folder** moves up within the ZIP and returns to the IFS list at its root. **Save to PC** extracts a local copy. After dropping files into a ZIP, review the directory and use **Save ZIP back** to update the host archive. **Discard Changes** abandons the edits.

## Spooled files

### Locate the right output

1. In **Spooled Files**, choose the user or output queue and request the list. A queue can contain output from multiple users. Your IBM i authority controls what you can see and change.
2. Check **Created By** and **System** beside **Output Queue**. Use the live name filter for a known file. Use **Full List Filter** to narrow the displayed rows by other values. Check the job number, user and spooled file number when several names match.
3. Right-click and choose **Properties…** to inspect the file. Check the output queue, status and data stream before deciding whether to view, move or release it.

### Read a listing

A **FIN** or **FINISHED** row can remain after the contents are gone. View skips these rows and opens the remaining files in your selection.

Open the viewer and choose **Background**. Auto follows the application theme. Greenbar, solid colors and **Select…** give you other paper choices. In page layout, the area outside the paper keeps the application theme.

For a report with images or overlays, try the available page or image view. A `*USERASCII` file can contain a PDF or printer instructions. Check the content before sending it to another destination.

### Change a file without losing track of it

| Action | Effect |
| --- | --- |
| Hold / Release | Prevent printing or allow the writer to pick up the file. A released file may print immediately. |
| Move | Send the file to another output queue. |
| Save (Peripherals → Printers) | Keep the file after printing. In Spooled Files, use Change properties… to set `SAVE(*YES)`. Download for a local copy. |
| Change properties… | Review the populated CHGSPLFA prompt. Run it to apply changes or cancel to leave the file alone. |

For a group operation, check the selected rows first. Changing a file’s queue or status can remove it from the filtered list. Clear the filter or check the destination queue before repeating the action.

## Messages and active jobs

### Copy messages from a joblog

Click the first message and Shift-click the last to select a range. Use Command-click on Mac or Ctrl-click on Windows or Linux to select individual messages. Right-click a selected message and choose **Copy row** or **Copy 18 rows**, for example.

**Copy cell** copies one value. The Joblog clipboard button copies selected rows in display order. With no selection it copies all visible loaded rows.

### Search Joblog or filter Session Log

In **Joblog**, type a phrase or message ID in **Search joblog**. Press **Enter** for the next match or **Shift+Enter** for the previous one. Matching text is highlighted while the surrounding messages remain visible.

For a connection problem, open **Session Log** and enter a host name or message in **Filter session log**. To see events from 9 a.m. onward, choose `>=`, select the local date and enter `09:00:00`. Choose `<=` for earlier entries or `=` for an exact second. Leave the time blank to compare whole days. **Clear log filters** restores the list. **Copy All** includes filtered-out entries.

### Investigate a message wait

1. Identify the job by its number, user and name. If a running command offers **View Joblog**, use it to find the inquiry and understand why the job stopped.
2. Open **Messages** and select the indicated queue. Many inquiries go to QSYSOPR, but writers can use another queue. If a **Reply…** dialog is available for the waiting job or printer, check its queue and message before proceeding.
3. Open **Message Details** to read the cause, recovery text and valid replies. Verify that the inquiry is still unanswered. Another operator or an automatic reply may already have handled it.
4. If authorized, send the appropriate reply once. Return to the job or writer and refresh its status. Avoid resubmitting the original command while it is still active.

### Find who else has a lock

Choose **View → Admin**, then **Active Jobs**. Right-click the job and choose **Display Job Locks**. Expand the object you want to investigate.

- **Locks by other jobs** retrieves the other jobs holding locks on that object. Use a job’s row menu to inspect its joblog, call stack or locks.
- **Record Locks** is available for file objects. Open it for current record information. A member lock alone does not establish that a record is locked.
- Compare the lock state and holder before contacting an operator. Several jobs can hold compatible locks at the same time.

### Inspect a job without changing it

Choose **Display Library List** to review the job’s search order. **Display Job QTEMP Objects** lists the objects IBM i exposes for that job. To investigate an old entry, refresh **Active Jobs** first and confirm the full job ID. The same job name can appear many times.

## Printer configuration

### Find your printers

Open **Peripherals → Printers** to connect an IBM i printer to local output. Your existing Printer Config entries are here. If the panel is hidden, enable **Peripherals** under **Settings → Startup Panels**. Use **Admin → Print Devices** for IBM i device descriptions, vary status, writers and messages.

### Set up a test destination

1. Select an existing configuration or use **+**. Enter a test printer and check the output queue. `*PRINTER` uses the printer name in QUSRSYS. If several queues match, choose the correct library.
2. Choose **Check printer & writer**. Review the device, writer and files in the queue. **My Spooled Files** opens a separate list for your profile.
3. Select an output mode and destination. Use a dedicated test queue with no pending production work. **Connect printer** and **Start print writer** can process ready output immediately.
4. Send one known test file. Verify the local result and refresh the queue. If the writer enters MSGW, read the inquiry and check the named message queue before replying.

| Output mode | Typical use |
| --- | --- |
| Standard | SCS reports and supported PDF output. |
| Host Print Transform | AFPDS output transformed by IBM i for a compatible destination. |
| ASCII Passthrough | Raw printer data for a compatible device. |
| SCS + Epson Transparency | Receipts containing printer control sequences. |

For Epson testing, choose a capture destination and set the capture folder. **Preview Epson Capture…** can combine several files for one receipt. Confirm physical output separately.

**Hold writer** pauses the running IBM i writer. **Release writer** resumes it. If a connection breaks during printing, verify what actually printed before releasing or resubmitting a file.

## Signature capture

### Try the on-screen pad

1. Connect to a test system and open **Peripherals → Signature Capture**. Choose **+ New configuration** and name it `Front counter`.
2. Keep **On-screen pad** and **Test only** selected. Choose **Test capture…**. Draw with the mouse or a touch screen. Try **Clear**, sign again and choose **Accept**.
3. Change the sample **Request values** and repeat. Test capture uses those values locally. It skips polling and delivery even when you have configured a real destination.

On Windows, the optional **Topaz LCD · SigWeb** adapter requires Topaz SigWeb on the same computer. Physical pad compatibility is still under test. Check pen alignment and button behavior before using a real queue.

### Connect a test transaction

Give each request a unique `REQUEST_ID`. Choose **Manual**, an SQL query or a dedicated IBM i data queue. Open **Variables** to see available names. Use `&REQUEST_ID` in prompts and paths and `:REQUEST_ID` in SQL.

| Destination | What to configure |
| --- | --- |
| IFS file | The default path is `/home/iDive/sigcap/&REQUEST_ID.bmp`. **MkDir…** can create missing folders. Capture never overwrites a file. |
| SQL BLOB | Use an INSERT with one `:SIGNATURE` marker for the image. Use a unique request ID to prevent duplicate rows. |
| IBM i program | Supply a qualified program name. Its image buffer holds up to 64,000 bytes. |

**Delivery → Image** defaults to 1-bit BMP. The 8-bit grayscale BMP uses 65,878 bytes, so use IFS or a large enough BLOB for that format. JPG, GIF and PNG are also available.

**Capture…** can write to the host when you accept. Use **Start monitor** only after testing. Leave **Remove after successful save** off unless iDive is the sole consumer of a dedicated queue or key. If delivery is uncertain, check the destination before retrying.

## Troubleshooting and updates

### Start with the symptom

| What happened | What to try |
| --- | --- |
| A panel is missing | Choose it from View. To keep it visible, enable it under Settings → Startup Panels. |
| A member is missing under `*LIBL` | Try the explicit library. Review the Editor library list and the order of duplicate source file names. |
| No statement detected | Put the cursor inside the SQL statement or select just that statement. Check the preceding semicolon. |
| A CL command cannot find a temporary file | Check the selected job. A 5250 display, the SQL Editor and a compiler can have different QTEMP libraries. |
| The first query works but 5250 cannot connect | Ask your administrator to check Telnet and the selected TLS mode. Try a blank workstation ID. |
| A list stops loading more rows | Read the status line. If its cursor expired, refresh the list and reapply the filter. |

For service names, port numbers and connection checks, see [IBM i host requirements](HOST_REQUIREMENTS.md).

### Update a desktop installation

Use **Help → Check for Updates**. Save open work before restarting. For manual updates, use the [desktop releases](https://github.com/bobcozzi/IBMi-iDive/releases). On Windows, install the signed MSI and launch iDive from the Start menu. Check **Help → About iDive**. Replace shortcuts that still open an older portable copy.

The 1.1.x beta period runs January 1 through February 14, 2027, Chicago time. Updating within the beta keeps the same end date. Afterward, iDive remains usable, displays **Expired License** and checks for an update at each desktop launch.

### Report an issue

Use **Help → Report an Issue**. Include the app version, operating system, IBM i release, steps to reproduce, expected result and actual message ID. Remove credentials, host identifiers and customer information from text and images before posting.

## AI Agent Support

**AI Agent Support is off by default.** While it is off, iDive skips
agent detection, local model checks and setup prompts. To check for
installed agents, turn on **Enable AI Agent** in **Settings → AI Agent
Support** and choose **Apply**. You can then use **Check for installed
AI Agents** to review the list or check again after installing an agent.

Your agent may send questions, source and responses to its provider. Check
your organization's rules before sharing client code. iDive controls its
own interfaces. Review each agent's file, command and network permissions
separately, especially when choosing a trusted project folder.

1. Open **Settings → AI Agent Support** and turn on **Enable AI Agent**.
   Install and sign in to your chosen agent separately. Options include OpenAI Codex, IBM Bob Shell, Claude Code, GitHub Copilot, Google Antigravity and OpenCode. Leave paths blank for detection or enter absolute paths. You can also [add a local model](#add-a-local-model).
2. For Codex and Bob, leave **Trusted project** blank for an empty
   temporary folder. To use project instructions and skills, choose a
   trusted local folder. Both agents can access files there under their
   own permissions.
3. Choose **Apply**, then **Open AI Agent**. The speech bubble on the
   connection row also opens the panel. Drag its left edge to resize it.
   Use the diagonal arrow to detach or dock the same conversation.
4. Choose an agent. To share source, select an open IBM i member. Verify
   the system, library, file and member. **Share** starts a new conversation
   with a snapshot including unsaved edits and the editor's saved baseline.
   Each version can be up to 8 MiB. Switching tabs leaves the snapshot in
   place. Use **Reshare** to include later edits.
5. Try asking “What changed since I last saved this member? Show the lines
   that affect order entry.” Press Enter to send or Shift+Enter for a new
   line. Review each Bob read request before choosing **Allow once**.

### Retrieve a prompt or stop a reply

Use **Up** at the start of the input or **Down** at the end to move through earlier requests. Edit the retrieved text before sending.

While the agent is replying, click **Stop** or press **Esc** in AI Chat.
iDive puts the original text back in the input box and ignores any late
reply, including pending SQL edits. Keep typing while iDive waits for
the agent to stop. Send the corrected request when **Send** is available.
iDive tells the agent to disregard the interrupted request. Stop keeps
the conversation and member share open. It cannot recall information
already sent. If the agent does not acknowledge cancellation, iDive may
have to close the agent process and you may need to repeat earlier context.

For multiline source, turn on **Settings → AI Agent Support → Enter adds a
new line in AI Chat** and choose **Apply**. Use **Cmd+Enter** on Mac or
**Ctrl+Enter** on Windows and Linux to send. **Shift+Enter** always adds
a line.

### Choose a mode and limit access

The gear in the docked or detached AI Agent panel opens **Settings → AI
Agent Support**. Press it again to return to your previous panel. Changing agents
or permissions ends the conversation and revokes sharing. The panel stays open
unless you turn off AI Agent Support.

New chats start in **Ask**. Use **Available modes** in Settings to limit the
choices in the panel. Changing mode during a chat keeps the conversation.

| Mode | How iDive handles requests |
| --- | --- |
| Ask | Answers questions and generates examples. An explicit request to insert or replace SQL can edit the script by default. |
| Edit | Prepares code changes for review. Choose this mode to request SQL edits if you turned them off in Ask. |
| Agent | Works through a task in steps. For example, compare archived versions of a shared member, locate the first change that could explain a bug and suggest a fix. |

Under **Authorized Interfaces**, turn off **Share open source members**
to keep the member list, source and history private. Turning off **Editor
and SQL Scripts** also prevents iDive from inserting or replacing SQL.
External MCP sharing is read-only.

Under **SQL Permissions**, turn off **Allow explicit SQL edits in Ask**
to require a manual **Insert** in Ask. Turn off **Insert or replace SQL
in the Editor** to disable both automatic and manual insertion in every
mode. Turning off **Generate SQL** removes the SQL actions and instructs
the agent to avoid SQL. Free-form answers can still contain code.

No mode can run SQL or CL through iDive, monitor MSGW, or reply to a
message. Unavailable interfaces are disabled. These settings apply to
iDive tools. Check separate permissions for the agent's own tools and
project files.

### Add a local model

1. Turn on **Enable AI Agent** and choose **Apply**. Start your model
   server on this computer and make a chat model available.
2. Open **Settings → AI Agent Support → Local models**. Choose **+ Ollama**
   or **+ LM Studio** to fill in the server address. Choose **+ Other**
   to enter the local HTTP address of another OpenAI-compatible server,
   for example `http://127.0.0.1:8080/v1`.
3. Choose **Find models** and select a model under **Available**, or type
   its exact ID in **Model**. Discovery requests only the list of models.
   Give the profile a name such as **RPG helper** or leave it blank to
   use the model ID. Each profile needs a unique name.
4. Choose **Apply**, then **Open AI Agent**. Pick the **Local** entry in the
   agent list. Add as many profiles as you need. Choose **New chat** before
   switching agents. iDive remembers your last selection.

Local chat requires a server on this computer that accepts requests without
an API key. iDive does not install models. Check where your server processes
requests, since even a local server can forward them to another provider.
Each message includes earlier turns in this chat and, if you chose **Share**,
the member snapshot and saved baseline. Large members may exceed your model's
context size. Local models have no access to project files, tools or archived
versions through iDive. The history switch applies to Codex, Bob and MCP clients.

### Generate or insert SQL

Open the Editor on the desired connection. In the integrated AI Agent
panel, try one of these requests.

- “Generate SQL to list active jobs in QINTER.” Use **Copy SQL** or **Insert**
  beside the query. Generating alone leaves the script unchanged.
- “Create a query for QINTER and insert it into my active SQL script.”
  iDive inserts the query at the cursor or after the current statement.
  **Insert** keeps existing statements, including selected text.
- “Clear my existing SQL script and replace it with a query for active
  jobs in QINTER.” Check for **Replace entire SQL script** beside **Send**.
  iDive waits for one complete SQL block before replacing the script.
  One Undo restores the previous text. To use the query in the last
  reply, say “Replace my SQL script with that.”
- “Create and insert a query for QINTER into a new tab.” A **new script**
  also opens a separate SQL tab.
- “Create and insert a query for QINTER into a new source file member.”
  With Host Source Editor enabled, this opens an unsaved SQL member.
  Choose **Save** to specify the source file, library and new member name.
  The default is `*CREATE`.

Check the hint beside **Send** to see which destination iDive recognized.
Automatic insertion requires one SQL code block in the reply. You can
switch to 5250 or another panel while waiting. A brief notice appears
when the agent replies, and your keyboard stays in the current panel.
Leave the AI Agent panel open or detached. If you change the active
script, connection or target cursor, review the reply and use **Insert**
in the desired SQL script. Inserting SQL never runs it.

### Member history and external agents

**Allow access to local source member history** is off by default. Turn it on and
click **Apply** to include local history with every member you choose to
share. Only the currently shared member is accessible. For a regression,
ask which local revision first shows the suspect change. Archives can have gaps and a
local revision alone cannot prove which version was deployed.

To use another MCP client, open **MCP Server…**, select an open member and choose **Copy configuration**.
The clipboard contains a private access key and a command for a local stdio
MCP server. Paste it only into a trusted client. Adapt the configuration
format to that client if needed. Keep it out of version control.

**End sharing**, **New chat**, closing the panel or member, and disconnecting
the owning connection revoke access. Closing just the detached window docks
the panel. Changing agents or permissions ends the chat. Ending access cannot erase data
the agent already received. iDive exposes read-only member tools. The
agent's own permissions, tools and retention policies still apply.
