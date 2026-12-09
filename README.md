# TWRP for iPhone

A pixel-faithful **Team Win Recovery Project** look-alike that runs as a real iPhone / iPad app. It is a joke recovery: every button, log and terminal is simulated and nothing on your device is touched.

<p align="center">
  <img src="docs/boot.png" width="19%" alt="Boot screen">
  <img src="docs/main.png" width="19%" alt="Main menu">
  <img src="docs/install.png" width="19%" alt="File browser">
  <img src="docs/slider.png" width="19%" alt="Zip queue">
  <img src="docs/log.png" width="19%" alt="Install log">
  <img src="docs/passcode.png" width="19%" alt="Passcode lock">
</p>

## Features

- Apple-style **boot sequence** with a verbose kernel log (toggle *Verbose boot* in Settings)
- TWRP **main menu** in the real order: Install, Wipe, Backup, Restore, Mount, Settings, Advanced, Reboot
- **Status bar** like the real recovery: blue bar with `CPU: n%` (random), the time, and `Battery: n%` (your **real iPhone battery**)
- A **zip file browser** like the real one: a pretend /sdcard with lots of random files, Name/Date/Size sorting, a queue of up to 10 zips, and a different log for every zip (bad zips fail)
- **Random logs** for every action and the newer **TeamWin splash** on boot and reboot; Reboot, Wipe, Backup and Mount use the two-column Android TWRP layout
- **Pretend iOS filesystem**: switch Select Storage to `/` and add, rename, delete or lock things in `/var`, `/private`, `/System`, `/Applications` (all fake, your real files are never touched)
- **Passcode locks** for zips and folders, set in Settings > File Manager; opening or installing a locked file asks for the code every time
- Install, Backup, Restore and Wipe flows with the blue-arrow **swipe slider** and a live log
- A **TWRP-style on-screen keyboard** (number hints above the keys, long-press for the hint, `?123` page) for the terminal and file manager
- Fake terminal (`ls`, `whoami`, `uname`, `uptime`, `df`, `free`, `mount`, `ps`, `reboot`, `help`, ...)
- **Device Info** and **Partition Details** screens (Advanced)
- **Theme colors** (blue, green, red, orange, purple) and a **brightness** dimmer (Settings)
- **Log** screen that records what you ran during the session
- Screen lock after 5 seconds of inactivity (can be turned off)
- **Settings** with working options (status bar items, 24-hour clock, auto-lock, verbose boot)
- **File Manager** (Settings > File Manager) to add and delete files and folders in the fake `/sdcard`, saved on your device
- Works fully offline: the whole app is one file, `index.html`

## Screens

| Main menu | Install | Restore | Backup log |
|---|---|---|---|
| <img src="docs/main.png" width="200"> | <img src="docs/install.png" width="200"> | <img src="docs/restore.png" width="200"> | <img src="docs/log.png" width="200"> |

## Get the IPA

1. Open the **Actions** tab and pick the latest **Build IPA** run on `main`.
2. Download the **TWRP-Unsigned-v1.1** artifact and unzip it to get `TWRP-Unsigned-v1.1.ipa`.
3. Install it with [Sideloadly](https://sideloadly.io), [AltStore](https://altstore.io) or TrollStore. The IPA is unsigned, so Sideloadly and AltStore sign it with your Apple ID.

You can also run the workflow yourself with **Run workflow**.

## Project layout

| Path | What it is |
|---|---|
| `index.html` | The entire app (UI, logic, icons) |
| `ios/App.swift` | Small iOS shell: shows `index.html` full screen and sends the battery level to the status bar |
| `ios/Info.plist` | App name, bundle ID, iOS 15+ |
| `ios/icon.png` | App icon |
| `.github/workflows/build.yml` | Builds the unsigned IPA on a macOS runner |

## Try it in a browser

Open `index.html` in any browser. On desktop, the battery shows if your browser supports it.

## Credits

Made by **Vsak Tech**. TWRP is a trademark of Team Win; this project is an unofficial parody and is not affiliated with them.
