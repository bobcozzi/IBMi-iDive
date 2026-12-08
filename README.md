# iDive for IBM i

A desktop SQL and CL client for IBM i by Bob Cozzi. iDive continues the
IBMi-RUNSQL product line (last release 2.0.7) under a new name, starting at
version 1.0.0.

This public repository contains release downloads, user information, and the
changelog. Application source code and ongoing development are maintained in a
private repository.

## Downloads

Download installers and executables from
[GitHub Releases](https://github.com/bobcozzi/IBMi-iDive/releases).

| Platform             | Release                                                                                            |
| -------------------- | -------------------------------------------------------------------------------------------------- |
| macOS, Apple Silicon | [1.0.10 macOS](https://github.com/bobcozzi/IBMi-iDive/releases/tag/v1.0.10-macos)                  |
| Windows, x64         | [1.0.10 Windows](https://github.com/bobcozzi/IBMi-iDive/releases/tag/v1.0.10-windows)              |
| Linux, x64           | [1.0.10 Linux](https://github.com/bobcozzi/IBMi-iDive/releases/tag/v1.0.10-linux)                  |
| iPad                 | [iDive for Mobile on the App Store](https://apps.apple.com/app/ibmi-idive-for-mobile/id6837802973) |

Choose the `.dmg`, `.zip`, or Linux `.tar.gz` under the release's **Assets**
section. SHA-256 files are attached to each release.

The macOS application ZIP and DMG are signed, notarized, and stapled. The
Windows ZIP contains the signed and timestamped executable. The public Windows
release provides the ZIP and SHA-256 only, not a standalone executable asset;
extract the ZIP before launching. The Windows build has **not been runtime-tested
on Windows** or newly checked with Microsoft Defender. Signing does not guarantee
that SmartScreen warnings will disappear. Microsoft Edge WebView2 Runtime is
required.

The Linux archive was built on Ubuntu 24.04 and requires GTK 4 and WebKitGTK
6.0. Updates are manual. Linux startup was smoke-tested on a virtual display
with the WebKit sandbox disabled for the CI environment; normal desktop and
IBM i connectivity testing have not yet been completed.

Version 1.0.2 adds verified automatic update installation and restart on macOS
through Settings > Support. Earlier versions without that action require a
manual download. Windows updates remain manual. Automatic updates retain a
previous-app backup beside the installation; do not remove it until the updated
app has been verified.

iPad downloads and updates are available through the [Apple App Store](https://apps.apple.com/app/ibmi-idive-for-mobile/id6837802973); no IPA is distributed through GitHub.

<p align="center">
  <img src="media/iDive-splash.png" alt="iDive for IBM i" width="720">
</p>

## Features

- SQL scripts and results, CL commands and prompting, result exports, and SQL
  INSERT/UPDATE copy.
- Connection-scoped SQL variables, positional/named bind values, and prompts
  for missing values. These substitute SQL text locally, not prepared parameters.
- Per-connection SQL isolation and autocommit settings. Defaults are `*NONE`
  and autocommit on; profile changes apply to subsequent connections only.
  For manual transactions, explicitly `COMMIT` or `ROLLBACK` before disconnecting.
- Spooled files (SCS and AFPDS viewing), IFS browsing, message queues and
  inquiry replies, and Admin panels.
- Auto Recall of the editor session, saved to the IBM i IFS (`/iDive` folder in
  your home directory) or to the local PC only. With several connections to
  the same host, only the first uses the host copy; the others keep local
  scripts, and Connections > Load Script from Host pulls the host script in on
  demand.
- Auto-refresh for Admin views and Message queues, and a kiosk (fullscreen)
  mode that shows only the list, for example *MSGW messages or job queues with
  jobs waiting.
- Export and import your connections, settings, and statement history through
  the IBM i home folder to set up another PC or iPad. Saved passwords are not
  exported.
- Connects directly to IBM i with Go. Java is not required.

Host feature availability depends on IBM i release, PTF levels, configuration,
and authority.

## Multiple Connections and Auto Recall

Auto Recall keeps the SQL/CL script for each connection between sessions.

- The first connection to a host and user saves its script on the IBM i host
  (`/iDive` folder in your home directory) and loads it when you connect. If
  the host has no saved script, the copy on your PC is used.
- If you open a second connection to the same host, the last saved script is
  not loaded from the host. Each additional connection keeps its own script
  on your PC and starts empty when it has none.
- To pull the host's saved script into a connection on demand, choose
  Connections > Load Script from Host.
- Disconnect and Reconnect, also on the Connections menu, apply to the active
  connection. Disconnect asks for confirmation unless disabled in settings;
  a reconnect keeps its connection number.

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

See [CHANGELOG.md](CHANGELOG.md). Binaries are distributed as release assets,
not committed to the repository's Git tree.

## Privacy

See the [privacy policy](PRIVACY.md). iDive sends your data only to the IBM i systems you connect to.

## Source Availability

Current application source code is private. This repository's Git history and
release tags contain distribution documentation only.
