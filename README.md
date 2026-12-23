# Medical Calendar

A private, offline health log for Windows. Record medications, symptoms, vitals and appointments each day, review them on a calendar, and export a clean PDF report to bring to your doctor.

Native Windows app (C# / WPF on .NET 10). No account, no cloud — your data stays on your PC. Installs per-user and updates itself without touching your data.

![Today page](docs/screenshots/today.png)

| Calendar with day panel | Export for your doctor |
|---|---|
| ![Calendar](docs/screenshots/calendar-day-panel.png) | ![Export](docs/screenshots/export.png) |

[See a sample PDF report](docs/sample-report.pdf) (made from test data).

> **Not medical advice.** Medical Calendar is a personal record-keeping tool. It does not diagnose, recommend treatment, or check doses or drug interactions. Always follow your doctor's or pharmacist's instructions.

---

## Contents

- [Features](#features)
- [Install](#install)
- [Using the app](#using-the-app)
- [Your data](#your-data)
- [Troubleshooting](#troubleshooting)
- [Building from source](#building-from-source)
- [Project layout](#project-layout)
- [Developer notes](#developer-notes)
- [Releasing a new version](#releasing-a-new-version)
- [License](#license)

---

## Features

**Daily log (Today)**
- Four categories, each with a searchable, grouped list of common items:
  - **Medications** — pain & fever, allergy, digestion, cold & cough, respiratory, sleep, prescription, vitamins & supplements. Records dose and time.
  - **Symptoms** — general, pain, respiratory, digestive, mental & sleep, skin & eyes. Records severity (Mild / Moderate / Severe) and time.
  - **Vitals & measurements** — blood pressure, heart rate, temperature, SpO2, weight, blood glucose, sleep, water, steps and more. Records the value and time.
  - **Appointments** — doctor visits, tests and procedures. Records where/who and time.
- Free-text **Notes** for each day.
- Type to filter the list. Anything not in the list is saved to **My items** so it's there next time; remove it with the × in the list.
- Edit or delete any entry (hover it, or double-click it).
- Entries are kept in time order and saved automatically as you type.

**Calendar**
- Month view with colour-coded labels for each day's entries.
- Click a day to open an editable panel on the right without leaving the calendar.

**Export**
- Choose a period: last 7 days, 30 days, 3 months, 6 months, this year, all time, or custom dates.
- Choose what to include: any combination of medications, symptoms, vitals, appointments and notes.
- **PDF report (A4):** a summary per category (how often, worst severity, doses used, every vital reading), then a day-by-day log. Optional name at the top. Page numbers. Japanese text supported.
- **CSV** for Excel or other spreadsheets.

---

## Install

**Requirements:** Windows 10 (version 1809 or later) or Windows 11, 64-bit. Nothing else — .NET is included in the app.

### Installer (recommended)

1. Download `KomeiOkamoto.MedicalCalendar-win-Setup.exe` from the repository's **Releases** page.
2. Double-click it. It installs for your Windows user only. No administrator prompt, no questions. Medical Calendar opens when it's done and appears in the Start menu.

**Updates are automatic.** Each time the app starts, it quietly checks for a newer version and downloads it in the background. When it's ready, a **"Update ready"** box appears in the sidebar:

- Click **Restart to update** to switch now, or
- just keep working — the update installs itself when you close the app.

**Your data is never touched by an update.** The program is installed in `%LOCALAPPDATA%\KomeiOkamoto.MedicalCalendar`; your log lives in a separate folder, `%LOCALAPPDATA%\MedicalCalendar` (see [Your data](#your-data)). As an extra safety net, a copy of your data is saved to `backups\before-update-<old>-to-<new>-<time>.json` right before every update.

**Uninstall:** *Settings → Apps → Installed apps → Medical Calendar → Uninstall*. This removes the program only. Your data folder stays, so reinstalling later picks up where you left off. Delete `%LOCALAPPDATA%\MedicalCalendar` yourself if you also want to erase your log.

### Portable exe (no installer)

1. Get `MedicalCalendar.exe` from **Releases**, or [build it yourself](#building-from-source).
2. Put it anywhere and double-click it.

The portable exe uses the same data folder, but **does not update itself**: download the new exe and replace the old one. Your data is unaffected.

### "Windows protected your PC"

The installer and exe are not code-signed yet. If you **downloaded** them, Windows SmartScreen may show this warning the first time. To run anyway:

- Click **More info → Run anyway**, or
- Right-click the file → **Properties** → tick **Unblock** → **OK**.

Files you build yourself on your own PC never show this warning.

---

## Using the app

### Today
1. Click the name box in a card and start typing (e.g. `ibu`) or press **↓** to browse the full list.
2. Pick an item with the mouse or **↑/↓** and **Enter**.
3. Fill in the dose / severity / value, check the time, and press **Enter** or **Add**.

Use **‹ Today ›** at the top to log a different day.

### Calendar
Click any day to open it in the side panel. Edits there save immediately and update the calendar. Click the same day again, the ×, or press **Esc** to close it.

### Export
1. Pick a time period and tick what to include. The summary at the bottom shows how many days and entries will be exported.
2. Optionally enter the name to print on the report.
3. Click **Export PDF** (or **Export CSV**) and choose where to save. Downloads is suggested by default.
4. Use **Open** or **Show in folder** to find the file.

### Keyboard shortcuts

| Where | Key | Action |
|---|---|---|
| Today | ← / → | Previous / next day |
| Today, Calendar | T | Jump to today |
| Calendar | PgUp / PgDn, mouse wheel | Previous / next month |
| Item name box | ↓ / ↑, Enter, Esc | Browse, pick, close the list |
| Any card | Enter | Add (or Save when editing) |
| Anywhere | Esc | Cancel editing / leave a text box / close the day panel |

---

## Your data

Everything is stored **only on this PC**, in your user profile:

```
%LOCALAPPDATA%\MedicalCalendar\
├── data.json          ← all your entries, notes and custom items
├── backups\           ← one copy of data.json per day, newest 30 kept
└── error.log          ← technical errors only (no health data)
```

Paste `%LOCALAPPDATA%\MedicalCalendar` into the File Explorer address bar to open it.

- **No data leaves your PC.** The only network access is the installed app checking GitHub for a new version. It sends no health data. The portable exe never goes online.
- **Safe saving.** Changes are saved within half a second, written to a temporary file first and then swapped in, so a crash or power cut can't leave a half-written file.
- **Automatic backups.** Each day the app is opened, a copy of the data file goes into `backups\`.
- **Damaged file protection.** If `data.json` ever can't be read, the app keeps it untouched (as `data.unreadable-<date>.json`), loads the newest good backup, and tells you what it did.
- **Not encrypted.** The file is plain JSON protected by your Windows account. Anyone who can sign in as you can read it. Use BitLocker / Device Encryption if your PC is shared or portable.

**Back up or move to a new PC:** close the app, copy the whole `MedicalCalendar` folder, and put it in `%LOCALAPPDATA%` on the other PC.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| "Windows protected your PC" | See [above](#windows-protected-your-pc). |
| Export says Windows blocked saving | Windows Security's **Controlled folder access** blocks new apps from Documents/Desktop. Save to **Downloads**, or allow the app under *Windows Security → Virus & threat protection → Ransomware protection → Allow an app*. |
| Opening the app again does nothing | It's already running; the existing window is brought to the front. Only one copy runs at a time so two windows can't overwrite each other's saves. |
| Something went wrong / data looks missing | Look in `%LOCALAPPDATA%\MedicalCalendar\backups\` for earlier copies, and check `error.log`. To restore a backup: close the app, copy the backup over `data.json`, reopen. |

## License

Copyright (c) 2026 Komei Okamoto. All rights reserved.
This repository is source-available for viewing only. It is not open source.