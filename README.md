# Kite

> **Kite has moved to [guide-vinh/Kite](https://github.com/guide-vinh/Kite)**, now open source (MIT). New releases are published there; this repository is archived. Installed copies update on their own.

[![Latest release](https://img.shields.io/github/v/release/guide-vinh/Kite-releases?label=latest)](https://github.com/guide-vinh/Kite-releases/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-blue)

Kite is a small, native macOS app for working with AI agents in the terminal. Run Claude Code and Codex sessions
side by side, see which one needs you, review what each one changed, and commit it, all in one window.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/hero-dark.png">
  <img alt="A Kite project window: the changes in the sidebar, a diff of one file, and three agent sessions in the terminal below" src="images/hero-light.png">
</picture>

This repository holds Kite's builds up to 0.1.7 and the old update feed. The source code and new releases are at [guide-vinh/Kite](https://github.com/guide-vinh/Kite).

## What Kite does

**The terminal comes first.** Every project window has a fast terminal with tabs that behave like your own login
shell. **New AI Session** (⇧⌘T) starts Claude Code, Codex or a command of your own in a new tab. Each agent tab
shows its own mark, a ring while it works, and a bell when it needs you. Maximize the terminal when the agent is
all you want to see.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/agents-terminal-dark.png">
  <img alt="The terminal maximized: an agent asks before it runs a command; the other tabs show a Codex session that needs you and a Claude Code session at work" src="images/agents-terminal-light.png">
</picture>

**Every session on one board.** **AI Sessions** (⌃⌥⌘S) lists the agent tabs of all open projects: working, needs
you, idle or error, the model, how much of the context window is used, and the branch. Press ↩ to jump to a
session, ⌘↩ to review its changes. **Next Session That Needs You** (⌃⌥⌘N) takes you straight to the next one waiting.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/sessions-board-dark.png">
  <img alt="The AI Sessions board with seven sessions in three projects, two of them near the context limit" src="images/sessions-board-light.png">
</picture>

**Review what the agent changed.** Kite remembers where each AI session started, so **Review Session Changes**
(⌃⌥⌘R) shows only that session's work, not your own edits mixed in. Stage, unstage, read the diff unified or
split, and commit from the Changes panel. Discarding changes always asks first.

**See the images an agent makes.** When an agent prints the path of a screenshot, click it (or press ⌥⌘I for the
last one) and it opens in a viewer beside the terminal.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/image-viewer-dark.png">
  <img alt="The image viewer beside the terminal, showing the second of three screenshots an agent printed" src="images/image-viewer-light.png">
</picture>

**Keep an eye on agents from the menu bar.** The menu bar icon lists every agent session by project, with the
ones that need you first. Click one to go to its tab.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/menu-bar-dark.png">
  <img alt="The menu bar panel: five agent sessions in two projects, with New AI Session and Open Kite below" src="images/menu-bar-light.png" width="408">
</picture>

**More for agent work:**

- **Resume after quit.** A restored tab that ran an agent offers to resume that session.
- **One worktree per session.** **New AI Session in New Worktree** (⌃⇧⌘T) gives an agent its own git worktree, so
  parallel agents on one repository don't step on each other.
- **One Coordinator for every project.** The Coordinator (⌃⌥⌘A) is one Claude Code session, an orchestrator for
  your multi-agent work: you tell it the job, it hands tasks to each project's session, follows them and gathers the
  results. **Send to Coordinator** (⌃⌥⌘H) hands a finished task back to it.
- **Shift-Return makes a new line** in both Claude Code and Codex.
- **Jump between turns.** ⌥⌘↑ and ⌥⌘↓ move through a long transcript one agent turn at a time.
- **Many projects, one app.** The project rail keeps your open projects at hand, each with its own app icon or
  its initials; ⌃⌘P switches between them.

Kite also has a file tree and a light editor, kept for reading and quick fixes. Kite speaks English and
Vietnamese.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/settings-vietnamese-dark.png">
  <img alt="Kite's Shell settings in Vietnamese" src="images/settings-vietnamese-light.png" width="680">
</picture>

## Download

Get **Kite-x.y.z.zip** from the [latest release](https://github.com/guide-vinh/Kite-releases/releases/latest).

Requirements: macOS 14 Sonoma or later.

## Install

1. Unzip the download.
2. Drag **Kite.app** into your **Applications** folder.
3. Open Kite. The app is signed with a Developer ID and notarized by Apple, so it opens without a security warning.

## Updates

Kite updates itself through [Sparkle](https://sparkle-project.org):

- **Kite → Check for Updates…** checks right away.
- Automatic checks can be turned on or off in **Settings → General**.
- Every update is checked against Kite's signing key before it installs.

The feed Kite reads is [`appcast.xml`](appcast.xml) in this repository.

## Privacy

Kite sends no telemetry and makes no network calls of its own. The only exception is the update check: it reads
`appcast.xml` from this repository and downloads the update zip when you install one. Agents run as your own
command-line tools; Kite only reads their local session files to show their state.

## What's in this repository

| Path | What it is |
| --- | --- |
| [Releases](https://github.com/guide-vinh/Kite-releases/releases) | One release per version, each with the notarized `Kite-x.y.z.zip` |
| `appcast.xml` | The Sparkle update feed: version, build number, download link and signature of each release |
| `images/` | The screenshots on this page |

The release script updates `appcast.xml` automatically. Please do not edit it by hand: a wrong entry breaks updates
for everyone.
