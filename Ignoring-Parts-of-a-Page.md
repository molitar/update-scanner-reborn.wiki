# Selecting parts of a page: Include, Ignore, Exclude

Some pages have a part that changes on every scan whatever you do: a **rotating news ticker**, a "visitors online" or "page created in 2.1 seconds" box, a rotating banner, an advert slot. Those parts make the page look changed every time. **Select parts** tells one link to leave exactly those parts out (**Ignore** or **Exclude**), or to count **only** the parts you choose (**Include**).

The list is **per link**, not per folder or global: only specific sites need it.

## Picking a part

1. Open the page in Update Scanner and press **Select parts...** (next to the view dropdown). The saved page opens and a **small floating window** appears at the bottom right with the instructions and the buttons. Drag its title to move it out of the way; the page itself stays fully visible and clickable.
2. **Move the pointer** over the page: the part under it gets a thin cyan dashed outline.
3. **Click** the part. It gets a **4 px cyan dashed outline**, and the window says what it is and how many characters it holds.
4. **▲ Up** and **▼ Down** (or the **Up / Down arrow keys**) change the selection:
   - **Up** selects the box around it.
   - **Down** goes back inside, toward what you clicked.

   Keep going until the outline covers exactly the part you want to ignore. For a rotating item, pick the **whole box that holds it** (the ticker), not just the line of text that happens to be showing, so that the next rotation cannot fall outside it.
5. Press **Add & Next** (or **Enter**). The part is added to the list and greyed out on the page, and you can click the next part.
6. When you are done press **Finish**. A part that is still outlined is added first. **Escape** leaves without adding that last one. You return to the view you came from, now without the ignored parts.

Parts you have already added are drawn greyed out. Click one and the window says it already has a saved rule; to take it off press **Undo**, or use **Remove** in Page Settings under **Selected parts**. (In the live-page picker the button reads **Stop ignoring**.)

## Basic example: a forum home page

A forum home page has a rotating **News** line near the top and an **Info Center** at the bottom. Both change on every scan. This is how to ignore them.

**1. Click the part you want to ignore, then press Up to make the selection bigger.**
Clicking the news text selects just that paragraph (the cyan dashed outline). Press **Up** (or the Up arrow key) to select the box around it.

![Step 1: the news paragraph is selected; press Up to enlarge the selection](images/ignore-parts-1-click-then-up.png)

**2. Went too far? Press Down.**
One step too far up selected the whole top bar, which also holds the date and the "Unread Posts" / "Updated Topics" links. I don't want to ignore new-post counts, so I press **Down** to go back inside.

![Step 2: too far up, the whole top bar is outlined; press Down](images/ignore-parts-2-too-far.png)

**3. That is exactly the News box: press Add & Next.**
Only the News box is outlined now. There are more sections to ignore, so instead of Finish I press **Add & Next**. The News box is added to the list and I can pick the next part.

![Step 3: exactly the News box is outlined; press Add & Next](images/ignore-parts-3-add-next.png)

**4. Pick the next part.**
Scrolling down, I clicked the forum statistics. That selects only the lines of one block. I want more than that, so I press **Up**.

![Step 4: the forum statistics lines are selected; press Up](images/ignore-parts-4-forum-stats.png)

**5. Block just this portion and press Finish.**
Now the whole "Forum Stats" and "Users Online" area is outlined. This is the site's information area, and the owners may put other information there later, so I ignore only these two blocks and not the whole Info Center. Then I press **Finish**.

![Step 5: the Forum Stats and Users Online area is outlined; press Finish](images/ignore-parts-5-finish.png)

**6. The result: nothing counted.**
Back in **View Changes** the page now reads **nothing counted** and nothing is highlighted. The News line and the Info Center still change every time, but they are no longer compared, so they can no longer make the page look changed. A real change somewhere else, a new thread for example, is still found.

![Step 6: View Changes says nothing counted after the News box and the Forum Stats area are ignored](images/ignore-parts-6-nothing-counted.webp)

You can add as many ignored sections as you wish. Each one is listed under **Selected parts** in Page Settings, where it can be removed again.

## After ignoring: set the threshold

Ignoring removes the parts that are never interesting. What is left is the part you do want to hear about, and the **Change Threshold** in Page Settings decides **how much of it has to change before you are alerted**.

- **0 (all changes)** alerts on any change at all, even one word.
- **Higher steps** ignore small changes and alert only when more than that has changed. Without block counting the threshold is a number of **characters** of visible text (letters and digits): 5, 10, 15 and so on up to 50 in steps of 5, then 60 to 200 in steps of 10, then wider steps up to 1500.
- With **Count each changed block (post, item) as one change** the threshold is a number of **blocks** instead (1 to 25, then 30, 35, 40, 45, 50, 60, 70). See [[Listing Pages and Blocks]].

**How to pick one:**

1. Ignore the parts that change on every scan (this page), and turn on **Ignore changes to numbers** and **Ignore changes to dates and times** if counters and clocks are the problem.
2. Open **View Changes** after a few scans. The line at the top says how much changed, for example "56 characters changed, 16 over the 40 threshold", and the hover text says what is normal for this page.
3. Set the threshold just **above what is normal** for the page, so ordinary small edits stay quiet and a real change still alerts you. **Page Settings** offers a one-click **Ignore normal changes** that picks that value.
4. If you are alerted for things you do not care about, raise the threshold a step or ignore one more part. If you miss real changes, lower it.

On a page like this forum, ignoring the News line and the Info Center and keeping a low threshold gives you an alert only for what matters: new or edited threads.

## What happens to an ignored or excluded part

It is left out of **both** saved pages before anything is compared. So nothing inside it can create a change, a highlight, a count or a Next / Previous stop. That holds in the scan itself and in the Changes view, for every scan mode, and together with the other options (numbers, dates and times, block counting).

The difference is what you see: an **ignored** part stays visible in the views, but nothing in it is ever compared. An **excluded** part is also removed from the views (**View Old Page**, **View New Page**, **View Changes**), and can be copied as a uBlock Origin filter.

## Pop-ups, chat widgets and banners

A page saved while it showed a subscribe box, a donation banner, a chat widget or a cookie notice shows it again in the page views, and it cannot be closed there: the page's own scripts are switched off in Update Scanner's views.

- **Hide pop-ups** (on the row with Previous / Next) hides everything that floats over the saved page. Press it again (**Show pop-ups**) to bring them back. It only affects the view you are in; nothing is saved.
- To get rid of one for good, pick it with **Select parts...**, choose **Exclude** and press **Add & Next**. An excluded part is hidden in **View Old Page**, **View New Page** and **View Changes**, as well as left out of every comparison. Only the picker shows it (greyed out), so you can put it back.

## Advanced example: hiding menu items and banners

(The basic example above shows the picker step by step. This one goes further.)

Select parts is not only for things that change. You can also use it to take banners and menu entries you do not care about out of a scan, and to browse the page in the **View Changes** view without them. This example uses a site (called **Site Example 1** here) with two big banners and a menu of which I only want to keep **Explore**. For this we choose **Exclude**, because an excluded part disappears from the view completely.

**1. Decide what to hide.**
The page has two banners and a menu. With Update Scanner Reborn I can hide them from the scans and still browse the page in the change view. First I hide **Menu Item 1**.

![Step 1: two banners and a menu; the first menu item to hide is Menu Item 1](images/ignore-adv-1-two-banners.png)

**2. Press Select parts, choose Exclude and click the entry.**
Pressing **Select parts...** and clicking the menu entry selects its title (the cyan dashed outline).

![Step 2: the title is selected](images/ignore-adv-2-menu-item-selected.png)

**3. Up selects the whole menu, which is too much.**
Two more presses of **Up** select the entire menu and would let me hide all of it. But I want to keep **Explore**, so I need to stop one level short.

![Step 3: Up selected the whole menu, including Explore](images/ignore-adv-3-up-selects-menu.png)

**4. Down once, and it is exactly that menu entry.**
I press **Down** one time, so only the entry (its list item) is outlined, then **Finish**.

![Step 4: one step down, only the Menu Item 1 entry is outlined](images/ignore-adv-4-down-one.png)

**5. It is gone from the page.**
The entry is now hidden from the view completely, and nothing in it can count as a change.

![Step 5: the entry is hidden from the menu](images/ignore-adv-5-hidden.png)

**6. Changed your mind? Open Select parts again.**
Pressing **Select parts...** again shows what was excluded as a pale ghost.

![Step 6: the excluded entry shows as a ghost](images/ignore-adv-6-ghost.png)

**7. Click the ghost: it says it already has a rule.**
Clicking it (and pressing **Up** to select the whole entry) shows that it already has a saved rule, and the button says **Already added**. To put the entry back, press **Undo**, or open Page Settings and press **Remove** under **Selected parts**.

![Step 7: a saved part says it already has a rule](images/ignore-adv-7-stop-ignoring.png)

**8. Now hide every menu entry except Explore, one after the other.**
I click the first entry, press **Up** until it is outlined (the entry, not the whole menu), and press **Add & Next**. Then I click the next entry and repeat, until all the ones I want gone have been added.

![Step 8: pick an entry, Up until it is outlined, then Add & Next](images/ignore-adv-8-next-button.png)

**9. Progress.**
Here is the page after a few of them. Only the entries I did not pick are left.

![Step 9: part of the menu hidden](images/ignore-adv-9-progress.png)

**10. The finished menu.**
Everything I did not want is hidden and only **Explore** is left. The same list is used by every scan and every view of this link, and it is saved in your backups.

![Step 10: only Explore is left in the menu](images/ignore-adv-10-final.png)

### Hiding the banners too

The two banners can be hidden the same way, and with a single entry instead of one each.

**11. Click a banner.**
Click the first banner. The outline (the cyan dashes) is just that one banner.

![Step 11: the first banner is outlined](images/ignore-adv-11-banner-selected.png)

**12. Press Up until both are inside the outline.**
I pressed **Up** once. The dashed outline now surrounds both banners together, so one **Add & Next** (or **Finish**) hides them both.

![Step 12: the outline covers both banners](images/ignore-adv-12-both-banners.png)

**13. A clean page.**
The banners are gone, and the page can be read without them. You can scroll down it, or use the **Previous** and **Next** change buttons, with no adverts in the way.

> **Good to know:** excluding parts only cleans up the saved copy of the page so that changes are easier to see. It does not change the real site and it does not make the saved view work like the live site. Links still work, but script-driven things such as the **Explore** menu and the search button do not, because the view shows a saved copy without the page's scripts.

![Step 13: the page without the banners](images/ignore-adv-13-clean.png)

If you picked something by mistake, use **Undo** or **Clear all** (below).

## Include, Ignore or Exclude

![The picker window: Include, Ignore, Exclude above Add & Next](images/select-parts-2-include-ignore-exclude.png)

The picker window has three choices above its buttons. They decide what **Add & Next** does:

| Choice | Use it for | What happens |
| --- | --- | --- |
| **Include** | One area is all you care about: the list of releases, a price, a "latest posts" column | **Only the selected regions count as changes.** The rest of the page stays visible but is not compared. |
| **Ignore** (default) | Things you still want on the page, but not counted as changes: news, tickers, counters | Left out of the scans and counts. Stays visible inside Update Scanner Reborn. |
| **Exclude** | Things you do not want at all: adverts, menu items | The same as Ignore, removed from the saved view, and also saved as a rule you can copy into uBlock Origin. |

How they combine:

- With **no Include rule** the whole page counts, as always.
- With an **Include rule** only the included regions are compared. Changes to the page's head (title, meta tags) do not count.
- **Exclude wins over Ignore, and Ignore wins over Include.** An ignored ticker inside an included column is still left out.
- **Selected parts** in Page Settings lists every rule. Each has **Remove** and a button that moves it to the next kind: an Include rule offers **Make ignore**, an Ignore rule **Make exclude**, an Exclude rule **Make include**. **Add a rule by hand** has an Include choice as well.
- All three kinds are saved with **Backup Pages** and brought back by **Restore Pages**.

### Hiding excluded parts without uBlock Origin

Turn on **Hide excluded parts on sites** in the toolbar **Menu** and Update Scanner keeps your **Excluded** parts hidden whenever you open a page of that site (the rules of all your scanned pages on the same site apply). It is off by default. It hides after the page loads and does not stop an advert from downloading, so people who want real blocking can still copy the filters for uBlock Origin below.

### Making an exclusion permanent in uBlock Origin

1. Pick the ads and menu items with **Exclude** selected.
2. Press the **Copy filters** icon (the clipboard with an arrow, at the top right of the toolbar popup) to copy the excluded parts of **all** your links. (For one link, open its **Page Settings** and press **Copy as uBlock filters** under the ignored parts list.)
3. In uBlock Origin open **Dashboard**, **My filters**, and paste. Press **Apply changes**.

The text looks like this:

```
! ==== Update Scanner Reborn: start ====
! Created by Update Scanner Reborn, exported 2026-11-06

! site-example-1.com (Site Example 1) - excluded parts saved 2026-11-06
site-example-1.com##ul.nav-links > li:nth-child(2)
site-example-1.com##div.banners
! ==== Update Scanner Reborn: end ====
```

Each site has its own heading with the site name, the names of your links on it and the date. The start and end lines let you replace the whole block when you paste again, instead of adding duplicates. uBlock Origin has no way for another add-on to add filters, so the text is copied and you paste it yourself. In **Page Settings** press **Selected parts** to open the list at the bottom of the window; there you can switch any part between **Make exclude** and **Make ignore**, remove one, or **Clear all**.

## Picking on the live page

The picker above works on the **saved copy** of a page. A bar that a script slides in later is not in that copy. To pick something as you see it on the real site:

1. Open the site in a tab (it must be one of your scanned pages).
2. Press the toolbar button, then the **picker icon** (the eyedropper at the top right of the popup).
3. A small window appears on the page. Choose **Ignore** or **Exclude** (Exclude is for ads and menus, and is also copied for uBlock Origin), click the part, use **Up / Down** until the outline covers exactly that part, and press **Add & Next**. An excluded part is hidden while you pick so you can see the result.
4. Press **Finish** (or Escape). The page is put back as it was, and the parts are saved to the link, where **Selected parts** lists them.

## Clicking in some places opens an ad

Some pages put a **see-through layer** over the page. You cannot see it, but clicking in certain places opens an ad. In **Pick on this page** press **Find hidden click layers**: the layers that take clicks without showing anything are outlined in red and listed. Click one in the list to select it (the window shows its rule), then press **Add & Next** with **Exclude** chosen. With **Hide excluded parts on sites** on, it is gone on every visit.

### When excluding one layer does not stop the ad

Some ad sites make their see-through layers with new random names on every visit, or open the ad with a script that listens to your clicks, so hiding one element is not enough. The picker window has two site-wide buttons for this (turn on **Hide excluded parts on sites** in the toolbar Menu first, then reload the site after pressing them):

- **Make hidden click layers click-through on this site:** your clicks pass through see-through layers to the real page.
- **Block pop-ups opened by scripts on this site:** new windows and tabs that the page's own script asks for are refused. Links you click yourself still open.

## A part that is not in the saved page

A bar that a script slides in on the live site (a promotion bar, a cookie strip) is not in the saved copy of the page, so you cannot click it in the picker. In **Page Settings** press **Selected parts**, type its CSS selector in the box and press **Add**, choosing **Exclude** (also copied for uBlock Origin) or **Ignore**. To get the selector, right-click the part on the live site, choose **Inspect**, right-click its line in the Inspector and choose **Copy, CSS Selector**.

## Ad-heavy sites: looking through layers, blocking a script host

- **Empty click layers are looked through while you select.** An advert's see-through overlay can sit over the cards. The picker finds the card or picture under it without changing the saved page.
- **"Unstable element".** A rule made only of positions in the page (the third box, the second child) is refused: ad networks rebuild those elements on every load and the rule could later hide something unrelated. Choose a stable part, turn on the automatic click-layer protection, or block the script host.
- **Select a visible ad / iframe** lets you select a real, visible advert without running its click.
- **The live picker works on any page of a monitored site,** not only the exact address you scan. If the site is not monitored the window tells you to add a page of it first.
- **Block a script host on this site:** type an **exact host name** of a third-party script (for example `ads.example.net`; no wildcards, never the site itself). **Block third-party frames on this site** blocks external iframes for the whole site and is **off by default**, because some sites need them for their videos. Both work only for sites you monitor, only while **Hide excluded parts on sites** is on, and only for what you chose; everything else loads as normal. Reload the website after saving. Remove a rule under **Saved parts** to unblock it. This is what the **webRequest** and **webRequestBlocking** permissions are for.

## Undo, and starting over

If you ignored something you did not mean to, you can put it back:

- **Stop ignoring one part:** in the picker, click the greyed-out part. The button then reads **Stop ignoring**.
- **Undo:** the **↶ Undo** button in the picker window steps back through your changes to the list, one at a time. It also brings back a list that was just cleared.
- **Clear all:** the **Clear all** button in the picker window removes every ignored part of this page. Because it is easy to press by mistake it asks for a second press ("Really clear 3?", within 4 seconds). **Undo** brings the parts back.
- **In Page Settings:** the **Ignored parts of this page** list has a **Remove** button for each part and a **Clear all** button under the list. Press **Ok** to save.

Nothing here changes the saved pages: ignored parts are only left out when a page is shown or compared, so clearing the list brings the whole page back.

## The list in Page Settings

**Page Settings** has an **Ignored parts of this page** list with a **Remove** button for each part (hover a name to see its selector). Press Ok to save.

## How a part is remembered

As a **CSS selector** built to be stable: an id when the page has a good one, otherwise a short chain of tags, classes and positions. Classes that look generated (long strings of letters and digits) or that describe a state ("active", "open", "current") are not used, because they change.

While the picker is open it says how many of your ignored parts it **could not find** on the page shown. If a site changes its page structure, remove that part and pick it again.

## Tips

- Prefer the box around a changing item to the item itself.
- If a part is hard to select, press **Up** until the outline covers it, or **Down** to get back inside.
- For a changing number or time only (a counter, a clock) the settings **Ignore changes to numbers** and **Ignore changes to dates and times** are simpler.
