# BoneGyre Connector for Spine

Open effects in the licensed copy of Spine on your computer. [Download BoneGyre Connector](https://bonegyre.app/connector) for Windows, macOS or Linux. Opening effects in Spine comes with [Solo and Studio](https://bonegyre.app/#pricing).

## Open in Spine from chat

1. [Connect your agent](https://bonegyre.app/ai/agents) and activate Spine on your computer. In BoneGyre Connector 0.3 or later, choose **Get code** under **Open in Spine from chat**.
2. [Sign in with the account your agent uses](https://bonegyre.app/ai/agents?spine=1) and click **Create one-time code**. This disconnects any previous computer. Within five minutes, paste the code into **One-time code** in the connector and click **Link**. Never share your code or use one someone sends you.
3. Keep the connector running. You can close the browser. Ask your agent to open the effect in Spine and return the project with its images. Keep **Open in Spine after import** on for automatic opening. Turn it off to save without launching Spine.

Each request creates a new project under **Agent** in your export folder. The connector sends only the newly created project back. Download the ZIP within 30 minutes to keep the project and its images together. The separate `.spine` needs the `images` folder beside it.

If the connector is offline, download the `.bgspine` attachment and double-click it on a computer with the connector and Spine installed. Keep the extension. If an import is still running, check the **Agent** folder before opening a backup.

The optional link applies to one computer for 90 days. Choose **Disconnect** in the connector or [revoke the link](https://bonegyre.app/ai/agents?spine=1). An agent cannot use this link to read or modify your existing projects. You can still use the desktop app with the BoneGyre editor without linking your account.

## Install and use with the editor

1. **Install** the app for your system from the
   [latest release](https://github.com/gantaki/bonegyre-spine-connector/releases/latest):

   | System | File |
   |---|---|
   | Windows | `BoneGyre.Connector_<version>_x64-setup.exe` |
   | macOS, Apple silicon (*About This Mac* says *Chip: Apple M…*) | `BoneGyre.Connector_<version>_aarch64.dmg` |
   | macOS, Intel (*Processor: … Intel …*) | `BoneGyre.Connector_<version>_x64.dmg` |
   | Linux | `.AppImage` or `.deb` |

   First run only:
   - **Windows:** SmartScreen says "Windows protected your PC" — click
     *More info → Run anyway*.
   - **macOS:** drag the app to Applications and open it. If macOS won't
     open it, close the message, then go to System Settings → Privacy &
     Security, scroll down and click **Open Anyway** (it stays there for
     about an hour after the attempt) and confirm with your password.
     When it asks to access your Documents folder, click **Allow**: the
     exports land there.

2. **Open it.** A small window shows the Spine it found (*Spine 4.3.26*
   under its name) and whether BoneGyre is connected. Close the window —
   the connector stays in the tray. To keep it there after a reboot, turn
   on *Start with the system* behind the gear.

3. **In BoneGyre:** Export → Send to → **Spine** (or the timeline's
   **Open in Spine**) opens **Connect Spine**, which notices the running
   connector by itself. Chrome asks once whether BoneGyre may *access other
   apps and services on this device* — choose **Allow**. Firefox asks
   nothing. In **Safari**, which can't reach apps on your computer, exports
   download as a `.bgspine` file: open it from Safari's downloads and the
   connector takes it to Spine. (A BoneGyre that asks for a folder instead:
   pick the one the connector's window names, `Documents/BoneGyre Exports`.)

4. **Press Open in Spine** — the export button says what the click will do —
   or the timeline's **Open in Spine**. A few seconds later Spine opens with
   the project; the tray icon pulses while it is on its way. Export again
   after every change; the project is rebuilt and reopened.

## Updates

From 0.2.0 the connector keeps itself up to date: it checks this page's
latest release now and then and installs a newer one while nothing is on its
way to Spine (Linux `.deb`: reinstall to update). Each update is signed and
checked before it runs.

## Merge into your own project from the editor

Instead of a separate project beside the export, the effect can land inside
your `.spine` — merged into your skeleton, animations included:

1. In the connector window, **Add…** your `.spine` (or drop it on the
   window) — BoneGyre opens with it ready. The connector reads which Spine
   the project is saved in and works in that one, so your project stays in
   its version (shown under the project's ⟳ ✕ buttons); pick another there
   only to move the project on purpose.
2. Your skeleton is already a Spine Data layer in the viewport, and the
   export is already routed back into the project. (For a project added
   earlier: **Use in BoneGyre** beside it, or BoneGyre's Add menu →
   *From a Spine project*.)
3. Close the project in Spine, press **Open in Spine**. The connector
   imports the merged skeleton into your project as a new skeleton and
   opens it.

Each export adds a fresh skeleton; delete the one you no longer want. The
connector re-reads the project whenever you save it.

## Good to know

- Spine takes a few seconds per export — that is Spine starting.
- Spine imports data only into the version that exported it, so BoneGyre
  writes each export for the Spine that will open it: the connector lists
  your installed versions, BoneGyre opens the export in the newest one of
  the export's version (or the one you choose under *Send to → Spine → Open
  in*), and downloads a 3.x version through the launcher when you have none. If
  nothing fits, BoneGyre says so before you export and offers the matching
  version in one click.
- The generated `<project>.spine` is rebuilt from scratch on every export.
  Don't edit it in place: work in your own project and pull the effect in
  with File → **Import Project**.
- Spine never reloads an open project. Close the previous one before you
  export again, or open the fresh file from the folder.
- Clicked *Don't Allow* on macOS? The window says *No access to
  Documents*. Turn on *Documents Folder* under BoneGyre Connector in
  System Settings → Privacy & Security → Files and Folders. The connector
  carries on by itself; if it doesn't, quit it from the menu bar and open
  it again.
- Spine installed somewhere unusual? The window says *Spine not found* —
  click it (or the gear) and pick the launcher with *Change…* (`Spine.com`
  on Windows, `Spine.app/Contents/MacOS/Spine` on macOS, `Spine.sh` on
  Linux).

## Requirements

- Spine (Essential or Professional), launched and activated on this machine.
- For automatic opening from chat, a linked account and a running connector. For the editor, Chrome, Edge or Firefox can connect directly. Safari downloads an import package.

---

Spine is a trademark of Esoteric Software LLC. BoneGyre is not affiliated
with Esoteric Software.
