# iDive for IBM i User Guide

**Desktop 1.1.3** is part of the iDive v2.0 Beta for macOS, Windows and Linux.
Use this guide from **Help → iDive User Guide** or [download the PDF](iDive-User-Guide.pdf).

Start with a read-only query. For the examples, substitute names from your test system for `MYLIB`, `MYSRC` and `PICKLES`.

1. [First connection and query](#first-connection-and-query)
2. [Connections and ACS import](#connections-and-acs-import)
3. [Source and SQL Scripts Editor](#source-and-sql-scripts-editor)
4. [Source members and the Editor](#source-members-and-the-editor)
5. [Saving source and change dates](#saving-source-and-change-dates)
6. [Finding changes and inspecting objects](#finding-changes-and-inspecting-objects)
7. [Running SQL scripts](#running-sql-scripts)
8. [SQL and result rows](#sql-and-result-rows)
9. [Jobs and library lists](#jobs-and-library-lists)
10. [Command Entry](#command-entry)
11. [Compiling and building](#compiling-and-building)
12. [Starting a 5250 session](#starting-a-5250-session)
13. [5250 keys and screen settings](#5250-keys-and-screen-settings)
14. [5250 watermarks and screen captures](#5250-watermarks-and-screen-captures)
15. [IFS files and archives](#ifs-files-and-archives)
16. [Spooled files](#spooled-files)
17. [Messages and active jobs](#messages-and-active-jobs)
18. [Printer configuration](#printer-configuration)
19. [Signature capture](#signature-capture)
20. [Troubleshooting and updates](#troubleshooting-and-updates)

## First connection and query

### Connect to your IBM i

1. Choose the [desktop download](README.md#downloads) for your computer. Install the macOS app from the DMG, use the Windows MSI, or follow the instructions in the Linux archive. The iPad edition has a separate release schedule.
2. In Quick Connect, enter the host name, user profile and password. Choose the **Secure TLS** setting your administrator recommends. For a first test, leave Default Schema blank unless your site uses a particular schema.
3. Choose **Connect**. Check the active connection tab before you start typing. Each connection has its own jobs, open files and results.

### Run a read-only test

Open **Editor** and choose **Show SQL Scripts** if the working tab is hidden. Paste the statement below. Put the cursor inside it and click **Run**.

```sql
SELECT CURRENT SERVER AS SERVER_NAME,
       CURRENT USER AS USER_NAME
  FROM SYSIBM.SYSDUMMY1;
```

You should see one row in **Results**. The server value is the database name reported by SQL. It can differ from the connection label or partition name. If the output area is hidden, choose **Show Output Panel** on the connection row.

### Find the panels you need

Use the tabs along the bottom to switch tasks. **View** shows or hides panels for this session. Use **Settings → Startup Panels** for future launches. **Admin** and **5250** start hidden. Look for **Systems Admin** and **5250 display** in the startup list.

The buttons beside the connection tabs follow the active panel. In the Editor they control Source Explorer, the Output Panel and Object Explorer. In IFS Files the left button controls the folder list. In Spooled Files it controls the filters above the list.

## Connections and ACS import

### Bring over an ACS display

1. Use **Connections → Import…** to select IBM Access Client Solutions display profiles with the `.hod` extension. Browse to their folder if they do not appear in the initial list.
2. Review the host, user, TLS, workstation ID, code page and AutoConnect choice. **User for blank entries** fills missing user IDs. Give each iDive connection a name that distinguishes its purpose.
3. Read **Notes** before importing. **Connection only** means the host profile can be created but the display settings could not be transferred. Check the workstation ID and code page.
4. Import the selected rows. Open the new connection and review **5250 Sessions**. Each imported display creates a new connection. Existing connections remain in place.

iDive imports workstation ID patterns, compatible code pages, display colors, text watermarks and Telnet port settings. Printer sessions, passwords, single sign-on settings, macros and certificates stay in ACS. **Bypass Signon** starts off.

### Set ports for this connection

Open **Connections → Security and Ports**. **Secure (TLS)** applies to host services. **Telnet TLS** applies to 5250 displays and printers. Leave it at `*CONNECTION` to follow Secure (TLS), or choose `*ON` or `*OFF` independently. With `*OFF`, Telnet traffic is unencrypted.

**Telnet Port** uses 992 with TLS or 23 without it when set to `*AUTO`. For a secure display on port 10992, choose `*ON` and enter `10992`. A port number alone does not enable TLS.

Expand **Server Port Assignment** to override individual host services. With `*AUTO`, iDive asks the Server Mapper and falls back to the standard port. An explicit port stays fixed even if you change TLS. Clear it to restore `*AUTO`. Save and reconnect. See [IBM i host requirements](HOST_REQUIREMENTS.md) for the port table.

### Move settings between computers

In **Settings**, find **Connections, Settings & History**. Choose **Save Connections and Settings to Host** on the original computer. On the other computer, connect to the same IBM i with the same profile and use **Import Connections and Settings from Host**. Import merges profiles and history. It replaces application settings but keeps local folder paths. Check the reported connections and 5250 session counts. Enter passwords separately.

To share your working script, choose **Host IBM i IFS and Local PC** in **Auto Recall**. The next chapter explains how to compare copies.

## Source and SQL Scripts Editor

In **Editor**, each connection has its own tabs for scripts, members and files. Check the active connection and source tab before running a statement or saving your changes.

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

### Load a member through Source Explorer

1. Show **Source Explorer** from the Editor’s connection row. Choose **Source members**. Enter `QRPGLESRC` in **Source File** and `MYLIB` in **Library**. Click **Refresh source member list**.
2. Use **+** to select more files. Enter `PICK*` in **Member**. Turn on **Group** to see **Filter Results** above the complete lists. Turn it off to filter each file separately.
3. Expand the file and double-click a member to edit it. For read-only access, right-click and choose **Browse**. If nothing matches, clear the filters and check the library.
4. Open another member and drag its tab to a split target to compare them. Drag tabs within a group to reorder them.

### Open an IFS or PC file

Choose **IFS files** in Source Explorer and double-click a file. For a PC file, use **File → Open… → This computer**. The **Open** dialog also accepts an IFS path or a library, source file and member.

### Check a field before you use it

In **Object Explorer → Files**, filter by file type. **Data** includes physical and logical files. Use the file name and library for a quick jump, or use **+** to add a file explicitly. Open the file’s **Copy as** menu to generate RPG columns, SQL columns or a data structure. Use the key list for just the key fields.

Use **References** to check the objects named in your source. Dynamic SQL can hide dependencies.

### Prompt, edit and save

Place the cursor on a CL command and press **F4**. The prompter opens in a separate tab. Review the parameters. Press Enter to return the formatted command to the member, or cancel to leave it unchanged. In CL source, **Shift+Enter** splits the current line.

Use **File → Save All** to save modified tabs on this connection. Check the Editor status line for errors.

### Copy a column of fixed-format RPG

Hold **Option** on Mac or **Alt** on Windows or Linux and drag across the field names. Copy, then click the upper-left destination cell in another member in the same window and paste. Spaces in the block overwrite existing characters. Text to the right stays in place. One **Undo** reverses the entire paste. For text from another application, use **Paste as Columns**.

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

1. Open an IBM i source member. Choose **Find → SRCDAT** or right-click the source or the date column and choose **Find by Change Date (SRCDAT)…**.
2. Choose **Between**. Enter `261221` and `261227` to find records changed from December 21 through 27, 2026, including both dates. You can also enter dates as `2026-12-21`. Two-digit years cover 1940 through 2039.
3. Choose **Find**. Use the arrows to step through matches. **Matches Only** hides other lines and keeps the original line numbers. This view is read-only. **Show All** or closing the search restores the full member. Saving always includes every line.

Use **On**, **Before**, **After**, **On or before** or **On or after** for a single date. Choose **Undated** for records without a date or **Unsaved changes** to review work in progress.

### Which service programs does a program use?

Open **Object Explorer → Objects**. Search for a program or service program and expand it. **Service programs** counts the visible bindings. An asterisk indicates omitted QSYS references. iDive hides the branch if no entries remain. Expand **Attributes** to check the creation system and IBM i version when available.

### Inspect or change a data area

Search for `*DTAARA` and choose **View Data Area…**. The dialog opens read-only. Select **Value** or **Hex** before choosing **Edit**. Resize the dialog for long values.

| Type | How to enter a value |
| --- | --- |
| Character | Short text is padded with blanks. In Hex, enter two digits for every byte. Some values can only be edited in Hex. |
| Decimal | Use a period for the decimal point. `Dec(7, 2)` allows seven digits, two of them fractional. |
| Logical | Choose 0 for false or 1 for true. |

**Save** updates the host and verifies the result. If someone else changed the data area, refresh and review the current value before trying again.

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
| Editor → Compiler Settings | The environment used for compiler tasks. |
| 5250 command line | The interactive job for that display session. |

### Make a temporary change

1. Choose **Change Library List**. The dialog reads the current job values. To work from another list, choose a source under **Retrieve LIBL Now from** and check the values before applying them.
2. Enter the **Current Library** and **User Library List**. Separate libraries with spaces, commas or Shift+Enter. Use `*CRTDFT` for no current library. SQL jobs also offer SQL Path and Default Schema.
3. Leave **Remember settings for this connection** off for a temporary change. Turn it on to save supported defaults for that job group. Choose **OK**.

**Job Desc** reads a job description. **QSYSVAL** reads QUSRLIBL. Both leave the current library unchanged. **Explorers** asks which list to use if the two jobs differ.

### Share QTEMP with an SQL query

For CL in the Editor, look under **Connections → CL Support → CL Processing**. On supported releases, choose **SQL Job** and reconnect to run CL alongside SQL in that job. With a separate CL job, library changes and QTEMP objects stay there.

## Command Entry

### Run a command without editing your script

Open **Editor → Output Panel → Command Entry**. If the tab is missing, right-click the Output Panel button beside the connection tabs and choose **Show Command Entry**. Choose the **Job** before running a command. New connections start with CmdEntry.

1. Turn on **Auto Last** if you want to see newly created printed output. The green dot means it is on.
2. Type `DSPLIBL` and press **Enter**. In a server job, a display command may produce a spooled file. Auto Last opens the newest file from a successful CL command. SQL skips this check. **Last SPLF** opens the last listing on demand.
3. Type `CHGLIBL` with no parameters and press **F4** to inspect the selected job’s list. Cancel to leave it alone. Accepting the prompt puts the command back in the input area for review.

The status line shows a completion message or the first error. Click a message ID for details. Click an earlier command to retrieve it without running it. Right-click the command to copy its text, copy the job ID or open that job’s log.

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

### Prepare the compiler job

Open the **Compiler Settings** gear. On **Library List**, choose **Compiler Job** to use that job’s live list, **Editor Job** to use the Editor’s list or **Custom** to supply a separate list. Use **Additional Compile-time Libraries** for dependencies that only need to be present during compilation. Existing entries keep their positions.

**SQL Processor** controls SQL defaults. Use **Compiler Options** for the target library and replacement rules. **IFS Include Paths** shows examples for each language.

### Review the build and locate errors

In an Auto Build plan, check each proposed command and use **F4** to change its arguments. Pay particular attention to module and bind steps. In a build dialog, `*CURRENT` leaves the job list alone. `*BUILD` applies Compiler Settings and allows a one-time override.

Open **Diagnostics** after the run. Click a message with a source location to jump to it. Use the compiler joblog for the rest of that build’s messages and **Last Spooled File** for its listing. A manually entered compiler command can also collect diagnostics when supported.

## Starting a 5250 session

### Open your first display

1. Connect to IBM i, choose **View → 5250** and select the **5250** tab. For future launches, enable **Settings → Startup Panels → 5250 display**.
2. Use the **Configuration** gear on a disconnected tab. Choose **+** to add another session. Give it a name such as Order Entry and select a display. For a first test, leave Workstation ID and Printer blank.
3. Choose **Save and Connect** to start immediately. **Save** alone stores the settings. Sign on at the IBM i display if prompted.

### Decide when to connect

| Switch | What it does |
| --- | --- |
| AutoConnect | Starts this session on the first visit to 5250 after connecting to iDive. |
| Auto-Reconnect | Retries network failures after a display has connected. A normal host close ends the session. |
| Bypass Signon | Requests sign-on with the iDive profile when IBM i permits it. A host can still require manual sign-on. |

All three start off for new sessions. Retry delays are 2, 5, 10, 20 and then 30 seconds. **Cancel** stops retries. Buffered input is discarded. Check the job and screen before resuming work.

### Use more than one display

**Run the Same** opens a second session with similar settings. For predictable device names, `DEV*` requests DEVA, DEVB and so on. `DEV*==` adds two variable positions for name collisions. A resolved ID is limited to ten characters. To associate a printer, connect it in **Peripherals → Printers** first, then select it in the display configuration before you connect.

Drag tabs to rearrange them. Use the outward arrow to detach a display. Close the detached window to return it to the tab. To finish, use `SIGNOFF` in the interactive job. **End Connection** closes one display. The main **Disconnect** button closes every display on that connection, including detached ones.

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

Choose any combination of system name, user profile, connection name, host address, date and time. Select a corner and a slope. Leave the font size blank to scale automatically or enter 8 to 96 points. Long labels shrink to fit.

The clock shows local time. **User Profile** identifies the iDive connection even if you signed on to the display with a different profile. After a Telnet hop, check the remote system on the host screen.

### Copy or save the full screen

Click the **5250** monitor icon beside Keyboard mapping to copy the display as a PNG. To save a file, click the arrow beside the icon, choose **Capture screen as…**, select a format and pick a location.

| Format | When to use it |
| --- | --- |
| PNG | Keep text sharp in a screenshot. |
| JPG | Save a compressed image. |
| Text | Preserve fixed columns, blank rows and trailing spaces in UTF-8. The suggested file name includes the system and time. |
| HTML | Keep selectable text, colors, underlining and reverse video in a standalone page. |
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

Use **Help → Check for Updates**. Save open work before restarting. For manual updates, use the [desktop releases](https://github.com/bobcozzi/IBMi-iDive/releases). On Windows, launch the installed copy from the Start menu if you also have a portable copy.

The 1.1.x beta period runs January 1 through February 14, 2027, Chicago time. Updating within the beta keeps the same end date. Afterward, iDive remains usable, displays **Expired License** and checks for an update at each desktop launch.

### Report an issue

Use **Help → Report an Issue**. Include the app version, operating system, IBM i release, steps to reproduce, expected result and actual message ID. Remove credentials, host identifiers and customer information from text and images before posting.
