# User Guide

Update Scanner Reborn keeps a list of web pages, scans them now and then, and tells you when one has changed. This guide follows the order you will use it in.

## 1. The toolbar button and the sidebar

Click the toolbar button to open the popup:

| Button or item | What it does |
|---|---|
| **Show All Updates** | Opens every page that has changed, each in its own tab. |
| **New** | Opens the form for a new page with the title and address of the page you are looking at already filled in; press **Ok** to add it. |
| **Sidebar** | Opens the sidebar with your full list. |
| **Menu** | Page Settings (for the page in the current tab), Global Settings, Scan All Pages, Hide excluded parts on sites (on or off), Copy uBlock Filters, Backup Pages, Restore Pages, Help. |

The popup also lists the pages that have changed; click one to see what changed.

The **sidebar** shows all your pages and folders. Right-click an item for its menu: **New Page**, **New Folder**, **Scan Now**, **Settings** and **Delete**. A page that is being scanned shows a live indicator. Hover a page to see its last change and what is normal for it.

## 2. Adding pages and folders

- To add the page you are on, click the toolbar button and press **New**, then **Ok** in the form that opens.
- In the sidebar, right-click and choose **New Page** or **New Folder**. Use folders to group pages that should share settings.

## 3. How and when pages are scanned

Each page has an **Autoscan** interval (from *Often* to *Never*). Pages are scanned in the background without taking over your browser. **Scan Now** (sidebar) scans one page at once, and **Scan All Pages** (popup menu) scans everything; a page you ask for yourself goes ahead of the queue and the rest continue afterwards.

### Scan mode

The **Scan mode** setting decides how a page is captured:

- **Automatic (recommended):** steps up and **stops as soon as one stage captures the page completely**. **Standard** first (up to 10 seconds, retried while the page loads), then **Dynamic** (up to the **Maximum Dynamic Scan Time**, see below), then **Popup** as the last fallback. It remembers what a page needed: a link that needed Popup goes straight to Popup next time, one that needed Dynamic starts at Dynamic. A site that is briefly down cannot push a page up to a slower mode.
- **Standard:** quick HTML scan. About 10 seconds the first time, then about 2 seconds.
- **Dynamic:** renders the page in a background tab, for pages that need JavaScript. The page is scrolled row by row at a human pace so lazy-loaded pictures load; it finishes as soon as the page is complete. Typically about 15 seconds.
- **Popup:** renders the page in a separate window, for sites that only paint their pictures in a visible window or show a "verify you are human" check. About 30 seconds. If a check appears, the window is brought to the front, you get a notification, and the scan waits up to 90 seconds for you.

A mode you choose by hand is the mode that is used. **Lock scan mode** means it never changes for any reason. To make one page work out its mode again, choose Automatic (or turn the lock off) in its Page Settings; it is then checked once on its next scan. For a folder or for Global Settings, choose Automatic and tick the box **Apply this scan mode and lock to all existing links** (in a folder: *...in this folder*) under Scan mode.

**Maximum Dynamic Scan Time** (Global Settings, *Dynamic scanning*) is the longest a Dynamic scan may keep trying: **20 to 45 seconds in 1-second steps, 25 by default**. It applies to Dynamic scans and to the Dynamic stage of Automatic, where a Dynamic scan that runs out of time moves on to Popup.

**When a website is down.** A failed scan never replaces your last good copy. The first failure shows **grey** (hover the page in the sidebar for the reason). **One recheck runs three hours later.** If the site is still unavailable the link turns **red**, you get one **"website still down" notification** and the toolbar badge shows the number of down sites with a red **!**. A good scan clears it. Cloudflare error pages (such as error 521) are recognised.

**Scan Now / right-click Scan goes next.** For a page and for a whole folder it goes ahead of the work already waiting. If that page is already being scanned, the running scan finishes and a fresh scan of it follows.

The page header shows how a page was scanned, for example "last scanned today using dynamic at 21:36".

## 4. Seeing what changed

Where a page opens: from the sidebar or the toolbar popup it replaces the tab you are looking at when that tab is an Update Scanner page **or is already on the same site** as the link. When you are on a **different** site, it opens in a new tab to the right of the current one (closing it returns you to the site). Ctrl-click or middle-click always opens a new tab.

Click a changed page and choose **View Changes** in the dropdown (there is also **View Old Page** and **View New Page**). Changed text is highlighted in orange-brown, on light and dark pages alike.

How much changed is in the view dropdown, for example "View Changes (56 chars, 16 over)" or, with block counting, "View Changes (9 blocks)". **Hover the dropdown** for a plain explanation, what is normal for that page, and the biggest highlighted pieces of text. (The number of places is the separate "N changes" counter beside Next / Previous.)

### Jumping from change to change

On a long page use the buttons under the dropdown:

- **Next** and **Previous** scroll to the next or previous change and flash it with an orange outline. The counter shows where you are ("Change 3 of 12").
- Highlights that sit close together count as **one change**.
- If you scrolled by hand, Next goes to the first change below where you are, and Previous to the one above. After the last change, Next returns to the first.
- The keyboard works too: **N** for next, **P** for previous.
- Changes inside parts of a page that stay on screen while you scroll (a sticky sidebar or a fixed bar) are still highlighted but are not stops. If the only highlights are in such a part, they are used as the stops (the part is outlined). If the highlights are in parts that are not showing at all, the bar says how many and the buttons are greyed out.
- With block counting on (see [[Listing Pages and Blocks]]), every changed block is **one** stop.
- **Order:** Next goes in reading order: the top-left change first, then to the right along the row, then the next row down from the left. Previous goes the same way backwards.

The buttons only appear in **View Changes**, and only when something is highlighted. A page with no highlight has nothing to jump to.

## 5. Settings

Open **Page Settings** from the gear menu of a page (or from the toolbar popup's **Menu** while you are on that page), **Folder Settings** from a folder's Settings, or **Global Settings** from the toolbar popup's menu.

| Setting | Meaning |
|---|---|
| **Title / URL** | Name and address of the page (pages only). |
| **Autoscan** | How often the page is scanned. |
| **Change Threshold** | How many changed characters (letters and digits of visible text) a page may change before it counts as changed. Steps: 0 (all changes), every 5 up to 50, every 10 up to 200, every 20 up to 300, every 25 up to 500, then every 100 up to 1500. Use a higher value for pages with counters or rotating content. |
| **Ignore changes to numbers** | Numbers, ratings and counts such as `72%`, `8.1K` or "24 Guests" are not changes, wherever they are in the text, and a lone clock time (`08:46:42`) counts as a number. |
| **Ignore changes to dates and times** | Dates and times are not changes: a running clock, `Today at 7:46 PM`, `October 29, 2026`, `2026-10-29`, `7 hours ago`. Off by default. Without it, a changed date or time counts as one change. |
| **Count each changed block (post, item) as one change** | For listing pages: a post or item with anything changed counts as one change, and the Change Threshold becomes a number of blocks (1 to 25, then 30, 35, 40, 45, 50, 60, 70). Off by default. See [[Listing Pages and Blocks]]. |
| **Blocks this alike count as the same** | With block counting, a slider from 1% to 100% (60% by default): a block that is at least this much the same (by words) as a block of the old page is not a change. Also on the tuning bar of the Changes view (the gear button next to the block option in Page Settings shows it), where the counts follow it live. See [[Listing Pages and Blocks]]. |
| **Selected parts** | **Include**, **Ignore** and **Exclude** rules of this link: count only an area, or leave out a rotating news ticker or a visitor counter. Add them with **Select parts...** in the page view; remove or change them here. Per link only. See [[Ignoring Parts of a Page]]. |
| **Scan mode / Lock scan mode** | See section 3. |
| **Page is translated by the browser** | Turn on for a link Firefox translates: its Popup scan pauses a little longer on the first sweep so the translation can finish. Off by default (fastest scan). See [[Pages Translated by the Browser]]. |
| **Notifications** | Show a notification, for how long (or until clicked), and play a sound (default beep or your own file). |

**Page Settings** also lists how big the changes on recent scans were and offers a one-click suggested threshold that would have ignored the normal ones.

### Folders and Global Settings

Folder Settings and Global Settings are the **defaults for new links**: a new page starts with the settings of its folder, or the global ones. A box labelled **Apply to existing links** under a setting also changes that setting on the links that already exist (all of them for Global Settings, those in the folder and its subfolders for a folder). Every such box starts unticked, so nothing existing changes unless you tick it.

**Delete all pages.** Folder Settings has **Delete all pages in this folder...** and Global Settings has **Delete all pages...**. It deletes the pages in one go and can include the folders inside. It asks twice: tick **I understand that this cannot be undone**, then **type DELETE** (DELETE ALL for the whole list). Cancel or Escape leaves everything as it was. Make a **Backup Pages** file first.

**Sorting:** tick *Sort alphabetically (A to Z)* in Global Settings or Folder Settings to sort everything at once. Numbers sort in order (Video 2 before Video 10), and it only reorders; nothing is renamed or removed. *List folders before links* is optional.

## 6. What counts as a change

Only what is showing counts. Dynamic and Popup scans mark parts of the page that are not visible (other carousel slides, closed menus, off-screen text), and those are ignored. Page titles, other head information, scripts, styles, `noscript` and `template` content are ignored too. Words that did not change are not highlighted, even when a site regenerates random ids on every load. If you change a page's scan mode or upgrade from an older version, rescan the page once.

## 7. Backups

- **Automatic:** your pages are copied into your bookmarks in an **Update Scanner Reborn** folder under *Other Bookmarks*: your folders and pages as ordinary bookmarks, plus a "Backup data" folder with a full backup for each of the last 14 days. Do not edit the backup folder.
- **To a file:** toolbar popup, **Menu**, **Backup Pages**. Do this before installing a new build.
- **What is saved:** every link and folder with all of its settings, and the Global Settings, including block counting and its Alike setting, dates and times, translated pages, the tuning bar and the **Include, Ignore and Exclude parts** of each link. Restoring brings them all back.
- **Restoring:** **Menu**, **Restore Pages**. The Restore page lists the automatic backups, so you can go back to an earlier day, or restore from a file. Restoring **replaces all pages**, so a copy of the current pages is saved first.
- If the extension's storage is ever empty (for example when the browser gives it a new internal ID), it restores itself from the newest bookmark backup the next time it starts. If the page list suddenly shrinks to less than half, the earlier backup is kept and the smaller one is saved next to it.

## 8. Troubleshooting

- **A page shows too many or too few changes:** raise or lower the Change Threshold, tick *Ignore changes to numbers*, or set the scan mode by hand.
- **A listing page (forum, blog, shop) shows hundreds of changes for a couple of new posts:** tick *Count each changed block (post, item) as one change* and slide *Blocks this alike count as the same* toward Loose if reworded posts keep showing up. See [[Listing Pages and Blocks]].
- **One part of a page changes on every scan (a news ticker, a visitor counter):** press *Select parts...* in the page view and pick it. See [[Ignoring Parts of a Page]].
- **Text flips between languages, or half of a page is translated:** the browser's own page translation is rewriting the page while it is scanned. Turn on *Page is translated by the browser* for that link. See [[Pages Translated by the Browser]].
- **Highlights are pale yellow and there are no Next / Previous buttons:** the buttons only appear when something is highlighted. Pale highlights were a bug when a captured page had a slow or blocked image (fixed in 5.1.22); update.
- **Pictures are missing in the saved page:** try the **Popup** scan mode for that page.
- **A scan asks you to verify you are human:** tick the box in the window that comes to the front; the scan waits for up to 90 seconds.
- **Something else:** a **bug** goes on the [Issues page](https://github.com/molitar/update-scanner-reborn/issues/new/choose); a **question**, or a **request or idea** for a new feature, goes in the [Discussions](https://github.com/molitar/update-scanner-reborn/discussions). Please say which Firefox version you use and what you did. The toolbar popup's **Menu** > **Help** opens the Issues page.
