---
description: "Learn when to use a Kiosk window, switch Profiles, move a page into a Space, choose which links open in Kiosk, and restore an automatically archived page."
---

# Kiosk

A Kiosk is a lightweight window for one page. It lets you open a link away from your tabs and sidebar, look through it, and decide whether it belongs in one of your Spaces.

Use a Kiosk for links that may be useful but have not earned a permanent place yet. An article from Mail, a document from Messages, or a link you want to check without interrupting your current work can all stay in their own window. Close the Kiosk when you are done, or move the page into a Space if you want to keep it.

A Kiosk is temporary and does not return when Phi restarts.

## Open a page in Kiosk

There are three common ways to open one:

| Where the link is                           | What to do                                                                |
| ------------------------------------------- | ------------------------------------------------------------------------- |
| On a page in Phi                            | Right-click the link and choose **Open in Kiosk**.                        |
| On a page in Phi, with the shortcut enabled | Hold Command and Option, then click the link.                             |
| In another app                              | Turn on **Open external links in Kiosk** under **Settings → Navigation**. |

A Kiosk opened from a page in Phi uses that page's Profile. A link opened from another app uses your last-used Profile.

## Open Kiosk from any app

Press **⌘⌥N** to open a new Kiosk window. To use this shortcut while another app is active, open **Settings → Navigation → Kiosk** and turn on **Open Kiosk when pressing ⌘⌥N in any app**.

To change the key combination, open **Settings → Shortcuts**, find **New Kiosk Window** under **File**, and set your preferred shortcut. The Navigation switch displays the shortcut you choose.

## Open matching links with URL Rules

Use a URL Rule when links to a site should always open in Kiosk.

1. Open **Settings → Navigation**.
2. Under **URL Rules**, click **Manage URL Rules…**.
3. Add a rule for the domain or URL you want to match.
4. Choose **Kiosk** as the destination.

Links that match the rule now open in a Kiosk window. This works well for sites you want to keep outside your Spaces unless you decide to move the page later.

## Switch Profiles

The current Profile appears on the left side of the address bar.

1. Click the Profile name.
2. Choose another Profile from the menu.

Phi opens the current page again with the Profile you chose. The account you see on the site may change because each Profile has its own cookies and signed-in sessions. Anything you have not submitted on the page, such as text in a form, may be lost when the page reloads.

## Open the page in a Space

The **Open in [Space]** control is on the right side of the Kiosk toolbar.

- Click the main part of the control, or press **⌘O**, to move the page into the Space shown in the toolbar.
- Click the arrow, or press **⌘⇧O**, to open the menu and choose another Space.

These are the default shortcuts. To change them, open **Settings → Shortcuts → Kiosk & Peek** and look for **Open Kiosk or Peek in current Space** and **Show Kiosk "Open in" Menu**.

The page becomes a regular tab in the selected Space. Moving it to another Space may reload the page, so submit or save any work first.

## Choose when Kiosk opens

Open **Settings → Navigation**, then find **Kiosk**.

- **Open external links in Kiosk** sends links from apps such as Mail and Messages to their own Kiosk windows. Turn it off to open those links in a regular Phi window.
- **Open Kiosk when clicking links with ⌘⌥ held** lets you hold Command and Option while clicking a link in Phi. Turn it off if you do not want that gesture to open a Kiosk.

These switches do not remove the **Open in Kiosk** item from a link's right-click menu.

## Automatically archive inactive Kiosk windows

Open **Settings → Navigation → Kiosk** and set **Archive inactive Kiosk windows after** to **1 hour**, **6 hours**, or **12 hours**. The default is **Off**. This setting applies across Profiles, independently of [tab archiving](/tab-management/#automatically-archive-inactive-tabs).

The idle time starts when you switch away from the Kiosk window. A Kiosk playing audio, using the microphone or camera, or sharing the screen stays open while that activity continues. Once the window has been idle long enough, Phi closes it and saves the page in that Profile's History.

To bring the page back, open History in the same Profile, select **Archived**, and choose **Kiosk** from the filter menu. Right-click the entry and choose **Restore**. The page reopens as a regular tab in a Space.

## What's next

- [Spaces & Profiles](/spaces/), how workspaces and browsing data fit together.
- [Peek View](/peek/), how to preview a link without leaving the page you are reading.
- [Incognito Spaces](/incognito/), how to browse without keeping history, cookies, or site data.
