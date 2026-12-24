---
description: "Learn where Phi Browser stores your data, what it does not collect, how Memory and cloud AI processing work, what usage statistics include, and how to control or delete AI data."
---

# Privacy & Your Data

Phi is built around a local-first architecture. The idea is simple: Phi can know you well without your personal context becoming a cloud-owned asset.

## Where your data lives

What Phi remembers about you, your [Memory](/memory/), is stored locally on your device. It is built there as you browse and is meant to stay with you, under your control.

## What Phi does not collect

Phi will never collect:

- your memory data,
- your AI interactions,
- your browsing context.

Phi does not sell your browsing-derived data, and it does not use your memory, browsing context, or AI interactions to train models.

A nuance worth knowing: large language models from providers such as Anthropic, OpenAI, Google, or SpaceXAI may be used to process tasks. When you use **Phi Cloud**, the content a request needs to be answered is sent to the provider of the model Phi Cloud uses, because that is the only way a model can answer it. It passes through us without being stored, it arrives under our account rather than yours, and it is never used for training. With [Private AI](/private-ai/), a task you move to a model on your Mac does not leave it at all, and a task you give to an AI provider of your own goes to that provider instead of Phi Cloud. Your personal memory stays local either way, and is never treated as a cloud-owned asset.

## What Phi does send

Local-first does not mean silent, and you should read this here rather than discover it in a network log.

- **A small anonymous count, always on.** Phi counts how many installations set it as the default browser, use Spaces, use Profiles, and that a crash happened. Counts only, with nothing attached that points back to you.
- **Detailed statistics and crash reports, while the switch is on.** The setting is **Help improve Phi's features and performance** in Settings. While it is on, Phi sends detailed usage statistics and crash reports, and they carry your account identifier while you are signed in. Turn it off and neither is sent; only the anonymous counts above continue.
- **Your synced data, only if you set up Sync.** Spaces, bookmarks, pinned tabs, URL Rules, supported settings, and each Profile's browsing history are uploaded to our sync service so your other Macs can fetch them. They are encrypted on your Mac first, with keys only your Macs hold, so the service stores copies it cannot read. If you choose **Use your account's data** while setting up a Mac, Phi deletes that Mac's own Phi data first and replaces it with your account's. See [Sync](/sync/).

Crash reports go to Sentry and are kept for 90 days. A crash report can include a memory snapshot of the process that failed, which may incidentally contain fragments of page content or text you had typed. If you would rather not send that, turn the switch off.

There is no setting that turns off the anonymous baseline. If you want a browser that sends nothing at all, build the open-source client from source.

The [Privacy Policy](https://phibrowser.com/privacy/) is the full and authoritative version of all of this.

You can also narrow what leaves your Mac at all. With [Private AI](/private-ai/), some of those tasks run entirely on your own machine, so they need no cloud model in the first place. By default, a task whose local source stops responding falls back to Phi Cloud for the time being. If you would rather it paused, choose that under [When a local source is unavailable](/private-ai/#when-a-local-source-is-unavailable).

## Usage statistics

Phi does have one telemetry switch: **Help improve Phi's features and performance**. When you set up Phi, its checkbox is already checked in most regions. It starts unchecked if your region is in Europe, or if Phi cannot tell your region. While the switch is on, Phi sends detailed usage statistics and crash reports to Phinomenon. The small anonymous counts described above continue either way.

The statistics are about the browser itself: which features get used and how the app performs. They never include the pages you visit, their content, your Memory, or your AI conversations.

The anonymous counts carry no identifier at all. Detailed statistics and crash reports are different: while you are signed in they carry your account identifier, so they can be tied back to your account. Turning the switch off stops both; only the anonymous counts continue.

To change the setting, open `phi://settings` and look in the **You and Phi** section, just below your account row. When you flip the switch, a **Relaunch** button appears next to it, and the new choice takes effect once Phi relaunches.

## Staying in control

Memory is not a black box. You can **view, manage, and delete** what Phi remembers, directly inside Phi.

### Deleting your account and data

You do this yourself, in the app: **Settings → Advanced → Additional browser settings → your name, under You and Phi → Delete account and data**. It removes the account and the data stored with it, on your Mac and on our servers, and it cannot be undone. You do not need to email anyone to be forgotten.

If you have already uninstalled Phi, install it again and sign in to the same account to reach that button. Uninstalling clears what was on your Mac, but it does not close the account. If you never signed in, there is no account and nothing on our side to delete.

### Turning AI off

If you want a plain browser, you can disable all AI features in **Settings → Phi & AI**. Turning AI off closes your AI conversations and disconnects any External Data Connectors.

Your Memory is not deleted by this switch, and it stays on your device. If you want to erase what Phi remembers as well, use the clear option on the Memory page; that deletion is permanent and cannot be undone.

## Browsing privately

For sessions that should leave nothing behind on your Mac either, open an [Incognito Space](/incognito/) from the **File** menu. Its history, cookies, and site data live only in memory, AI features sit out entirely, and closing it destroys the session.

## Open source

Phi's macOS client is open source under Apache-2.0, so its behavior can be inspected rather than taken purely on trust. To be exact about what that covers: the open part is the client we write, and it embeds a Chromium engine that ships as a prebuilt framework. Chromium is itself an open-source project, but reading our client is not the same as having read every line that runs on your Mac.
