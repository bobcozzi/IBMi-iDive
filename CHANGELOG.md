# Changelog

## 1.1.5 - 2 January 2027

### Set up a workspace for each role

- In **Settings → Startup Panels**, choose a User Class or arrange your own tabs. Start with a 5250 workstation, a SQL-only workspace, an Admin console or a full development setup. You can hide Session Log and disable Command Entry separately.
- Turn on **Auto-connect at Startup** for one or more saved connections. Choose a **Primary Connection** to bring its tab forward. Each system can open a different panel and Admin view.

### Work with 5250 sessions

- Use **+** to open a saved session, create one or connect once. Right-click a session tab to run another copy, detach it or close it. Closing a tab keeps its saved configuration.
- Choose a display and screen size together. Connected tabs show the workstation and system. The primary terminal takes keyboard focus on startup. A toolbar shortcut opens Peripherals.

### Try AI Agent Support on desktop

- **Off by default.** iDive skips agent detection and setup prompts while support is off. To opt in, use **Settings → AI Agent Support**, then **Apply**. Bring your own agent or local model.
- Ask about a source member you choose to share or request SQL for review. Explicit insert and replace requests can edit a script. iDive's agent tools cannot run SQL or CL. Local source history sharing starts off.
- Your agent may send prompts and shared data to its provider. Review [privacy and sharing](https://github.com/bobcozzi/IBMi-iDive/blob/main/PRIVACY.md) before sharing client code.

### Results, logs and files

- Refresh SQL results or detach a copy directly from Results. The original tab stays available.
- Search Joblog without hiding surrounding messages. Filter Session Log by text, local date and time. Password change failures show the full message and a retry option.
- Drag IFS files from anywhere on a row, including multiple selected files. Spooled Files skips finished entries whose contents are gone.

Windows users should install the signed x64 MSI and launch **IBMi-iDive** from the Start menu. Replace shortcuts to older portable copies.

The desktop beta continues through February 14, 2027, Chicago time. See the [User Guide](https://github.com/bobcozzi/IBMi-iDive/blob/main/USER_GUIDE.md) or [download the PDF](https://github.com/bobcozzi/IBMi-iDive/raw/main/iDive-User-Guide.pdf).

## 1.1.4 - 1 January 2027

### Find and compare source members

- In Source Explorer, `*LIBL` now searches every copy of a source file on the library list. Use **Find Source Member** to search across files and libraries without changing your Explorer filters.
- Filter results, pin members, open them for edit or browse, or compare two host copies. Reopen the finder to pick up where you left off. Choose **Find** to refresh.
- Compare displays each line’s change date beside the source when available. Only text affects the differences. The new calendar button beside Find opens the source change date search.

### Editor and compilers

- Map custom suffixes and member types in **Settings → Editor → Language Associations**. The Editor and IFS Viewer also recognize Perl, Python and PHP.
- RPG III and RPG38 have fixed-format editing support. RPG38 builds use `CRTRPGPGM`.
- Use **Change Library List → Compilers** to follow the Editor job’s library list or specify a separate one. Use **Compiler Settings** to customize commands, options and IFS include paths.
- Expand binding directories where IBM i provides `QSYS2.BINDING_DIRECTORY_INFO`. Copy source links and check an object’s last-used date in Object Explorer.
- The Editor keeps the system name in the status bar and restores your last Output Panel tab. Joblog and Command Entry come before Results.

### Command Entry, results and 5250

- Copy cells and selected rows from joblogs and other results. Command Entry and SQL Scripts block direct `PWRDWNSYS` and `ENDSYS` commands and check `SBMJOB` requests. IBM i authorities still govern access.
- Copy 5250 screens as images, text, HTML or Markdown. The copy button remembers your choice. Set the watermark size in points or as a multiple of the screen font.

Windows downloads now use the signed x64 MSI only. If you previously used the ZIP, launch **IBMi-iDive** from the Start menu after installation and replace shortcuts to the old copy.

The desktop beta continues through February 14, 2027, Chicago time. See the [User Guide](https://github.com/bobcozzi/IBMi-iDive/blob/main/USER_GUIDE.md) for instructions.

## 1.1.3 - 31 December 2026

### Editor and Object Explorer

- Find source lines by change date (`SRCDAT`), including date ranges, undated records and unsaved changes. **Matches Only** keeps original line numbers. **Show All** returns to editing.
- Inspect and edit character, decimal and logical data areas. Switch between Value and Hex, check the definition and verify saved changes.
- The **Service programs** count excludes QSYS bindings. Empty branches are hidden. **Attributes** groups the creation system and version together.

### Connections and 5250

- Use **Connections → Security and Ports** for separate Telnet TLS settings and individual host server ports. Existing connections keep automatic port selection. ACS imports preserve custom Telnet ports.
- Copy a full 5250 screen or save it as PNG, JPG, Text, HTML or Markdown. Add the date and time to the live watermark and adjust its font size.
- Returning to a 5250 window restores keyboard focus. The numeric keypad plus and minus keys now default to Field Plus and Field Minus.

### Peripherals and results

- Local printer configurations have moved to **Peripherals → Printers**. Existing mappings carry over. IBM i print devices and output queues remain in Admin.
- Try **Peripherals → Signature Capture → Test capture…** with a mouse or touch screen. Configure IFS, SQL BLOB or program delivery. The optional Windows Topaz adapter requires SigWeb. Physical pad testing is still pending.
- Spooled Files shows the creator and system beside the output queue. Dragging a result column previews its visible cells.
- Command Entry skips spooled file checks for SQL. Connection logs include service timings. The Markdown preview uses an updated parser.

The desktop beta continues through February 14, 2027, Chicago time. This update keeps the same cutoff. See the [User Guide](https://github.com/bobcozzi/IBMi-iDive/blob/main/USER_GUIDE.md) for instructions.

## 1.1.2 — 30 December 2026

### iDive v2.0 Beta

The shared beta period ends February 14, 2027, Chicago time. The app
remains usable afterward and checks for updates on startup. Report problems
through **Help → Report an Issue**.

### Editor and Command Entry

- **Save As** preserves source change dates (`SRCDAT`) on unchanged lines
  when saving to another member. New and edited lines get the IBM i date.
- When the host and local SQL scripts differ at startup, choose **Copy
  From Host into iDive SQL Scripts**, **Copy From Host into new file/tab**
  or **Ignore**. Ignore remains the default.
- Edit source members, IFS files and local files side by side. Use Source
  Explorer to find and compare members. Inspect files, keys, fields and
  references in Object Explorer.
- Use **Change Library List** for the active Editor and explorers or for
  the job selected in Command Entry. Opt in to remember defaults for that
  connection. Choose **Compiler Settings** for compile-time libraries, SQL
  settings, object replacement and IFS include paths.
- Browse schemas and columns, insert field names and generate SELECT,
  INSERT, UPDATE or MERGE statements. Choose At Cursor, At EOF or New Tab.
- Copy rectangular blocks of source text and paste over fixed columns.
  Copy an SQL statement or CL command to Command Entry for review.
- Open **Row Details…** to read a wide result vertically. Select a joblog
  message ID for the complete message and second-level text.
- Use Command Entry to run CL, CALL and SQL, prompt with F4, choose a job,
  retrieve commands and view the last spooled file automatically.
- Compile source, review Auto Build steps and jump from compiler diagnostics
  to the source line. Choose which library list a build should use.
- Use Save All, split editors, compare member history, search in files
  and prompt CL in a separate editor tab. Java and Rust syntax highlighting
  are available.
- Command Entry offers a green-screen theme, command lookup, a status
  line and optional compiler diagnostics. CL and SQL in the same supported
  job can share job-scoped overrides.
- Fixed CPF5715 for direct source file searches using `*LIBL` and
  `*USRLIBL`. Duplicate names follow the current and user library order.

### 5250 display and help

- Choose **View → 5250** to try the optional terminal. Use **+** or the
  Configuration gear to save and connect a session. AutoConnect, Bypass
  Signon and Auto-Reconnect are independent choices. A clean host close
  ends the session.
- Import supported ACS display sessions, rearrange or detach session tabs,
  map keys, copy rectangular areas and use function-key hotspots. Settings
  include type ahead, fonts and colors. Use Clean Mode to hide toolbars.
  Bidi display support and NPTUI are experimental.
- Open **Help → iDive User Guide** for the [guide](USER_GUIDE.md)
  or [download the PDF](iDive-User-Guide.pdf).

### IFS, printing and operations

- Preview CSV, images and ZIP directories in the IFS. Browse hex and text
  together, compare offsets and inspect line endings.
- Inspect job, object and record locks, display another job's QTEMP objects,
  and investigate message waits. Configure local printer output and manage
  print writers and spooled files.
- IFS folders load progressively. Search by name, size, dates, type or
  CCSID. Changes directly in the IFS root are disabled by default.
- Open large ZIP directories and PDFs, extract ZIP entries, create archives
  and track transfers. Use a shared horizontal scrollbar in hex Line Mode.
- Inspect and change spooled file properties. Choose viewer paper colors,
  preview supported AFP images and check progress during bulk deletion.
- Admin includes Sys Status and Service Info. Use Print Devices to
  inspect device descriptions, control writers and respond to inquiries.

## 1.1.0 - 16 December 2026

### Added

- Install iDive for Windows with the signed x64 MSI. Close any portable copy,
  run the MSI once and start **IBMi-iDive** from the Start menu. Future
  releases can be installed from **Check for Updates** or the startup check.
  The ZIP remains available for portable use.

- Transfer IFS files using SQL Services. See the active transfer method,
  cancel uploads or downloads, and drag files using Finder or File Explorer.
- Recall open scripts by connection, copy source members and verify remote
  copies. View column descriptions and use new result grid actions.
- Browse IBM i source members and IFS files in Source Explorer. Open several
  scripts in one connection, save or reload each script from its tab, and
  optionally run one tab in a separate SQL job.
- Select syntax highlighting from the source member type or file extension.
  RPGLE and SQLRPGLE use RPG highlighting, including embedded SQL in free-form
  and fixed-form SQLRPGLE. Enable editor line numbers with **Line Number** under
  **Settings → SQL/CL → SQL Editor**.
- Browse multiple source files in one Source Explorer tree. Use the searchable
  source-file picker to select physical source files, see member counts, and
  refresh a file's members. Filter by member name or description and recall
  recent source-file entries with the arrow keys.
- Add a source member and open it immediately. Use a member's context menu to
  edit, browse read-only, rename, change its source type, or confirm deletion.
  The Local Script has its own closable editor tab.
- Show the current line and column in the editor. Highlight fixed-format RPG
  by field, DDS by column, and CLLE, CLP, CLP38, CMD, and binder source using
  CL-style highlighting.
- Encode and decode EBCDIC text in CCSIDs 277, 278, and 297 and their Euro
  counterparts 1142, 1143, and 1147.

### Changed

- Preserve each source record’s `SRCDAT` through unchanged text and SQL
  formatting. New and substantively changed records get the IBM i job’s current
  date in `YYMMDD`. A zero date stays zero on unchanged records.
- Source member saves use `1.00` `SRCSEQ` increments below 10,000 records and
  `0.01` increments at 10,000 records or more. Sequence numbers continue across
  insert batches. Append preserves existing sequence numbers and uses `0.01`
  when there is insufficient room for `1.00` increments.
- Save Auto Recall on demand or when closing a dirty session. Source-member
  editors save directly to their members.
- Keep the SQL/CL toolbar on one row, with the Live Filter beside the panel
  toggles and status messages at the bottom. Attach connection, work-panel,
  and pinned result tabs to their panels.
- Log elapsed time for source-member opens and for fetching more or all SQL
  results. Include host alias creation in the Session Log.

### Fixed

- Use the connection profile’s CCSID 65535 character conversion when opening
  and saving source records tagged 65535. Continue fetching after a short
  batch and verify the full record count before opening the editor.
- Show one editor line per source record. Preserve real blank records at the
  end of a member when saving.
- Display IBM i ProgramCall errors with second-level help in the SQL/CL
  mini-log and retain them in the Session Log. Add library and file entries
  to the Source Explorer tree after a successful lookup.
- Resolve unqualified source files through the user library list. Guard broad
  source-file searches and retain each connection's source files and library.
  Member searches and text filters reset when reconnecting.
- Display variant characters in source member names using the IBM i job's
  CCSID. Use the job's spelling of the three name bytes for source opens,
  saves, and renames, including names containing `£`.
- Read legacy source records with malformed `SRCDAT` as having a zero change
  date. Fetch source rows in blocks and use metadata from the query to detect
  when `SRCDTA` requires CCSID 65535 handling.
- Replace only the prompted command in CL, CMD, and binder source. Handle
  continued commands and CL variables, preserve explicitly supplied defaults,
  keep qualified names together when wrapping, and allow logical expressions
  in parameters such as `IF COND`.
- Distinguish **Reload Member from Host** from **Reload Script from Host**.
  Offer save, replace, or cancel when reloading edited source. Allow exit
  without saving and let users exit anyway if a host save fails.
- Keep large SQL result grids visible during fast scrolling.

## 1.0.15 - 13 December 2026

- The only change from 1.0.14 is read-only Db2 text decoding for Arabic CCSID
  420 and Hebrew CCSID 424.
  Both are also available as explicit overrides for character data tagged
  65535. Bidirectional layout conversion is still pending, so mixed-language
  text, numbers, and punctuation may appear out of order.

## 1.0.14 - 13 December 2026

### Added

- Preview Epson ESC/POS receipts and Zebra ZPL II labels directly from
  Spooled Files. Zebra previews show Code 39 barcodes and print dimensions
  in inches, with controls for zoom, printer DPI, and label width. Combined
  previews detect the printer format and can apply a Zebra setup spool to
  the labels that follow it.
- Add a Line Highlight toggle to the spool text viewer, with configurable
  color and row count.
- Add the Message ID Lookup Admin view, with a message-file finder and a
  detail dialog for message help and substitution fields.
- Reorder connection tabs by dragging. Connection titles can include the
  IBM i partition name, which also appears in the active connection badge.
- Double-click an Admin Job Log row or choose Message Details from its context
  menu to see the message text, second-level help, and available sender and
  receiver details. Message Details honors IBM i help formatting.
- Add a Session Log section under Settings → Application. Set the log rollover
  size from 0.5 to 6 MiB and view or share the diagnostic log. The viewer opens
  at the newest entries and supports search, previous and next matches, a Today
  shortcut, and the platform date picker. Share opens the system share panel
  on macOS, iPadOS, and Windows. Linux offers Print.
- Customize PDF, text, and raw spooled-file names under Settings →
  Spooled Files → Save As. Choose and reorder filename components such as
  output queue, spool number, qualified job name, and the spooled file’s
  creation date, time, or timestamp. Automatic downloads add a suffix when
  the filename already exists.
- Use `:name` and `&name` in CL commands. CL and SQL share the connection’s
  bind variables, and iDive prompts for missing values before running the
  command.
- Use Save As to append SQL results to an existing file or add an Excel
  worksheet. Customize export filenames and save results from SQL scripts
  with the `SAVE:` directive. XML is available as an export format.
- Capture SQL results into bind variables with `SELECT INTO` and `VALUES INTO`.
  A bare target captures the full column, and a bare reference reads its
  first value. Use `:name[3]` to read or assign the third value and `:name[]`
  to expand the values inside a SQL `IN` or `NOT IN` list. Zero rows clear
  the targets, and errors preserve their previous values.
- Search saved connections by profile name, host, user, or IBM i partition.
  The connection list remembers the partition name and has top and bottom
  navigation buttons.
- Launch a configured 5250 emulator from iDive.
- Expand read-only Japanese Db2 result decoding with CCSIDs 290, 1027, 1390,
  and 4396.

### Changed

- Group preview actions and download formats separately in the Spooled Files
  context menu. Use View as one object to preview multiple selected spools.
- Cmd+A or Ctrl+A selects the loaded rows in the focused results grid that
  match its current filter. The Row column stays visible while scrolling
  horizontally.
- The SQL/CL ROW heading toggles Scroll Lock for repeated runs of the same
  statement. Other result panels return to the top left on refresh.
- Customize active tab colors, choose single-row or wrapped tabs, and place
  pinned result tabs above or below the grid.
- Rename Sys Admin to Sys Info and put partition and system identifiers first.
- Start each app session with Downloads as the default SQL export folder.
- Improve Job Log viewing and show a clear message when a job has already
  ended and its log is unavailable.
- The Admin Job Log opens in compressed view by default and remembers the last
  view. The toggle shows whether compression is on or off.
- The Job Log viewer replaces the global list direction setting with a
  FIFO/LIFO toggle next to Refresh. The viewer defaults to FIFO (oldest first)
  and remembers your choice. Refresh keeps any column sort. Switching between
  FIFO and LIFO clears the column sort and reloads the log in the selected order.
  The row number column is labeled ROW and stays visible when scrolling
  horizontally.

### Fixed

- Quit and Disconnect confirmations accept ordinary mouse clicks across
  their buttons.
- A failed attribute lookup leaves the spool entry visible with its
  available attributes.
- Populate the Admin Job Log’s From and To program columns with program and
  statement details when IBM i returns them.
- Saved connections and host imports continue to load when a profile contains
  a Startup Admin view from a newer version. iDive logs and skips the unavailable
  view while preserving its entry through edits and exports.
- Quick Connect uses standard button clicks for saved connections, and the
  toolbar connection buttons respect a press that ends outside the button.
- Avoid the partial result prompt when the complete result fills exactly one
  page. Improve pinned-tab closing and drag behavior.

## 1.0.12 - 10 December 2026

### Fixed
- Auto Recall no longer blocks a session save when an editor autosave is
  already waiting for the host copy to be restored. This can also unblock
  Exit, Reconnect, and Disconnect when they are waiting for that save.

### Changed
- Local SQL/CL session files use `Last_iDive_SQL_SESSION_<host>_<user>.sql`
  on all platforms. Additional connections to the same host and user use
  `_2`, `_3`, and so on before `.sql`. Existing files migrate when recalled.
- On iPad, local Auto Recall files now default to the app’s Downloads folder.

## 1.0.11 - 9 December 2026

### Added
- Expanded single-byte and Latin text CCSID coverage, plus additional Japanese,
  Korean, and Chinese DBCS decoding for SQL results.
- Additional supported CCSIDs in the connection's Decoding CCSID selection.
- Change passwords through the IBM i Signon Server from Connections, including
  recovery when a password has expired and support for QPWDLVL 4.
- Session Log details for Remote Command, Database, and IFS File Server
  connections, including each server's endpoint and job when available.
- Pivot complete SQL results of up to nine rows, with resizable pivot columns.
- Add the SYS Admin view to a connection's startup list when desired.

### Changed
- GO remains available before connection details are complete and reports
  missing host or User ID when clicked. Connection attempts continue in their
  originating tabs while users switch among other connections.

### Fixed
- Selecting a saved Quick Connect profile now closes its dropdown reliably.
- Background connection activity and results remain with their owning tab and
  appear in that tab's Session Log when revisited.
- Quoted SQL aliases display without their surrounding double quotes.
- Reconnect and Disconnect become available as soon as the replacement session
  is established, while post-connect setup continues.
- Quit confirmation keeps the user informed when saving session scripts fails
  or times out, and an explicit Save retries a skipped host copy.

### Distribution Notes
- The iPad app is not updated in this desktop release; the development build
  remains under testing.
- The Linux Backspace fix has not yet been verified by an end user on Linux.
- Windows signing does not imply runtime testing or a Defender scan.

### Notes
- The new mappings expand decoding of SQL results; INSERT and UPDATE remain
  supported through the existing Unicode SQL statement path. Live IBM i
  validation remains pending; additional DBCS spool support is not included.

## 1.0.10 - 8 December 2026

### Added
- Copy CLOB and DBCLOB content to the clipboard with a configurable size limit.
  UTF-8 text stored in a BLOB can also be copied as text, including XML, HTML,
  and JSON. Binary BLOBs can be saved to a file without conversion.
- BLOB text viewing in the LOB Viewer and a choice to copy the full LOB or
  the currently viewed content when the preview is partial.
- Filename suffix suggestions for recognized LOB text and image formats.

### Changed
- LOB settings separate viewer page size, clipboard size, and result-grid
  preview size. The clipboard default is 1 MB, and the viewer is limited to
  1 MiB of loaded preview data.
- LOB context menus distinguish saving LOB contents from exporting result rows.
  BLOBs in result-row exports remain placeholders, with a warning.
- Improved SCS spooled-file positioning and code-page selection, with image
  viewing available for *LINE and *AFPDSLINE where host transforms support it.

### Distribution Notes
- macOS Apple Silicon artifacts are Developer ID signed, notarized and stapled.
- Windows x64 artifacts are signed and timestamped. Windows runtime testing and
  a new Defender scan remain outstanding; signing does not guarantee no warnings.
- Linux x86-64 is built and smoke-tested in GitHub Actions; a physical Linux
  desktop and IBM i connectivity test remain outstanding.
- The iPad release is separate and is not updated in this desktop release.
- The planned Windows installer, in-app Windows update, CCSID/Bidi work, and
  other unfinished items are deferred beyond this desktop release.

## 1.0.9 - 8 December 2026

### Added
- CCSID 285 (UK/Ireland EBCDIC) support, verified byte-for-byte against the
  JTOpen conversion table, and available in the Decoding CCSID list.
- Per-connection `Unsupported CCSID Translation` setting (SQL Settings, CCSID
  Translation) that chooses how data in an unsupported CCSID is displayed.
- `LOB Text in Saved Results` setting. Save As, Copy as and Save Selected
  Row(s) can now include CLOB/DBCLOB text beyond the grid preview, up to a
  chosen character limit.
- Job schedule entries can be copied, including recovery of the new entry name.
- Message queues can delete selected messages, with swipe-to-delete on touch
  devices and a confirmation prompt.
- `Check for updates at startup` setting and a Help menu `Check for Updates`
  command.

### Changed
- Unsupported CCSID data now defaults to translation as CCSID 37 instead of
  hexadecimal display. The previous hexadecimal behavior remains selectable.
- Delete actions in context menus are grouped and marked with a trash icon.
- On Windows, Check for Updates now explains that updates are installed
  manually from the downloaded ZIP.

### Fixed
- Column resizing now works with a finger, Apple Pencil, and trackpad on iPad.
- Save Selected Row(s) exports the text a LOB cell displays instead of a
  placeholder.

### Distribution Notes
- macOS Apple Silicon artifacts are Developer ID signed, notarized and stapled.
- Windows x64 artifacts are signed and timestamped through Microsoft Artifact
  Signing. The public Windows release provides the signed ZIP and SHA-256 only.
  The Windows build has not been runtime-tested on Windows; signing does not
  guarantee warning-free installation.
- The Linux x86-64 archive is built and smoke-tested on Ubuntu 24.04 in GitHub
  Actions; it has not been run on a physical Linux desktop.
- The iPad release is built and submitted separately through the App Store.

## 1.0.8 - 7 December 2026

### Added
- CCSID 284 support for SQL results and host/job metadata, verified against
  network protocol mappings and focused codec tests.
- CCSID 937 mixed single-byte/double-byte decoding for Japanese host data.
- Live-verified CCSID 1141 decoding support for German and other German-style
  EBCDIC text.
- Opt-in `Translate CCSID 65535` handling for SQL CHAR/VARCHAR values, with a
  separate decoding CCSID setting for Job CCSID or an explicit override.
- Visible credential-vault save failures that preserve the connection draft and
  retain existing legacy password fallback behavior.

### Fixed
- SQL job identifiers, column headings, and 284-tagged text no longer depend on
  an incorrect CP037 guess for CCSID 284 values.
- Unsupported CCSIDs continue to display hexadecimal data rather than silently
  guessing or corrupting text.
- Result metadata retains the original field CCSID while optionally reporting
  the effective decoding CCSID.
- Decoded 65535 and hex-fallback values are passed correctly through normal and
  streaming Excel exports.

### Changed
- SQL Settings now groups 65535 CHAR/VARCHAR translation and decoding CCSID
  separately from CLOB handling.
- CLOB 65535 translation and Bidi conversion remain explicitly disabled until
  1.0.10 work is implemented and live-tested.

### Distribution Notes
- macOS Apple Silicon artifacts will be Developer ID signed, notarized and
  stapled.
- Windows x64 artifacts will be signed and timestamped through Microsoft
  Artifact Signing. The public Windows release provides the signed ZIP and
  SHA-256 only, without a standalone EXE download.
- Windows runtime, Microsoft Defender, and SmartScreen behavior remain subject
  to final testing; signing does not guarantee warning-free installation.
- The iPad release is built and submitted separately through the App Store.
- CCSID 937, 284, 1141, and 65535 translation require validation against each
  host's actual field metadata and data; unsupported or malformed values retain
  the hex fallback.

## 1.0.7 - 6 Dec 2026

### Added
- SQL formatter settings support Preserve, Uppercase, and Lowercase for keywords,
  parameters, table names, schema names, and column names, plus configurable
  second-line indentation and line width.
- SQL catalog keyword, routine, parameter, table, schema, and column suggestions
  apply the configured casing while preserving quoted and genuinely invalid
  identifiers.
- Opt-in SQL runner shortcuts run the statement at the cursor: Ctrl+Enter and
  Ctrl+R on Windows/Linux and Cmd+Enter and Cmd+R on macOS.
- SQL formatter handling for named `=>` parameters, quoted-string boundary
  punctuation, `GROUP BY`/`ORDER BY`, aliases, nested queries, and DDL identifiers.
- CCSID 1141 support for SQL, LOB, message, IFS, and SCS/spooled-file decoding,
  including German umlauts, sharp-s, Euro, and macron fixtures.

### Fixed
- SQL major clauses such as `FROM`, `WHERE`, `SET`, `GROUP BY`, and `ORDER BY`
  use the configured second-line indent, while `SELECT` remains at column 1.
- Named parameter completion no longer quotes simple catalog parameter names or
  adds a duplicate `=>` when the operator already follows the cursor.
- Long quoted SQL values remain with their closing punctuation at the formatting
  margin instead of moving invalid suffixes onto a separate line.

### Distribution Notes
- macOS Apple Silicon artifacts are Developer ID signed, notarized and stapled.
- Windows x64 is signed as Robert Cozzi using Microsoft Artifact Signing and
  timestamped. The public Windows release provides a ZIP archive and SHA-256,
  rather than a directly downloadable standalone EXE.
- The Windows build has not been runtime-tested or newly checked with Microsoft
  Defender. Signing does not guarantee that SmartScreen warnings will disappear.
- Microsoft Edge WebView2 Runtime is required on Windows.
- Linux x64 is built on Ubuntu 24.04 and requires GTK 4 and WebKitGTK 6.0.
  Startup was smoke-tested on a virtual display with the WebKit sandbox disabled
  in CI; normal Linux desktop and IBM i connectivity testing remain outstanding.
- The iPad app is versioned and distributed separately through the App Store.

## 1.0.6 - 4 December 2026

### Added
- Disconnect now asks for confirmation, with a Never ask again option and a
  corresponding setting.
- Importing or exporting connections and settings offers a choice of active
  hosts, including eligible detached connections.

### Changed
- Session recall and persistence distinguish the first active connection to
  each host from additional connections, preserving each tab's editor text.
- Disconnect saves the active session before closing its connection.

### Distribution Notes
- macOS Apple Silicon artifacts are Developer ID signed, notarized and stapled.
- Windows x64 is signed as Robert Cozzi using Microsoft Artifact Signing and
  timestamped. The signature is verified, but this build has not been
  runtime-tested on Windows or newly checked with Microsoft Defender; signing
  does not guarantee that SmartScreen warnings will disappear.
- Microsoft Edge WebView2 Runtime is required on Windows.
- The iPad app is versioned and distributed separately through the App Store.

## 1.0.5 - 3 December 2026

### Added
- Connection profiles support SQL isolation levels `*NONE`, `*CHG`, `*CS`,
  `*ALL`, and `*RR`. Non-`*NONE` levels offer autocommit or manual commit;
  defaults are `*NONE` and autocommit on. Profile changes apply only to
  subsequent connections.
- Manual transactions can be completed using SQL `COMMIT` or `ROLLBACK`.
  Explicitly commit or roll back pending work before disconnecting.

### Changed
- The SQL editor excludes comments from the running-statement highlight, and
  the formatter handles comments immediately following SQL keywords.

### Fixed
- Fixed the editor's first-click scroll selection regression.

### Distribution Notes
- Host testing on IBM i V7R3 is partial: `*CS` with manual commit and with
  autocommit enabled was tested, as was an `*UR` dirty-read scenario. Other
  isolation and autocommit combinations remain unverified.
- On macOS, the first click in an inactive window may only activate it; the
  caret may not relocate on that click, although it no longer starts a
  selection drag. Native first-click caret placement remains unresolved.
- Windows x64 is unsigned and cross-compiled; it has not been runtime-tested
  on Windows or checked with Defender. Microsoft Edge WebView2 is required.

## 1.0.4 - 3 December 2026

### Added
- SQL scripts support connection-scoped named values with VAR/UNDEF, named :name and &name references, positional ? markers, and following BIND directives, including reset and missing-value prompts.
- A movable bind-value dialog requests missing values before execution; a compact SQL: bar shows the submitted statement when substitution changes it.
- SQL/CL results offer a persistent LOB preview toggle and configurable placeholder text without discarding already-loaded previews.

### Changed
- LOB Viewer controls and settings use clearer page-size, content-download and preview wording, with paging and full downloads kept separate.
- iPad settings explain private application storage and the Files Downloads location.
- CodeMirror editor packages include upstream composition, focus-selection and iOS input fixes; a general fix for intermittent hardware-keyboard problems is not claimed.

### Fixed
- CL prompting supports repeated qualified parameter values such as STRJRNPF FILE: add/remove complete file/library pairs, update the preview, submit with Enter and preserve all pairs when reopening a command.
- Job Scheduler Undo preserves held/released state using newly assigned entry numbers and avoids automatically creating duplicates after ambiguous recovery results.
- SQL errors use the host-reported statement position to locate the error when the submitted text still matches the editor statement.
- LOB Viewer keeps More/Top/Bottom controls synchronized with available content and paging state.

### Distribution Notes
- SQL bind values are client-side text substitution, not database prepared parameters. Quote SQL literals appropriately and do not substitute untrusted input.
- macOS Apple Silicon releases are Developer ID signed, notarized and stapled; Windows x64 releases remain unsigned, cross-compiled and require WebView2.
- This Windows binary has not been runtime-tested or newly Defender-scanned; earlier Microsoft scan results apply only to the previously submitted executable.
- Selected-row exports can still contain <large object> instead of rendered LOB previews; full content remains available through LOB downloads.
- The iPad update uses its separate App Store version 1.0.1. Developer reports iPad LOB testing complete; App Store availability depends on upload, review and approval.

## 1.0.3 - 1 December 2026

### Added
- Save Selected Row(s) exports highlighted SQL/CL, Messages, Admin, IFS, spool-list and detached pinned rows as CSV, JSON, TAB or Markdown.
- Save As detects partial lists and offers saving loaded rows or fetching the remaining rows without rerunning SQL.
- LOB cells offer bounded Text/Hex viewing, copy, prompted downloads and direct single/multi-row downloads with remembered destinations.
- CLOB and DBCLOB cells show short Unicode text previews, with locator previews loaded as cells become visible.
- QHST entries open Message Details with second-level help and the qualified sender job.
- Display Job includes expanded subsystem/group details and Share/PDF actions, also available for Job Log.
- Settings > Support includes Exit iDive, using the existing script-save and quit-confirmation flow.
- iDive for Mobile is now available on the Apple App Store.

### Changed
- Save Options groups CSV heading/delimiter choices and the configurable Downloads Folder, with application-data access in Settings.
- SQL/CL font settings show effective editor/result sizes, and Message Details gains a touch-friendly resize grip and native sharing.
- New/default Active Jobs presets explicitly select QINTER and QBATCH while preserving existing saved Admin lists.
- LOB and selected-row saves report their actual destinations in the originating Session Log without changing panels.
- Go toolchains and supporting dependencies are updated, with consolidated CCSID conversion and compatibility coverage.

### Fixed
- Shared context-menu gestures handle iPad Ctrl-click/long-press, suppress delayed native menus and preserve deliberate text selection.
- macOS menus opened in an inactive window dismiss when clicking another application.
- iPad Exit iDive and Command-Q follow the approved native shutdown path rather than the framework's inactive quit implementation.
- IFS C++ highlighting handles CRLF source, and Hex display preserves byte-exact content and configured widths.
- Message/help and IFS decoding use the consolidated CCSID paths while retaining documented legacy fallbacks.
- Saving Connections refreshes Admin presets, and session-script persistence avoids unnecessary unchanged host writes.

### Distribution Notes
- macOS Apple Silicon releases are Developer ID signed, notarized and stapled; Windows x64 releases remain unsigned and require WebView2.
- Microsoft reported no virus issue for the previously submitted Windows executable; this new 1.0.3 binary has not been Defender-scanned or runtime-tested on Windows.
- Known limitation: selected-row exports can contain `<large object>` instead of rendered LOB previews; full content remains available through Download LOB content.
- The IFS text editor and frontend development-toolchain upgrade remain deferred.

## 1.0.2 - 30 November 2026

### Added
- macOS: Install Update and Restart in Settings > Support. Updates verify the
  published SHA-256 checksum, Developer ID signature, app identity, and version
  before replacing the running installation. A previous-app backup is retained.
  Windows continues to use manual downloads; iPad updates use the App Store.
- Spooled File Viewer: Previous Error and Next Error icon buttons appear for
  recognized compiler listings. Settings > Spooled Files > Viewer > Omit messages
  excludes selected diagnostic IDs from error navigation and *ERR/*ERROR search;
  RNF7031 and RNF7089 are omitted by default. Ordinary text search is unchanged.
- Job Scheduler: Copy details, Copy (Duplicate) Entry through ADDJOBSCDE, and
  recovery of the last deleted batch through Undo or the context menu. Recovery
  creates new entries, so entry numbers may differ. The recovery buffer lasts
  only for the current app session and is tied to the originating connection.
- Admin: Shift-click range selection in all views and a Job Queue details dialog.
- Message Details: copy and local print actions, plus a resizable dialog.
- IFS viewer: expanded syntax highlighting, sandboxed HTML layout and image
  previews, a configurable preview-size limit, and a large-file confirmation.
- Per-connection Startup Panel selection, with *SETTINGS using the global choice.

### Changed
- Viewer controls place Top and Bottom between Filter and Greenbar.
- New/default Admin lists include Active Jobs, Output Queues, and Job Scheduler;
  optional Job Queues, Printers, and QHST remain available through Add All.
  Explicit saved view lists and column layouts are preserved.
- Updated default Printer and Job Queue column order and labels.
- Connection/settings/history transfer actions are grouped on Application settings;
  export-format settings are named Save as Options.
- Nested CL command fields use larger aligned textareas and wrapped previews.

### Fixed
- Returning from a job-filtered spool list no longer implicitly leaves Users
  disabled. Blank enabled Users uses all users for a specific job and the current
  user when Job Filter is off. Explicit Users criteria are preserved, with a
  status notice when they restrict the job list. Temporary diagnostic logs removed.
- Zero-page spooled files are skipped by View with a status notice.
- RPG Message Summary navigation visits distinct adjacent diagnostic IDs.
- Page-layout mouse selection aligns with the text, including across page breaks;
  error highlighting no longer competes with selecting text to copy.
- IFS folder refresh/tree synchronization, recursive folder deletion, sorted-list
  selection, and download-cancellation dialog handling.
- Auto Recall saves separate local session files without duplicating editor text
  in connection profiles and preserves local saves when host recall is unavailable.

### Distribution Notes
- macOS Apple Silicon builds are Developer ID signed, notarized, and stapled.
- Windows x64 builds are unsigned and cross-compiled; Windows runtime testing
  remains required. Microsoft Edge WebView2 Runtime is required.
- The IFS text editor and frontend development-toolchain upgrade are deferred.

## 1.0.0

First release under the iDive name. iDive continues IBMi-RUNSQL (last release
2.0.7).

### Changed
- Product renamed to iDive for IBM i; the window title is "iDive for IBM i".
- Application, bundle, and download names are now IBMi-iDive.
- Auto Recall host copies are stored in the `iDive` folder of the IBM i home
  directory (`Last_iDive_Session.sql`).
- Saved connections, settings, history, and passwords are migrated from
  IBMi-RUNSQL on first launch.

### Refreshed builds, fourth update, 25 November 2026
The macOS, Windows, and iPad 1.0.0 builds were rebuilt again with these updates.

#### Added
- Admin > Active Jobs: right-click a job for Work with Job SPOOLED Files (opens
  the Spooled Files list filtered to that job) and Copy Job Name
  (`number/user/name`). A Qualified Job Name column is available in the column
  settings, and Current User is shown in bold when it differs from the job's
  user. Pasting a three-part job name into the Spooled Files Job Filter fills
  Name, User, and Number.
- Auto-refresh for Admin views and Message queues: a switch and an interval
  from 30 seconds to 30 minutes. It is off at every launch, refreshes without
  clearing your selection, pauses when you leave the panel and refreshes when
  you return, and turns itself off after a failed refresh.
- Kiosk (fullscreen) mode for Admin views and Message queues, from the
  full-screen button or View > Kiosk View. Only the list and a title bar are
  shown; Esc or Enter returns to the normal window. The title bar says when
  auto-refresh is disabled.
- Connections > Export / Import Connections and Settings to/from Host (also on
  the Settings > Export / Import page, which is how to use it on iPad). Your
  connections, settings, and statement history are saved in the `iDive` folder
  of your IBM i home directory so another device can load them. Saved
  passwords and local folder locations are not included.
- Messages: a Reset menu for sorting and column widths, and Remove for a
  message queue from its right-click menu (swipe it left on iPad). The queue
  list follows the Startup Message Queues you save under Connections, and
  `*USER` shows your assigned message queue name as soon as the panel loads.
- Admin > Job Queues: Active Jobs and Queued Jobs switches, off by default,
  show only queues with a count above 0.

#### Changed
- Job Queues columns: Jobs is now Queued Jobs and sits next to Active Jobs.
  The default order is Queue, Status, Queued Jobs, Active Jobs, Max Jobs,
  Subsystem, Seq, Description, and ASP; Subsystem Library is hidden by
  default. Saved column layouts are unchanged.
- Dialog buttons now put Cancel before the action throughout the app (for
  example Cancel | Save, Cancel | Remove).
- Removing a message queue from the list confirms with Remove, not Delete.
- New splash image.

### Refreshed builds, third update, 24 November 2026
The macOS, Windows, and iPad 1.0.0 builds were rebuilt again with these updates.

#### Added
- Job Log window: a Refresh button reloads the job log. When the job has ended
  and its job log is gone, the window does not open (or closes on Refresh) and
  a brief message, "Job ended no joblog available", appears instead.
- Quit App setting (Settings > Application > Notifications): Never, Multiple
  Connections, or Always. The quit prompt has a "Never ask again" switch that
  sets it to Never; scripts are still saved before the app exits.
- Settings > Application: Theme and the Control Tabs Text and Background colors
  are grouped under Appearance/Theme.

#### Changed
- The Save/OK and Cancel buttons of the quit prompt respond reliably even when
  the mouse moves slightly while clicking.

#### Fixed
- Spooled file viewer: `*ERR` / `*ERROR` now recognizes SQL RPG precompiler
  listings (product IDs such as 5770ST1), finds the compiler banner anywhere in
  the first lines of the listing, and also flags the RPG compile errors in SQL
  RPG listings.

### Refreshed builds, second update, 24 November 2026
The macOS, Windows, and iPad 1.0.0 builds were rebuilt again with these updates.

#### Added
- Connections menu with Disconnect, Reconnect, and Load Script from Host. They
  act on the active connection.
- A failed SQL statement or CL command lists the job log messages (message ID,
  text, and the From/To program details) in the results.
- Closing the app with open connections offers to save your scripts first.
- A persistent app log (`iDive session log.txt`) and a Settings > Support page
  with buttons for the support folder, reporting an issue, and releases.
- Connections: an Add All button for the Admin Views list.

#### Changed
- Auto Recall with several connections to the same host and user: only the
  first connection saves its script to the IBM i host and loads it at connect
  (falling back to the local copy when the host has none). Additional
  connections never read or write the host; each keeps its own numbered local
  script (`..._Last_Session_2.sql`, `_3`, and so on) and starts empty when it
  has none. Use Connections > Load Script from Host to bring the saved host
  script into any connection on demand.
- A reconnect keeps its connection number.
- Local session files use underscores in place of dots in the host name
  (`10_0_0_21_USER_Last_Session.sql`); existing files are renamed on first use.
- The connection option "CL Processing" offers CL Job or SQL Job; the Return
  CL Messages switch is gone because messages are always returned.
- Admin default view order and titles: Active Jobs, Job Queues, Output Queues,
  Job Scheduler, Printers, QHST.
- All right-click menus share one implementation and one row-selection look.

#### Fixed
- Running with the caret after a statement's closing `;` no longer runs the
  previous statement.

### Refreshed builds, 24 November 2026
The macOS and Windows 1.0.0 downloads were rebuilt with these updates.

#### Added
- Admin > Jobs: Display Job shows the Current Job Date in the job's own date
  format; a new Job Library List command lists the job's libraries; pasting a
  `number/user/name` job ID into the Job filter fills the Job, User, and Number
  filters.
- Admin > OUTQ: Work with SPOOLED Files, Hold, and Release on the right-click
  menu, including multiple selected queues. Admin > JOBQ has Hold and Release.
- Spooled file viewer: typing `*ERR` or `*ERROR` in Search jumps through the
  errors of RPG, SQL RPG, CL, command definition, DDS, C, and C++ compiler
  listings.
- Live Filter boxes for the SQL/CL results and the Job Log.
- The Session Log shows a `Client:` line (version and platform) on every
  connect, and in connection failures.

#### Changed
- Spooled file viewer: Greenbar, Page layout, and Copy now sit on the
  navigation bar, the Search box starts focused, the Page box accepts `T` for
  top and `B` for bottom, and the window title bar follows the app's theme.
- The Spooled Files and Job Log filters use the same look as the other Live
  Filter boxes.
- The Session Log no longer mentions a JDBC driver.

#### Fixed
- Connecting to an IBM i where the English language library is not installed
  (remote command server return code 0106) no longer stops with "refused the
  session".
- Right-click menus in the Admin panels close when you click outside the app
  window.
