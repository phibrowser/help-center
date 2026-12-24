---
description: "Find quick answers about Phi Browser layouts, Spaces, Incognito Spaces, bookmarks, Split View, sync, AI features, Private AI, Phi Sentinel, Phi Link, pricing, privacy, and Time Machine Backups."
---

# Frequently Asked Questions

Quick answers to common questions about Phi Browser, grouped by topic. For the bigger picture and the "why" behind how Phi is built, read the [Guide](/what-is-phi-browser/). New to Phi Browser? See [Getting Started](/get-started/).

## Layouts & Navigation

::: details What are the three layout modes?
Phi has three modes that trade screen space for familiarity. **Performance** gives the most room to the page and uses the vertical sidebar for tabs and bookmarks. **Balanced** keeps the sidebar but adds a URL bar above the content. **Comfortable** looks closest to a traditional browser, with tabs on top and a visible URL bar. You pick one during onboarding and can change it anytime.
:::

::: details Which layout should I start with?
If you are switching from Chrome or Safari, start with **Comfortable** for the easiest transition. If you want a modern sidebar browser with a visible address bar, try **Balanced**. If you want maximum page space, use **Performance**. See [Switching to Phi](/switching-to-phi/) for the fuller migration guide.
:::

::: details Why a vertical sidebar?
Most modern screens are wide, not tall. Vertical space is what you run out of first when reading, writing, or researching, so a vertical sidebar makes better use of the shape of modern displays and leaves more room for the actual page.
:::

## Spaces & Profiles

::: details What is the difference between a Space and a Profile?
A **Space** is a workspace in the sidebar with its own name, icon, color, and bookmarks. A **Profile** is the isolation layer underneath it: each Profile has its own cookies, history, logins, and extensions. Spaces organize how things look and feel; Profiles decide what is kept separate. For the full picture, see [Spaces & Profiles](/spaces/) in the Guide.
:::

::: details Can one Profile have several Spaces?
Yes. Each Space belongs to exactly one Profile, but a Profile can back several Spaces. Spaces that share a Profile share the same logins. Whether they share pinned tabs depends on the pinned tab scope you choose. To keep two Spaces fully separated, cookies and signed-in accounts included, give them different Profiles.
:::

::: details How do I create a Space?
Create a Space from the Spaces strip in the sidebar. Give it a name and choose which Profile it belongs to, or create a **New Profile** there if the Space should be fully separate.
:::

::: details What happens when I switch Spaces?
The sidebar's tabs, bookmarks, and theme change to match the Space, and Phi brings up the Space's window (opening one if needed). Pinned tabs change or stay visible according to the Space, Profile, or App scope selected in **Settings → Spaces**.
:::

::: details Does each Space have its own bookmarks and theme?
Yes. Every Space has an independent set of bookmarks and can use its own color theme or **Follow Global**. You can also rename a Space and change its icon from its menu.
:::

::: details What are URL Rules?
URL Rules open matching sites in a regular Space, Incognito, or Kiosk, no matter where you click or type the link. Manage them under **Settings → Navigation**. You can match by domain suffix, exact domain, "domain contains," or a host plus path prefix. Set a rule to **Ask every time** to get an **Open in which Space?** prompt instead of routing silently. When several rules match, the most specific one wins.
:::

::: details What happens if I delete a Space?
Deleting a Space also removes the bookmarks and URL Rules that belong to it. This cannot be undone. Space-scoped pinned tabs belonging to that Space are removed too; Profile-scoped and App-scoped pinned tabs stay. The Profile with its cookies, history, and logins is not deleted by removing a Space. The last remaining Space cannot be deleted; see the next question.
:::

::: details Is there a default Space that cannot be deleted?
No. Any Space can be deleted, including the one Phi created when you first opened it. The one rule is that Phi always keeps at least one regular Space, so **Delete** is not offered while a single Space remains. Create another Space first, then delete the one you no longer want. Incognito Spaces do not count toward that one; they are closed rather than deleted.
:::

::: details How is this different from Arc and Dia?
Phi keeps **Spaces** as the visible workspace layer and **Profiles** as the isolation layer underneath. That is close to Arc's two-layer model, while Dia uses Profiles more directly as workspaces in separate windows. For the full comparison, see [Switching to Phi](/switching-to-phi/).
:::

## Incognito Spaces

::: details What is an Incognito Space?
A private Space in the sidebar. It appears in the Spaces strip like any other Space, but an in-memory session backs it and nothing about it is written to disk. Open one with **File → New Incognito Space**; a single one is named **Incognito**, and several open at once are numbered **Incognito 1**, **Incognito 2**, and so on. For the full picture, see [Incognito Spaces](/incognito/) in the Guide.
:::

::: details Do Incognito Spaces share a session with each other?
Yes. All open Incognito Spaces share one private session, so sign in to a site in one and you are signed in to it in the others. That session is separate from your regular Profiles and also from the classic **New Incognito Window**, whose session never mixes with it.
:::

::: details What is unavailable in an Incognito Space?
Bookmarks and pinned tabs are not shown and cannot be created, the assistant chat and the Memory button are unavailable, importing browser data is blocked, and only extensions you have allowed to run in incognito are active. The theme is fixed to Phi's dark Incognito look; the icon can be changed, but the choice dies with the Space.
:::

::: details What happens when I close an Incognito Space?
Phi asks **"This will also close this Incognito Space, are you sure?"** (check **Do not ask again** to skip it from then on), closes the Space's windows, and removes it from the strip. When the last Incognito Space window closes, or Phi quits, the shared private session is destroyed. Files you downloaded stay on your Mac.
:::

::: details Can URL Rules send a site to an Incognito Space?
Yes. The URL Rules editor offers one generic **Incognito** target alongside your regular Spaces and Kiosk. A rule never points at a specific Incognito Space, since those exist only while open. When such a rule matches, Phi uses a live Incognito Space or opens a new one on demand. Routing is one-way: rules never pull a navigation out of a private session back into a regular Space.
:::

::: details Do extensions work in an Incognito Space?
Not unless you allow them individually, as in any Chromium-based browser. The private session is always built on your default Profile, so only that Profile's extensions can run there. In a window on the default Profile, choose **Manage Extensions** from the Extensions menu (or type `phi://extensions`), open the extension's **Details**, and turn on **Allow in Incognito**. Extensions installed on other Profiles never appear in an Incognito Space, and new extensions cannot be installed from inside a private session.
:::

::: details Are Incognito Spaces included in Time Machine Backups?
No. Snapshots exclude them entirely, because their sessions are meant to die with their windows, so restoring a backup never brings an Incognito Space back.
:::

## Bookmarks & tabs

::: details Why do bookmarks feel different in Phi?
Phi treats bookmarks as part of your active browsing workspace, not a hidden archive you open twice a year. Saved pages stay visible and accessible in the sidebar rather than buried in a menu.
:::

::: details How do bookmarks work in Comfortable Mode?
Comfortable Mode behaves much like Chrome. Show the bookmark bar with **View → Always Show Bookmark Bar**. There is also a **Bookmarks** menu in the menu bar, available in every layout mode.
:::

::: details How do bookmarks work in Balanced and Performance Mode?
There is no traditional bookmark bar in these modes. Instead, drag a tab into the sidebar to bookmark it. The sidebar becomes the main place you organize pages.
:::

::: details Why are tabs and bookmarks in the same sidebar?
They are two ends of the same thing: the pages you care about. Tabs are what you are using now; bookmarks are what you have saved. Keeping them together reflects how you constantly move between those states.
:::

::: details What is the difference between pinned tabs and bookmarks?
Pinned tabs sit at the top of the sidebar for pages you live in, like favorite tools or dashboards. Bookmarks sit below them and store pages you want to keep for later without keeping them active.
:::

::: details What happens when I click a bookmark?
It opens in place, so the bookmark's sidebar entry becomes its live tab instead of spawning a throwaway tab. If the bookmark is already open, clicking it just activates that tab rather than making a second copy. Close the page and the bookmark stays in the sidebar, ready to reopen.
:::

::: details Are bookmarks and pinned tabs per Space?
Bookmarks are always per Space, and each Space keeps its own set. Pinned tabs can be scoped to one Space, shared by Spaces using the same Profile, or shared across the App. Choose the scope in **Settings → Spaces**. **Profile** is the default. See [Bookmarks & Pinned Tabs](/bookmarks/#choose-a-pinned-tab-scope).
:::

::: details How do I pin or unpin a tab?
Right-click a tab and choose **Pin**, or drag it into the pinned grid at the top of the sidebar. **Unpin** returns it to the tab list. You can reorder pinned tabs by dragging, and use **Pin Split** to keep a Split View as one pinned item.
:::

::: details How do I return a pinned tab or bookmark to its original page?
Double-click the pinned tab, or click the favicon of a bookmark that is open as a tab. To keep the current page, hold **Command (⌘)** while you double-click the pinned tab or click the bookmark's favicon. The current page moves to the tab list as a separate tab, and the pinned tab or bookmark returns to its original URL.
:::

::: details Can I stop links in pinned tabs and bookmarks from opening in a Peek?
Yes. Turn off **Automatically peek from pinned tabs and bookmarks** in **Settings → Navigation**. Links to other sites then open as new tabs, and Shift-click still opens a Peek when you want one. Turn off **Enable Peek View** to switch the feature off entirely. See [Peek View](/peek/).
:::

::: details Is this similar to Arc or Dia?
Yes. Phi uses the same broad living-sidebar idea, where saved pages stay visible and pinned pages sit at the top, while keeping its own bookmark tree and behavior. See [Switching to Phi](/switching-to-phi/) for the migration comparison and [Bookmarks & Pinned Tabs](/bookmarks/) for the feature details.
:::

## Split View & Tab Groups

::: details How should I think about Tabs, Split View, and Tab Groups?
Tabs are your current pages. Split View shows up to four pages in one window. Tab Groups collect related pages together by project or topic.
:::

::: details What is Split View?
Split View shows two to four pages side by side or stacked. You can keep a draft, its source material, and a reference page visible while you write.
:::

::: details How do I create a Split View?
Select two to four tabs, right-click the selection, and choose **Open as Split**. To start with a link, Option-click (⌥-click) an eligible link to open it beside your current page. See [Split View](/layouts/#split-view) for how to add or resize panes.
:::

::: details What are Tab Groups?
Tab Groups let you collect related tabs into one named group, handy for a project, trip, research topic, or shopping session.
:::

::: details How do Split View and Tab Groups work together?
They are designed to work together: you can use Split View inside a group and move split tabs into or out of a group, keeping related work organized instead of floating as loose tabs.
:::

::: details Can the assistant understand a Split View or a whole Tab Group?
Yes. When you chat from a Split View, you can ask about the pages in it. You can also attach a whole Tab Group to ask about related pages together.
:::

::: details Are Tab Groups the same as bookmarks?
No. Tab Groups organize pages you are actively working with; bookmarks store pages for later use.
:::

## Sync

::: details Does Phi sync between Macs?
Yes. Sign in to the same Phi account on each Mac and set it up in **Settings → Sync**. Spaces, Profiles, bookmarks, pinned tabs, URL Rules, supported settings, and each Profile's browsing history sync, encrypted on your Mac before upload. Passwords, cookies, autofill, open tabs, keyboard shortcuts, Memory, and Phi Chat conversations do not; see [why a second Mac is missing them](/sync/#missing-shortcuts-and-open-tabs). If you choose **Use your account's data** while adding a Mac, Phi deletes that Mac's own Phi data first and replaces it with your account's. See [Sync](/sync/) in the Guide.
:::

::: details Why is one Mac stuck on Sync did not finish?
Usually because it holds pinned tabs it cannot place: its **Pinned tabs** row in **Details** shows **Held** with a number while the other Mac says **Up to date**. The common cause is two Default Profiles that were not matched to each other during setup. Removing that Mac from sync and setting it up again fixes it. See [One Mac says Sync did not finish](/sync/#held-pinned-tabs).
:::

::: details What happens if I lose my recovery code?
If you still have a Mac that is set up for sync, you can add new Macs by approving them from it. The code itself is shown once, is never sent to us, and cannot be re-sent, replaced, or reset. If the Mac you have is the only one set up for sync, **Reset sync** on it deletes your account's sync data so you can set up sync again with a new code; your local browsing data stays. Lose the code and every Mac that is set up, and nothing can unlock the encrypted copy in your account. See [Forgot your recovery code?](/sync/#forgot-your-recovery-code) in the Guide.
:::

::: details Can I remove a Mac I no longer have?
Not yet. Each Mac removes itself, from **Settings → Sync** under **Removal**. A Mac you have lost stays on the account and keeps receiving changes for as long as it is signed in. Removing a Mac also does not change the account's encryption keys, so what that Mac had already synced stays on it. The last Mac you still have can remove itself too: when it is the only Mac set up for sync, the row is **Reset sync**, which also deletes the account's sync data. See [Reset sync](/sync/#reset-sync).
:::

## AI features

::: details Is AI on by default?
Yes. Phi ships with AI features enabled by default, because they are a core part of the product. You can turn them off if you prefer a plain browser.
:::

::: details Can I turn all AI features off?
Yes, in **Settings → Phi & AI**. Turning AI off closes your AI conversations and disconnects any External Data Connectors. Your Memory stays on your device; to erase it as well, use the clear option on the Memory page, and that deletion is permanent.
:::

::: details What are the main AI components?
Four parts, each with a distinct job: **Memory**, the **Assistant**, **Agentic** capabilities, and **Browser Skills**.
:::

::: details What is Phi Memory?
Phi Memory is the system that builds context from your browsing behavior over time, automatically and without manual setup.
:::

::: details Do I need to save memories manually?
No. Memory is automatic. Phi observes relevant browsing behavior and builds context for you in the background.
:::

::: details Where is Phi Memory stored?
Locally on your device. Local-first storage is a core design principle.
:::

::: details Can I see or manage what Phi remembers?
Yes. You can view, manage, and delete your memory data directly inside Phi.
:::

::: details Does Phi send my memory to its servers?
No. Memory data stays local. Language models may process tasks, but your personal memory is not sent off to be stored or used for training.
:::

::: details Does Phi use my data to train AI models?
No. Phi does not use your memory data, browsing context, or AI interactions to train models.
:::

::: details What is the assistant?
The companion you interact with directly inside the browser. You give it a name during onboarding, it generates a matching avatar for itself, and you call it by that name from then on, so it has its own identity rather than feeling like a generic chatbot.
:::

::: details How do I talk to the assistant?
Click the **Chat** button, which sits at the bottom of the sidebar in Performance mode and in the top-right of the page header in Balanced and Comfortable. Or select text on a page, right-click, and choose **Ask [your assistant] about…** to ask about it in context. You can also talk to it in [Phi Chat](/phi-chat/), its own window.
:::

::: details What is Phi Chat?
Your assistant in a window of its own, with its own Dock icon. It has the same conversations as the sidebar, and it is the one place that shows conversations from every Profile, with search, categories, and the conversations your tasks report into. Open it from the Phi Sentinel menu bar icon, with **Open in Phi Chat** in the sidebar, or by pressing Shift three times once you turn that on in **Settings → Phi & AI**. See [Phi Chat](/phi-chat/).
:::

::: details Why can't I see a conversation in the sidebar?
The sidebar only shows conversations from the Profile you are in, plus those that do not belong to a Profile. Conversations from your other Profiles are in [Phi Chat](/phi-chat/#conversations-from-every-profile), which shows them all.
:::

::: details Where do task results go?
Into the conversation where you asked for the task, as a reply from the assistant. The conversation is marked unread, and Phi Chat's **Tasks** view gathers them. See [Automation & Phi Link](/automation/#tasks-report-back-to-their-conversation).
:::

::: details What happens when I reach the usage limit?
A banner above the message box tells you, and when there is a set time, says when you can carry on. You can keep typing but cannot send until then. See [Usage limits](/ai/#usage-limits).
:::

::: details What can the assistant do?
It can answer questions, summarize content, explain pages, and help with tasks, drawing on context from the current tab, your Phi Memory, and your connected external data.
:::

::: details What does "agentic" mean?
It means the AI can do more than answer questions. It can take action inside the browser and perform tasks for you, from one-off actions to recurring automations.
:::

::: details What are on-demand actions?
Tasks the assistant performs when you ask, such as navigating pages or interacting with websites on your behalf.
:::

::: details What are scheduled tasks?
Recurring automations that run on a schedule you define, for example monitoring a product price or watching a page for changes.
:::

## Private AI

::: details What is Phi Cloud? Is it an agent?
No. The assistant is the agent: it decides what to do. Phi Cloud is the AI service built into Phi that supplies the model the assistant thinks with, by default. It uses your Phi sign-in, needs no API key, and counts toward your usage allowance. See [The assistant, Phi Cloud, and AI providers](/private-ai/#assistant-phi-cloud-and-providers).
:::

::: details How does Phi Cloud relate to AI providers like Ollama or OpenAI?
They are alternatives for the same job. Each AI task, such as Chat or Web tasks, takes its model from one source: Phi Cloud, a local model on your Mac, or a provider you connect yourself. Phi Cloud is the built-in default, and the others are yours to set up. See [How the sources compare](/private-ai/#comparing-sources).
:::

::: details Will Phi use the AI provider I added?
Only for the tasks you assign to it, and only while Private AI is on. Adding a provider by itself changes nothing, and every task you have not changed stays on Phi Cloud. See [When Phi uses your provider](/private-ai/#when-phi-uses-your-provider).
:::

::: details Does Private AI keep everything on my Mac?
Only the tasks that use a model on your Mac or on your own network. A task you give to a cloud provider such as OpenAI goes to that provider. By default, a task whose local source stops responding falls back to Phi Cloud for the time being; to prevent that, choose **Pause affected AI features (never send data to the cloud)**. See [When a local source is unavailable](/private-ai/#when-a-local-source-is-unavailable).
:::

::: details What do I need to run models on my Mac?
An Apple Silicon Mac with at least 16 GB of memory and 10 GB of free disk. Chat and Web tasks need a larger model, which in practice means 32 GB of memory or more. See [Requirements](/private-ai/#requirements) and [Recommended models](/private-ai/#recommended-models).
:::

## Phi Sentinel

::: details What is Phi Sentinel?
Phi Sentinel manages Phi's background services on your Mac: the services that run your tasks, build your Memory, index your connected data, and route AI requests. Its Runner starts, watches over, and updates them. See [Phi Sentinel](/sentinel/).
:::

::: details Why is Phi Sentinel separate from the browser?
So scheduled tasks and the other background services keep running even when the browser window is closed, while the browser itself stays light.
:::

::: details Where do I find Private AI settings?
In Phi Chat, under the settings (gear) button, choose **Private AI**. From the browser, go to **Settings → Phi & AI → Phi Sentinel → Private AI**. See [Private AI](/private-ai/#turning-on-private-ai).
:::

## Phi Link

::: details What is Phi Link?
Phi Link connects Phi Browser to Telegram so you can use your assistant from your phone and receive task updates when you are away from your Mac.
:::

::: details How do I set up Phi Link?
The official Phi Link bot has been retired. Create your own bot with Telegram’s **@BotFather**, then paste, verify, and save its **Bot Token** in **Settings → Phi & AI → Phi Link → Custom Telegram bot**. Open your bot in Telegram and send a test message. See [the setup guide](/automation/#phi-link).
:::

::: details What can Phi Link do?
Chat with your assistant, get the results of completed task runs, and continue workflows away from the browser.
:::

::: details Does Phi Link use the same assistant identity?
Yes. You use your Phi assistant through your own Telegram bot, whose name and avatar you can customize.
:::

## Pricing & availability

::: details Is Phi free?
Yes, for now. Phi Browser is currently free to use, and AI usage is included, within certain usage limits.
:::

::: details Will Phi stay free forever?
Probably not in exactly the same form. Pricing may be introduced for advanced features in the future.
:::

## Privacy & data

::: details What is Phi's privacy model?
Phi Browser is built around a local-first architecture: what Phi remembers stays on your device and is not used for training.
:::

::: details What does Phi definitely not collect?
Phi never collects your memory data, your AI interactions, or your browsing context, and it does not use them for training.

Phi does send a small always-on anonymous count (how many installations set Phi as default, use Spaces, use Profiles, and that a crash happened), and, while the **Help improve Phi's features and performance** switch is on, detailed usage statistics and crash reports. See [what Phi does send](/privacy/#what-phi-does-send).
:::

::: details Are my memories stored locally?
Yes. Your memory data lives on your device, and you can view, manage, and delete it.
:::

::: details Does Phi sell or train on my browsing history?
No. Phi does not use your browsing-derived memory or AI interactions to train models, and it does not sell your browsing-derived data.
:::

::: details Does Phi collect usage statistics?
Yes. While the **Help improve Phi's features and performance** switch is on, Phi sends detailed usage statistics and crash reports to Phinomenon. In most regions the switch is on unless you uncheck it during setup; in Europe it starts off. The statistics are about the browser itself: which features get used and how the app performs. They never include the pages you visit, your Memory, or your AI conversations. While you are signed in, statistics and crash reports carry your account identifier. A small anonymous count continues whether the switch is on or off. See [Privacy & Your Data](/privacy/#usage-statistics).
:::

::: details How do I turn usage statistics off?
Open `phi://settings` and turn off **Help improve Phi's features and performance** in the **You and Phi** section, then click the **Relaunch** button that appears so the change takes effect. Detailed usage statistics and crash reports then stop, and only the small anonymous count continues.
:::

## Time Machine Backups

::: details What is Phi's Time Machine?
It is a **version rollback** safety net. Before certain major updates, Phi automatically saves a snapshot of the current version and your data, so you can return to it if a new release does not work for you. For the full picture, see [Time Machine Backups](/time-machine/) in the Guide.
:::

::: details Is this Apple's Time Machine?
No. It does not back up your Mac and is unrelated to the macOS feature of the same name. It only rolls Phi back to a previous version.
:::

::: details Does it back up my browsing all the time?
No. It is not a continuous or scheduled backup. A snapshot is created automatically and only occasionally, right before an update that carries more risk than usual, and only once per such update. If you want a backup you control, use **Export User Data** instead.
:::

::: details What does a snapshot include?
The Phi data that belongs to the previous version, meaning bookmarks, Spaces, pinned tabs, settings, Memory, and browsing state, plus a record of which app version to restore. The app itself is downloaded during the restore, so a rollback returns a consistent setup.
:::

::: details Where are snapshots stored?
Locally on your Mac. They are not uploaded to the cloud, not tied to your account, and cannot be moved to another Mac.
:::

::: details How do I roll back?
Open the **Help** menu, choose **Time Machine Backups**, and pick a snapshot (listed by version, build, and date, like _Phi 1.6 (590) on 2026.6.11_). Confirm **Restore**; Phi downloads the previous version, replaces the current app and matching data, and relaunches. You need an internet connection while restoring. If there are no snapshots, the menu shows **No Backups Available**.
:::

::: details How is this different from exporting my data?
Time Machine handles update rollbacks automatically. To create and keep your own backup, for moving to a new Mac or keeping a personal copy, use **Manage User Data** in the **Help** menu (**Export User Data…** and **Import User Data…**).
:::
