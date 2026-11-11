# What's new in 5.3.0 (build 119)

Updating from 5.1.x? This page shows **what changed, where to find it, and how to use it**. The complete list is in the [changelog](https://github.com/molitar/update-scanner-reborn/blob/main/CHANGELOG.md); what is planned next is on the [[Roadmap]].

**Before you update:** open the toolbar popup, **Menu**, **Backup Pages**, and save a file. Update Scanner Reborn also keeps its own backups in your bookmarks, but a file of your own is the safest. Updating does not delete your links.

**On this page**

1. [Automatic scanning now steps up](#1-automatic-scanning-now-steps-up)
2. [Maximum Dynamic Scan Time](#2-maximum-dynamic-scan-time)
3. [Select parts: Include, Ignore, Exclude](#3-select-parts-include-ignore-exclude)
4. [Websites that are down](#4-websites-that-are-down)
5. [Delete all pages](#5-delete-all-pages)
6. [Scan Now goes first](#6-scan-now-goes-first)
7. [Things you might notice](#7-things-you-might-notice)

---

## 1. Automatic scanning now steps up

**Where:** **Scan mode** in Page Settings, Folder Settings and Global Settings (choose **Automatic (recommended)**).

Automatic now works in three stages and **stops as soon as one stage captures the page completely**:

| Stage | What it is | Time |
| --- | --- | --- |
| **1. Standard** | A quick HTML scan. It is retried while a page is still loading, and it is checked: a page that is only its outline (blank thumbnail placeholders, a list a script fills in later) is not accepted. | up to 10 seconds |
| **2. Dynamic** | The page is shown in a background tab and scrolled row by row, so pictures that load as you scroll load too. | up to the **Maximum Dynamic Scan Time** (next section) |
| **3. Popup** | The page is shown in a separate window, for sites that only paint in a visible window or show a "verify you are human" check. | about 30 seconds |

- **It remembers.** A link that needed Popup goes straight to Popup next time, and one that needed Dynamic starts at Dynamic. Choose Automatic again in Page Settings to make a link work it out again.
- **A mode you pick by hand is the mode that is used.** Only Automatic moves between modes. **Lock scan mode** means no other kind of scan is ever tried.
- **A site that is down cannot push a link to a slower mode.**
- The page header tells you how it was scanned ("last scanned today using dynamic at 21:36").

**If a page keeps getting an empty or incomplete copy:** set that link to **Dynamic** in Page Settings.

---

## 2. Maximum Dynamic Scan Time

**Where:** **Global Settings**, the **Dynamic scanning** box.

1. Open the toolbar popup, **Menu**, **Global Settings**.
2. Find **Maximum Dynamic Scan Time** and slide it from **20 to 45 seconds** (25 by default, steps of 1 second).
3. Press **Ok**.

![Global Settings, Dynamic scanning: Maximum Dynamic Scan Time](images/global-settings-dynamic-scan-time.png)

It is the **longest** a Dynamic scan may keep trying. A Dynamic scan finishes early as soon as the page is complete, so a bigger number does not make quick pages slower. In **Automatic**, a Dynamic scan that runs out of time moves on to Popup. Give very long galleries more time here instead of switching every link to Popup.

---

## 3. Select parts: Include, Ignore, Exclude

**Where:** the page view, **Select parts...** button (it was **Ignore parts...**).

1. Open a page in Update Scanner Reborn and press **Select parts...**. The saved page opens and a small floating window appears. Drag its title to move it.
2. Click the part of the page. Use **Up** and **Down** (or the arrow keys) until the cyan dashed outline covers exactly what you want.
3. Choose what **Add & Next** does:

   | Choose | When |
   | --- | --- |
   | **Include** | Only this area matters (a list of releases, a price). **Only the included regions count as changes.** The rest stays visible but is not compared. |
   | **Ignore** (default) | A rotating ticker, visitor counter or advert slot. Left out of the comparison but stays visible. |
   | **Exclude** | Adverts and menu items you do not want at all. Like Ignore, removed from the saved view, and can be copied as a uBlock Origin filter. |

4. Press **Add & Next**, pick more parts if you like, then **Finish**.

![The Select parts window with Include, Ignore and Exclude](images/select-parts-2-include-ignore-exclude.png)

**Seeing and changing your rules:** open **Page Settings** and press **Selected parts** (it was **Ignored details**). Every rule is listed. Each has **Remove** and a button that moves it to the next kind (**Make ignore**, **Make exclude**, **Make include**). You can also type a rule by hand.

![Page Settings, Selected parts: every Include, Ignore and Exclude rule of one link](images/select-parts-3-selected-parts-list.png)

**When parts overlap:** **Exclude** wins over **Ignore**, and **Ignore** wins over **Include**. With no Include rule the whole page counts, as before.

There is much more (the live-page picker, ad-heavy sites, blocking a script host, copying uBlock filters): see [[Ignoring Parts of a Page]].

---

## 4. Websites that are down

**Where:** you do not have to set anything. It happens during scans.

- A failed scan **never replaces your last good copy** of a page.
- The **first failure shows grey**. Hover the page in the sidebar to see the reason and when it will be tried again.
- **One recheck runs three hours later.** If the site is still unavailable the link turns **red**, you get a **"website still down" notification** once, and the toolbar badge shows the number of down sites with a red **!**.
- A good scan clears the colour. A page that is only down does not count as changed.
- Cloudflare error pages (such as error 521) are recognised.

---

## 5. Delete all pages

**Where:** **Folder Settings** (a single folder) and **Global Settings** (the whole list), in the **Delete pages** box.

1. Press **Delete all pages...** (in a folder: **Delete all pages in this folder...**).
2. Read how many pages (and folders) will be deleted. Tick **I understand that this cannot be undone.** Choose whether to delete the folders inside as well. Press **Continue**.
3. **Type DELETE** (for the whole list, **DELETE ALL**) and press **Delete**.

![The first of the two confirmations](images/global-settings-delete-all-pages.png)

Progress is shown page by page. **Cancel** or **Escape** leaves everything as it was. **Make a Backup Pages file first**: a deleted page cannot be brought back except from a backup.

---

## 6. Scan Now goes first

Right-click a page or folder and choose **Scan** (or use **Scan Now**): it goes **next**, ahead of the work already waiting. If that page is already being scanned, the running scan finishes and a fresh scan of it follows with your latest settings.

---

## 7. Things you might notice

- **A red or grey link** is a site that did not answer (section 4). It is not a change.
- **Sites that are down appear in the toolbar popup** as changed, so you notice them.
- **Scans of lazy-loaded galleries are more complete** and need Popup less often.
- **The new Include choice** is in the picker window next to Ignore and Exclude.
- **Backups carry the new settings:** Include, Ignore and Exclude rules, block counting and the dates-and-times setting are in **Backup Pages** and **Restore Pages**.
- For testers only, a hidden panel can keep screenshots of each Dynamic pass. It is off by default; click the arrow in the toolbar popup header seven times to show it.

**Questions or a feature request?** Start a [discussion](https://github.com/molitar/update-scanner-reborn/discussions). **Found a bug?** Open an [issue](https://github.com/molitar/update-scanner-reborn/issues/new/choose).
