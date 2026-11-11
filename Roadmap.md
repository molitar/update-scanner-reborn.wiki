# Roadmap

Every release of Update Scanner Reborn so far, newest first, and where ideas for the next one go.

**Future plans:** one: a **Chrome version** (see [What is next](#what-is-next)). Everything else planned for this stage is done, and the next step is **your feedback**. If something would make Update Scanner Reborn work better for you, tell us in [Discussions](https://github.com/molitar/update-scanner-reborn/discussions) (or open an [issue](https://github.com/molitar/update-scanner-reborn/issues/new/choose) for a bug). Requests that can be done will be added to this page as planned items, and moved into the release history when they ship. The newest request to ship was **Delete all pages**.

The full, detailed list for each release is in the [changelog](https://github.com/molitar/update-scanner-reborn/blob/main/CHANGELOG.md). For a guided tour of the newest release, see [[Whats New in 5.3.0]].

---

## Release history

### 5.3.0 build 119 · 2026-11-11 · preview
*The biggest update so far. It includes every test build from 5.1.7 to 5.3.0.119.*

- **Automatic scanning steps up** through Standard, Dynamic and Popup, stops as soon as one captures the page, and remembers what each page needed.
- **Maximum Dynamic Scan Time:** a global slider, 20 to 45 seconds. Better Dynamic scanning means Popup is needed much less often.
- **Select parts: Include, Ignore, Exclude.** Count only one area, or leave out a ticker, counter or advert. Works on the saved page and on the live page, with tools for ad-heavy sites.
- **Count changed blocks** (a post or item counts once), with a live tuning bar, **ignore dates and times**, and a **Page is translated by the browser** option.
- **Websites that are down:** your last good copy is kept, one recheck after three hours, then a red status, a notification and a badge count. Cloudflare error pages are recognised.
- **Delete all pages** in Folder and Global Settings, behind two confirmations.
- Right-click **Scan** goes first; backups carry all the new settings.

### 5.1.6 · 2026-11-03
- **Next / Previous** buttons jump from change to change in the Changes view (keys **N** and **P**). Highlights that sit together count as one stop, and sticky parts of a page are skipped.

### 5.1.5 · 2026-11-03
- Help opens this project's issue page. Global Settings and New open in a tab beside the current one.
- Includes everything from 5.1.2 and 5.1.4.

### 5.1.4 · 2026-10-14
- **Faster scans:** Standard about 10 seconds the first time, then about 2 seconds; Dynamic about 15 seconds.
- **Automatic scan mode and a Lock switch.** A mode you pick by hand is the mode that is used.
- Simpler Folder and Global Settings, settings that open in their own tab, and captures that keep pictures at their original size.
- A "verify you are human" check in a Popup scan brings the window to the front and waits for you.

### 5.1.2 · 2026-10-13
- **Sort** your folders and links A to Z (numbers in order), in Global and Folder Settings.

### 5.1.1 · 2026-10-13
- **Folder Settings** gained the Autoscan interval.

### 5.1.0 · 2026-10-13
- **Backups that survive a reinstall:** your pages are copied into your bookmarks, with 14 daily backups and an automatic restore if the extension's storage is ever empty.
- **Only what you can see counts:** hidden carousel slides, closed menus and off-screen text are ignored, and scripts and styles never show up as changes.
- **Change size and thresholds:** finer steps (up to 1500 characters), changes measured in letters and digits, ignore numbers, dates and times counted as one change, and a suggested threshold from your recent scans.
- A clearer Changes view that says how much changed and how far over or under your threshold.

### 5.0.0
- First Update Scanner Reborn source release: a modern continuation of the original Update Scanner for Firefox 140 and newer.

---

## What is next

**One thing is planned: a Chrome version.** Beyond that, nothing is scheduled and the plan is to listen.

| How | What to send |
| --- | --- |
| [Discussions](https://github.com/molitar/update-scanner-reborn/discussions) | A request or idea: say what you are trying to do and on which site. |
| [Issues](https://github.com/molitar/update-scanner-reborn/issues/new/choose) | A bug: what happened, on which page, and the Update Scanner Reborn version. |

Ideas that are planned will be listed here under **Planned**. Once they ship they move up into the release history.

### Planned

| Plan | Notes |
| --- | --- |
| **Port to Chrome** | Bring Update Scanner Reborn to Google Chrome, so the same page monitoring, scan modes and settings work there. There is no release date yet. Progress will be posted here and in [Discussions](https://github.com/molitar/update-scanner-reborn/discussions). |
