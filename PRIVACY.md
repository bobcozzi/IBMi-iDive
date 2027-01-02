# Privacy Policy

iDive for IBM i (macOS, Windows and Linux) and IBMi-iDive Mobile (iPad), by Bob Cozzi.

Effective January 2, 2027.

## Summary

iDive connects directly from your device to the IBM i systems you choose. You do not need an iDive account. Desktop update checks contact GitHub. Optional desktop AI features can send information to an agent or provider you choose.

## What the app handles

- **Connection details**: host names, user profile names, and your connection preferences. These are saved on your device. You can also save connections, settings and history to your IBM i for import on another device.
- **Passwords**: stored only if you turn on "Save password", in the operating system's secure credential store (the Keychain on Apple devices). iDive uses saved IBM i passwords to authenticate to the system you select. Never paste credentials into a chat or issue report.
- **Your work**: SQL and CL scripts, statement history, query results, and spooled file or IFS downloads you request. These stay on your device and IBM i unless you choose to share them. The optional Auto Recall feature saves your editor script either to a file on your device or to the iDive folder in your own IBM i home directory, as you choose.
- **Files you export**: results, spooled files, and IFS files you save are written to locations you pick on your device.

## Optional AI Agent Support on desktop

AI Agent Support is off by default. While it is off, iDive does not look for installed agents, query local model servers or prompt you to enable them. When you enable support and apply the setting, iDive checks for installed agent programs on your computer. Choosing **Find models** requests a list of models from the local server you specify.

When you chat, your selected agent may send your requests, conversation context and shared information to its provider. Sharing an open source member includes a snapshot of unsaved changes and the saved text. Access to the local member history archive requires a separate opt-in. An agent may also have its own access to files, project folders, tools and network services. A local server can forward requests to a cloud provider.

Check your provider's data handling and retention rules before sharing confidential information. **End sharing** stops further access through that share. Turning off **Enable AI Agent** and choosing **Apply** ends active iDive agent conversations and sharing. Neither action erases data already sent. See [AI Agent Support](USER_GUIDE.md#ai-agent-support) for controls and limits.

## Desktop updates and support

Manual and automatic update checks request the public release list from GitHub. If you download an update, GitHub also serves the requested files. These requests include ordinary connection information such as your IP address. iDive does not include IBM i credentials, source members or query results in update checks.

**Report an Issue** opens GitHub in your browser. Public issue reports and attachments are visible to others. Remove credentials and confidential information before posting.

## What the app does not do

- It does not use analytics, advertising, or crash-reporting services.
- It does not use your location. The iPad app's operating system settings include a location usage description only because a system component requires one.

## Security

Connections to IBM i can use TLS when your system is configured for it. You control whether to enable "Secure TLS" for each connection. Data you store on your device is protected by your device's own security.

## Your choices

You can delete saved connections, saved passwords, and saved scripts in the app at any time.

## Children

The app is a professional tool for IBM i administrators and developers and is not directed at children.

## Changes

If this policy changes, the new version will be posted here with a new effective date.

## Contact

Questions can be raised at https://github.com/bobcozzi/IBMi-iDive/issues.
