# BoneGyre Connector for Spine

Export from [BoneGyre](https://bonegyre.app) — the effect opens in Spine.

The connector is a small app in your tray. BoneGyre sends each export to it
— over this computer's loopback address, so there is no folder to pick —
and the connector uses the Spine editor's own command line to build a
`.spine` project from the exported skeleton and `images/`, then opens it.
It runs the Spine you already have installed and licensed; nothing is
bundled. Editor exports stay on this computer. Connecting an agent is optional.

## Open in Spine from chat

1. In BoneGyre Connector 0.3 or later, choose **Get code** under **Open in Spine from chat**.
2. Sign in on bonegyre.app with the account your agent uses. Create a one-time code and paste it into **Link** in the connector. Never paste a code someone else gives you or share yours in chat.
3. Keep the connector running. Ask your agent to open the effect in Spine. The connector builds a new project under **Agent** in the export folder. Turn off **Open after import** to save only.

The connector downloads a temporary export and sends back only the new project for a private 30-minute download. Keep the ZIP to retain the images. The agent cannot open your registered projects through this channel. When offline, open the **.bgspine** attachment yourself. To stop, choose **Disconnect** or [revoke the link](https://bonegyre.app/ai/agents?spine=1). The link expires after 90 days.

Opening exports in Spine comes with BoneGyre's **Solo and Studio** plans
([pricing](https://bonegyre.app/#pricing)).

## Setup

1. **Install** the app for your system from the
   [latest release](../../releases/latest):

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

## Merge into your own project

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
- Chrome or Edge for BoneGyre's folder export.

---

Spine is a trademark of Esoteric Software LLC. BoneGyre is not affiliated
with Esoteric Software.
