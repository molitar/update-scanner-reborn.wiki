# User Guide

Update Scanner Reborn keeps a list of web pages, scans them now and then, and tells you when one has changed. This guide follows the order you will use it in.

## 1. The toolbar button and the sidebar

Click the toolbar button to open the popup:

| Button or item | What it does |
|---|---|
| **Show All Updates** | Opens every page that has changed, each in its own tab. |
| **New** | Opens the form for a new page with the title and address of the page you are looking at already filled in; press **Ok** to add it. |
| **Sidebar** | Opens the sidebar with your full list. |
| **Menu** | Global Settings, Scan All Pages, Backup Pages, Restore Pages, Help. |

The popup also lists the pages that have changed; click one to see what changed.

The **sidebar** shows all your pages and folders. Right-click an item for its menu: **New Page**, **New Folder**, **Scan Now**, **Settings** and **Delete**. A page that is being scanned shows a live indicator. Hover a page to see its last change and what is normal for it.

## 2. Adding pages and folders

- To add the page you are on, click the toolbar button and press **New**, then **Ok** in the form that opens.
- In the sidebar, right-click and choose **New Page** or **New Folder**. Use folders to group pages that should share settings.

## 3. How and when pages are scanned

Each page has an **Autoscan** interval (from *Often* to *Never*). Pages are scanned in the background without taking over your browser. **Scan Now** (sidebar) scans one page at once, and **Scan All Pages** (popup menu) scans everything; a page you ask for yourself goes ahead of the queue and the rest continue afterwards.

### Scan mode

The **Scan mode** setting decides how a page is captured:

- **Automatic (recommended):** works out the lightest mode that captures the page completely, **once**, on its first scan, and then keeps it. A site that is briefly down cannot push a page up to a slower mode later.
- **Standard:** quick HTML scan. About 10 seconds the first time, then about 2 seconds.
- **Dynamic:** renders the page in a background tab, for pages that need JavaScript. Typically about 15 seconds.
- **Popup:** renders the page in a separate window, for sites that only paint their pictures in a visible window or show a "verify you are human" check. About 30 seconds. If a check appears, the window is brought to the front, you get a notification, and the scan waits up to 90 seconds for you.

A mode you choose by hand is the mode that is used. **Lock scan mode** means it never changes for any reason. To make one page work out its mode again, choose Automatic (or turn the lock off) in its Page Settings; it is then checked once on its next scan. For a folder or for Global Settings, choose Automatic and tick the box **Apply this scan mode and lock to all existing links** (in a folder: *...in this folder*) under Scan mode.

The page header shows how a page was scanned, for example "last scanned today using dynamic at 21:36".

## 4. Seeing what changed

Click a changed page and choose **View Changes** in the dropdown (there is also **View Old Page** and **View New Page**). Changed text is highlighted in orange-brown, on light and dark pages alike.

The line at the top says how much changed, for example "56 changed, 16 over the 40 threshold". Hover it for a plain explanation, what is normal for that page, and the biggest highlighted pieces of text.

### Jumping from change to change

On a long page use the buttons under the dropdown:

- **Next** and **Previous** scroll to the next or previous change and flash it with an orange outline. The counter shows where you are ("Change 3 of 12").
- Highlights that sit close together count as **one change**.
- If you scrolled by hand, Next goes to the first change below where you are, and Previous to the one above. After the last change, Next returns to the first.
- The keyboard works too: **N** for next, **P** for previous.
- Changes inside parts of a page that stay on screen while you scroll (a sticky sidebar or a fixed bar) are still highlighted but are not stops.

The buttons only appear in **View Changes**, when something is highlighted.

## 5. Settings

Open **Page Settings** from the gear menu of a page, **Folder Settings** from a folder's Settings, or **Global Settings** from the toolbar popup's menu.

| Setting | Meaning |
|---|---|
| **Title / URL** | Name and address of the page (pages only). |
| **Autoscan** | How often the page is scanned. |
| **Change Threshold** | How many changed characters (letters and digits of visible text) a page may change before it counts as changed. Steps: every 10 up to 200, every 20 up to 300, every 25 up to 500, then every 100 up to 1500. Use a higher value for pages with counters or rotating content. |
| **Ignore changes to numbers** | Numbers, ratings and counts such as `72%` or `8.1K` are not changes. A highlighted date or time ("7 hours ago") counts as one change. |
| **Scan mode / Lock scan mode** | See section 3. |
| **Notifications** | Show a notification, for how long (or until clicked), and play a sound (default beep or your own file). |

**Page Settings** also lists how big the changes on recent scans were and offers a one-click suggested threshold that would have ignored the normal ones.

### Folders and Global Settings

Folder Settings and Global Settings are the **defaults for new links**: a new page starts with the settings of its folder, or the global ones. A box labelled **Apply to existing links** under a setting also changes that setting on the links that already exist (all of them for Global Settings, those in the folder and its subfolders for a folder). Every such box starts unticked, so nothing existing changes unless you tick it.

**Sorting:** tick *Sort alphabetically (A to Z)* in Global Settings or Folder Settings to sort everything at once. Numbers sort in order (Video 2 before Video 10), and it only reorders; nothing is renamed or removed. *List folders before links* is optional.

## 6. What counts as a change

Only what is showing counts. Dynamic and Popup scans mark parts of the page that are not visible (other carousel slides, closed menus, off-screen text), and those are ignored. Page titles, other head information, scripts, styles, `noscript` and `template` content are ignored too. Words that did not change are not highlighted, even when a site regenerates random ids on every load. If you change a page's scan mode or upgrade from an older version, rescan the page once.

## 7. Backups

- **Automatic:** your pages are copied into your bookmarks in an **Update Scanner Reborn** folder under *Other Bookmarks*: your folders and pages as ordinary bookmarks, plus a "Backup data" folder with a full backup for each of the last 14 days. Do not edit the backup folder.
- **To a file:** toolbar popup, **Menu**, **Backup Pages**. Do this before installing a new build.
- **Restoring:** **Menu**, **Restore Pages**. The Restore page lists the automatic backups, so you can go back to an earlier day, or restore from a file. Restoring **replaces all pages**, so a copy of the current pages is saved first.
- If the extension's storage is ever empty (for example when the browser gives it a new internal ID), it restores itself from the newest bookmark backup the next time it starts. If the page list suddenly shrinks to less than half, the earlier backup is kept and the smaller one is saved next to it.

## 8. Troubleshooting

- **A page shows too many or too few changes:** raise or lower the Change Threshold, tick *Ignore changes to numbers*, or set the scan mode by hand.
- **Pictures are missing in the saved page:** try the **Popup** scan mode for that page.
- **A scan asks you to verify you are human:** tick the box in the window that comes to the front; the scan waits for up to 90 seconds.
- **Something else:** a **bug** goes on the [Issues page](https://github.com/molitar/update-scanner-reborn/issues/new/choose); a **question**, or a **request or idea** for a new feature, goes in the [Discussions](https://github.com/molitar/update-scanner-reborn/discussions). Please say which Firefox version you use and what you did. The toolbar popup's **Menu** > **Help** opens the Issues page.
