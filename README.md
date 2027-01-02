# iDive for IBM i

Use iDive to work with IBM i source members, run SQL and CL, compile
programs, browse the IFS, review spooled files and open a 5250 session.
The desktop app connects directly to IBM i without Java. Bob Cozzi
develops iDive as the successor to IBMi-RUNSQL.

**[Read the User Guide](USER_GUIDE.md)** · **[Download the PDF](iDive-User-Guide.pdf)** · [IBM i host requirements](HOST_REQUIREMENTS.md) · [Release notes](CHANGELOG.md)

This public repository contains release downloads, user information, and the
changelog. Application source code and ongoing development are maintained in a
private repository.

## iDive v2.0 Beta

Desktop version **1.1.5** previews iDive 2.0. Use **Check for Updates**
on a supported installation or choose your platform below. The beta period
runs January 1 through February 14, 2027, Chicago time. Installing a later
1.1.x update keeps the same end date. Afterward, iDive remains usable,
shows **Expired License** and checks for an update at each desktop launch.

To send feedback, use **Help → Report an Issue** or the
[issue tracker](https://github.com/bobcozzi/IBMi-iDive/issues).
Please remove credentials, system names and confidential data from examples.

## New in 1.1.5

Choose a [startup layout](USER_GUIDE.md#first-connection-and-query) for a
5250 workstation, SQL user, developer or administrator. Open several
[connections at startup](USER_GUIDE.md#connections-and-acs-import) and choose
which one has focus. Right-click 5250 tabs to detach or close sessions.
Refresh or detach SQL results directly, search Joblog and filter Session Log.

[AI Agent Support](USER_GUIDE.md#ai-agent-support) is optional and **off by
default**. iDive skips agent detection until you opt in. Bring your own
agent or local model to discuss a source member or draft SQL. Review the
[privacy policy](PRIVACY.md) before sharing source with a provider.

## Downloads

Download desktop packages from
[GitHub Releases](https://github.com/bobcozzi/IBMi-iDive/releases).

| Platform             | Release                                                                                            |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| macOS, Apple Silicon | [1.1.5 macOS](https://github.com/bobcozzi/IBMi-iDive/releases/tag/v1.1.5-macos)                  |
| Windows, x64         | [1.1.5 Windows](https://github.com/bobcozzi/IBMi-iDive/releases/tag/v1.1.5-windows)              |
| Linux, x64           | [1.1.5 Linux](https://github.com/bobcozzi/IBMi-iDive/releases/tag/v1.1.5-linux)                  |
| iPad                 | [iDive for Mobile on the App Store](https://apps.apple.com/app/ibmi-idive-for-mobile/id6837802973) |

### Windows installation and updates

Download the [signed Windows x64 installer](https://github.com/bobcozzi/IBMi-iDive/releases/download/v1.1.5-windows/IBMi-iDive-1.1.5-windows-x64.msi).
Close iDive, run the MSI and launch **IBMi-iDive** from the Start menu.
The installer works for your Windows account. Microsoft Edge WebView2
Evergreen Runtime is required.

Windows releases now use the MSI only. The installer leaves any old
portable copy in place. After installing, launch **IBMi-iDive** from the
Start menu, check **Help → About iDive**, and replace any pinned shortcuts
that still point to the old executable.

In the installed copy, use **Check for Updates** or enable checking at startup.
Choose **Install Update and Restart** to download and verify a new release.
Save any unsaved work when prompted. Windows may show a SmartScreen warning
even for signed downloads.

### Other platforms

The macOS app ZIP and DMG are signed, notarized and stapled. Use the DMG for
a new installation or **Check for Updates** in a supported installation.
Keep the previous app backup until you verify the update. Each desktop
release includes SHA-256 checksums under **Assets**.

The Linux archive was built on Ubuntu 24.04 and requires GTK 4 and WebKitGTK
6.0. Updates are manual. Linux startup was smoke-tested on a virtual display
with the WebKit sandbox disabled for the CI environment; normal desktop and
IBM i connectivity testing have not yet been completed.

**Saving passwords on Linux** requires an unlocked Secret Service provider
on the user session's D-Bus. On Ubuntu, install GNOME Keyring with
`sudo apt install gnome-keyring` if you don't already have a provider.
Sign out and back in, then check that the login keyring is unlocked.
Under WSL, the Linux build still needs a Linux keyring. You can leave
**Save password** off and enter your password manually. The Linux archive
includes troubleshooting steps in `README.md`.

The [iPad App Store edition](https://apps.apple.com/app/ibmi-idive-for-mobile/id6837802973) has a separate release schedule. The 1.1.5 beta downloads and guide cover desktop. No IPA is distributed through GitHub.

<p align="center">
  <img src="media/iDive-splash.png" alt="iDive for IBM i" width="720">
</p>

## Start here

1. Connect with your IBM i host name, user profile and the TLS setting your administrator recommends.
2. In **Editor**, run `SELECT CURRENT SERVER FROM SYSIBM.SYSDUMMY1;` to verify the connection. Look for one row in **Results**.
3. Choose **View → Command Entry** to open the input area. If unavailable, turn on **Settings → Command Entry → Enable Command Entry**. Type `DSPLIBL` and press F4 to try the CL prompter.
4. For an interactive display, choose **View → 5250**. Both 5250 and Admin start hidden. Enable them in **Settings → Startup Panels** to keep them visible.

## What would you like to do?

| Task | Start in |
| --- | --- |
| [Import ACS profiles and 5250 sessions](USER_GUIDE.md#connections-and-acs-import) | Connections → Import… |
| [Set host and Telnet ports](HOST_REQUIREMENTS.md#services-by-task) | Connections → Security and Ports |
| [Create an SQL script and set up Auto Recall](USER_GUIDE.md#source-and-sql-scripts-editor) | Editor → Show SQL Scripts |
| [Find, edit and compare members](USER_GUIDE.md#find-and-compare-source-members) | Source Explorer → Find Source Member |
| [Map custom file types and edit RPG III](USER_GUIDE.md#language-associations-and-rpg-iii) | Settings → Editor → Language Associations |
| [Save a member and keep its change dates](USER_GUIDE.md#saving-source-and-change-dates) | Editor → File → Save As… |
| [Find changes by date](USER_GUIDE.md#finding-changes-and-inspecting-objects) | Editor → Calendar beside Find |
| [View or edit a data area](USER_GUIDE.md#finding-changes-and-inspecting-objects) | Object Explorer → Objects |
| [Run one statement or a batch](USER_GUIDE.md#running-sql-scripts) | Editor → Run Selected, Run to End or Run All |
| [Generate SQL and explore results](USER_GUIDE.md#sql-and-result-rows) | Object Explorer → Schemas |
| [Change a job’s library list](USER_GUIDE.md#jobs-and-library-lists) | Editor or Command Entry → Change Library List |
| [Prompt CL or retrieve a command](USER_GUIDE.md#command-entry) | Output Panel → Command Entry |
| [Compile and jump to an error](USER_GUIDE.md#compiling-and-building) | Editor → Compiler Settings |
| [Set up a terminal](USER_GUIDE.md#starting-a-5250-session) | View → 5250 |
| [Copy or save a 5250 screen](USER_GUIDE.md#5250-watermarks-and-screen-captures) | 5250 → Capture screen as… |
| [Find files, inspect ZIPs and view hex](USER_GUIDE.md#ifs-files-and-archives) | IFS Files |
| [Inspect output or change its properties](USER_GUIDE.md#spooled-files) | Spooled Files |
| [Investigate a waiting job](USER_GUIDE.md#messages-and-active-jobs) | Messages or Admin → Active Jobs |
| [Connect a local printer](USER_GUIDE.md#printer-configuration) | Peripherals → Printers |
| [Try signature capture](USER_GUIDE.md#signature-capture) | Peripherals → Signature Capture |

For the same guide from the desktop app, choose **Help → iDive User Guide**.
Host feature availability depends on IBM i release, PTF levels, configuration and authority.

## Rectangular copy and paste in the Editor

| Platform | Select a rectangle | Copy | Paste | Undo |
| --- | --- | --- | --- | --- |
| Windows and Linux | Hold **Alt** and drag with the left mouse button | **Ctrl+C** | **Ctrl+V** | **Ctrl+Z** |
| Mac | Hold **Option (⌥)** and drag | **⌘C** | **⌘V** | **⌘Z** |

For example, drag across a column of RPG field names and copy it. Open the
destination member in the same iDive window, click the top-left corner of
the destination block, and paste. Each row overwrites the selected width,
including any spaces you copied. Text to the right stays in place. One
Undo restores the whole block.

For text copied from another window or application, right-click in the
Editor and choose **Paste as Columns**.

## Multiple Connections and Auto Recall

In **Connections → Auto Recall**, enable **Recall Last SQL/CL Script** for
the working **SQL Script** tab. iDive saves changes on disconnect, reconnect
or normal exit. Use **File → Save** for an immediate save.

- **Host IBM i IFS and Local PC** keeps a local copy and a copy in the
  `iDive` folder under your IBM i home directory for the first connection to
  the host. Additional connections to that host use local copies.
- **Local File (PC only)** keeps the working script on this computer.
- Use **Connections → Load Script from Host** to retrieve a host copy on demand.
- Use **Save** to write edits back to a source member or named IFS file.
  See [Saving source and change dates](USER_GUIDE.md#saving-source-and-change-dates)
  before making a copy.

Disconnect and Reconnect on the Connections menu apply to the active
connection. Disconnect asks for confirmation unless disabled in Settings.
A reconnect keeps its connection number.

## Requirements

- An IBM i user profile and network access to the IBM i host servers.
- The IBM i host servers `*RMTCMD` and `*DATABASE` must be started (`*FILE` and `*NETPRT` for IFS and spooled-file images). See [IBM i host requirements](HOST_REQUIREMENTS.md) for ports, TLS, and connection troubleshooting.
- Windows requires Microsoft Edge WebView2 Runtime.

## Upgrading from IBMi-RUNSQL

iDive uses its own application name and identifier. On first launch it migrates
saved connections, settings, statement history and saved passwords from
IBMi-RUNSQL where they are available. Interface preferences stored by the
macOS app (theme, fonts, colors) start at their defaults. The old app can be
removed after you confirm your connections.

The earlier releases remain at
[bobcozzi/open-runsql](https://github.com/bobcozzi/open-runsql).

## Release History

See the [changelog](CHANGELOG.md). Download application binaries from GitHub Releases.

## Privacy

See the [privacy policy](PRIVACY.md). Desktop update checks and online help use GitHub. Review any examples you choose to post publicly.

## Source Availability

Current application source code is private. This repository's Git history and
release tags contain distribution documentation only.
