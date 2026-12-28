# Changelog

## 0.2.19 (2026-12-28)

- Fixed WeChat Pay QR codes getting cut off in short sidebars. A checkout view is counted only after the code loads and is visible.

## 0.2.18 (2026-12-26)

- Billing & Account UI: Remove legacy 7-day refund copy and in-plugin refund button across web panels, paywall banners, and skill guides.

## 0.2.17 (2026-12-25)

- DeepSeek Harness: the sign-in and sync page is now opened by the plugin's own local program. No visible change.

## 0.2.16 (2026-12-25)

- DeepSeek Harness: the "+" page in the right sidebar now has a card for this plugin that says what it does; a click opens the plugin.
- DeepSeek Harness: when a session moves into a Git worktree, the plugin follows it there.
- Fixed: the panel did not open in the DeepSeek Harness desktop app.
- Pro purchases made on the website can be synced into the plugin with one click, and members are counted correctly.

## 0.2.15 (2026-12-23)

- In DeepSeek Harness the AI can now use WireDag by itself: its tools are available in the conversation, with a skill that tells the AI when to call them. Before, WireDag was only a panel there.

## 0.2.14 (2026-12-23)

- Recommendations of our other tools look the same everywhere: one card with an icon, a title and a line of text. A click anywhere on the card opens the product's page.
- If signing in cannot be finished after the code was accepted, the message now says to ask for a new code instead of blaming the mail service.
- NoteHandoff is described as a notes app for everyone, not only developers.

## 0.2.13 (2026-12-22)

- The Pro window is shorter: it no longer links to the page of the plugin you already have.
- New users see one recommendation of NoteHandoff, our free AI notes app, the first time they open the panel. It appears once per computer, and "don't recommend this" turns it off.
- Recommendations of NoteHandoff share one card design.

## 0.2.12 (2026-12-22)

- Signing in to Pro now works where the home folder cannot be written, such as inside a sandboxed agent. The sign-in is kept in a temporary folder or in memory instead, and the panel says that you may need to sign in again later.

## 0.2.11 (2026-12-21)

- Recommendations: the panel offers other Yunfan tools at the same three moments as every Yunfan plugin: right after a task finishes, after a result has been on screen for a few seconds, and in the account panel's "More tools" list. One card at a time, dismissable with one click, never while you are typing or while a problem needs your attention.
- The card's slot now docks to the bottom of the window so a counted recommendation was really on screen.


## 0.2.10 (2026-12-21)

- VS Code: the card payment page opens beside the panel instead of over it, so paying no longer hides the panel (with two or more editor groups open it takes a tab as before).
- Narrow panels: the refund confirmation and error messages are no longer cut off.


## 0.2.9

- Buying by card (outside mainland China): the card form starts loading as soon as the Pro window or the account panel appears, comes back into the panel by itself when it was slow to load, and is drawn dark in a dark panel.
- VS Code: the card payment page opens in the editor's own browser tab (VS Code 1.109 or later) instead of sending you to the system browser.
- An account that already has Pro is no longer handed an unpaid order.


- Free for your first 5 workspaces, without sign-in. Everything done in the same workspace folder within two hours is one use; the starter graph never counts until you save it.
- Buying shows the WeChat Pay code at once, also inside Claude and Antigravity. Pro unlocks on payment; linking an email comes afterwards. In Codex the canvas only offers signing in.

## 0.2.0

Trustworthy incremental runs.

- The focused node shows why it ran instead of hitting the cache (code, a parameter, an upstream input, the toolchain, a declared external file or environment variable).
- A module whose output does not match the columns its `module.yaml` declares now fails with `CONTRACT_VIOLATION` instead of passing bad data downstream.
- After a splitter runs, its real output is checked for entities or rows on both the training and the evaluation side.
- Cache keys now cover the toolchain and declared external inputs; existing caches are recomputed once after upgrading.
- Experiment lockfile `<name>.wiredag.lock` for shared modules, with `MODULE_LOCK_DRIFT` when a locked module changes.

## 0.1.1

First release of the VS Code / Open VSX extension.

- The WireDag canvas opens as the editor for `*.wiredag.yaml` files; **WireDag: Open Canvas** opens it from the Command Palette, also before the workspace has an experiment.
- Edit, run, cancel and inspect the experiment DAG, preview port data, read node logs, fork modules, replay a node and diff its output, and accept Ghost Diff suggestions, all inside the editor.
- Send canvas tasks to the editor's chat.
- 7-day free trial, then WireDag Pro (¥59.9 / $29.9, one-time purchase), shared with the Claude Code, Cursor, Antigravity and DeepSeek Harness versions.
