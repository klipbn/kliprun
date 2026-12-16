<p align="center">
  <img src="assets/icon.png" width="108" height="108" alt="KlipRun app icon">
</p>

<h1 align="center">KlipRun</h1>

<p align="center">
  <strong>One Mac window for your coding agents.</strong><br>
  Follow sessions, jump into a terminal and review changes across projects.<br>
  Claude Code &nbsp;·&nbsp; Codex &nbsp;·&nbsp; OpenCode &nbsp;·&nbsp; Antigravity
</p>

<p align="center">
  <a href="https://github.com/klipbn/kliprun/releases/download/v1.2.5/KlipRun-1.2.5-macos-arm64.zip"><strong>↓ Download KlipRun 1.2.5 for Mac</strong></a>
  &nbsp; · &nbsp; <a href="https://github.com/klipbn/kliprun/releases/latest">Release notes &amp; SHA-256</a>
  &nbsp; · &nbsp; <a href="https://github.com/klipbn/kliprun/issues">Support</a>
  <br>
  <sub>Apple Silicon &nbsp;·&nbsp; macOS 13 or later &nbsp;·&nbsp; ZIP</sub>
</p>

![KlipRun with a terminal, a Kanban board and the selected agent’s conversation](assets/desktop-terminal.png)

## Get started

1. [Download the Mac app](https://github.com/klipbn/kliprun/releases/latest) and open the **KlipRun** ZIP under **Assets**. GitHub’s automatic “Source code” archives contain this guide and its images.
2. Drag **KlipRun.app** to **Applications** and open it. The build is locally signed and has not been notarized by Apple. If macOS blocks it, verify the download before choosing **System Settings → Privacy & Security → Open Anyway**.
3. Install and sign in to the agents you use. Open **Settings → Agents** to set a custom CLI path. Start a session from the toolbar or find one you already have on the board.

[Claude Code](https://code.claude.com/docs/en/overview) · [Codex](https://developers.openai.com/codex/cli/) · [OpenCode](https://opencode.ai/) · [Antigravity](https://antigravity.google/)

> **Updating from 1.2.2 or earlier?** If the old update check fails, quit KlipRun and replace the app in Applications once. Starting with 1.2.3, **Check for Updates** uses this repository.

## A day in KlipRun

**Pick up where you left off.** Find a conversation by project or agent in Sessions. Switch to Kanban to see who is working, who needs input and which tasks are done. Open the terminal dock to follow a matching session without losing the board.

| [Sessions](assets/sessions.png) | [Orchestrator](assets/orchestrator.png) |
| :--- | :--- |
| [![Project groups and recent sessions](assets/sessions.png)](assets/sessions.png) | [![Coding tasks moving from planning through implementation and review](assets/orchestrator.png)](assets/orchestrator.png) |
| Group work by project, filter by date and return to a conversation. | Pick an agent and model for each stage. Stop at a review gate before moving on. |
| **[Files & Git](assets/git-changes.png)** | **[Usage](assets/usage.png)** |
| [![A file diff and changes ready to stage](assets/git-changes.png)](assets/git-changes.png) | [![Token activity and usage across agents and projects](assets/usage.png)](assets/usage.png) |
| Review a diff, stage files and commit. Git features require the macOS Command Line Tools. | Check provider limits and compare token activity by project, agent or model. |

**Make recurring work easier.** Schedule a routine in Automations and read its report in the Inbox. Pin an important session or follow a notification back to the work that needs you.

## Live Assistant

Prepare for a call with notes, a report or a project folder. During the conversation, ask for a reply or summarize decisions and next steps. Each suggestion keeps its question, timestamp, agent, model and the files consulted.

- **Calendar → Connect calendar** shows your CalDAV schedule for the selected day. Enter your HTTPS server and credentials or choose **Import env…**. KlipRun stores the connection in macOS Keychain and reads one calendar. The gear beside the schedule lets you switch calendars or disconnect.
- Pick an event to fill in its title, time, location and description. Review the context, then choose **Start listening** when ready. **Save** links your local notes to the event. Click it again to reopen the notes. Your calendar stays unchanged.
- **Models** remembers your model and reasoning effort for each agent. Switch between replies while listening. For OpenCode, choose a model before setting **Effort**. Antigravity includes the level in its model ID.
- Click **Analyze** beside a line in **Transcript** to see an explanation and a suggested response in **Replies**. **Auto answers** waits for a brief pause and combines parts of longer questions.
- Live Assistant stays above the main KlipRun window when you switch back. **Pin** keeps it above other apps too.
- Whisper transcribes audio locally on macOS 13.3 or later after a one-time model download.
- **Sources** lets the selected agent request relevant passages from the files you review. Choose **Study excerpts only** to limit source sharing to the displayed excerpts.
- **Project** and **Calendar** bring back saved meetings. Search answers, export text or select several meetings as context for a follow-up.

Get consent before recording. KlipRun does not save audio. The selected CLI and its provider receive meeting text and permitted source content when you request assistance or enable automatic answers. They may retain that data.

## Meet the team

Office shows the same sessions as characters in a shared space. Choose a room and click an agent to see what it is working on.

| [Orbital Station](assets/office-orbital.png) | [Greenhouse](assets/office-greenhouse.png) |
| :---: | :---: |
| [![Agent desks aboard a space station](assets/office-orbital.png)](assets/office-orbital.png) | [![Agent desks among plants in the greenhouse](assets/office-greenhouse.png)](assets/office-greenhouse.png) |

<sub>All screenshots use fictional sessions and usage data. Click a screenshot to see it full size.</sub>

---

[All releases](https://github.com/klipbn/kliprun/releases) · [Report a problem](https://github.com/klipbn/kliprun/issues/new) · [License](LICENSE) · Made by [klipbn](https://github.com/klipbn)
