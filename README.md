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
  <a href="https://github.com/klipbn/kliprun/releases/download/v1.3.0/KlipRun-1.3.0-macos-arm64.zip"><strong>↓ Download KlipRun 1.3.0 for Mac</strong></a>
  &nbsp; · &nbsp; <a href="https://github.com/klipbn/kliprun/releases/latest">Release notes &amp; SHA-256</a>
  &nbsp; · &nbsp; <a href="https://github.com/klipbn/kliprun/issues">Support</a>
  <br>
  <sub>Apple Silicon &nbsp;·&nbsp; macOS 13 or later &nbsp;·&nbsp; ZIP</sub>
</p>

![KlipRun with a terminal, a Kanban board and the selected agent’s conversation](assets/desktop-terminal.png)

## Get started

1. [Download the Mac app](https://github.com/klipbn/kliprun/releases/latest) and open the **KlipRun** ZIP under **Assets**. GitHub’s automatic “Source code” archives contain this guide and its images.
2. Drag **KlipRun.app** to **Applications** and open it. The build is signed with KlipRun’s own certificate and has not been notarized by Apple. If macOS blocks it, verify the download before choosing **System Settings → Privacy & Security → Open Anyway**.
3. Install and sign in to the agents you use. Open **Settings → Agents** to set a custom CLI path. Start a session from the toolbar, in a folder you have or one you create there with **New Folder**, or find one you already have on the board.

[Claude Code](https://code.claude.com/docs/en/overview) · [Codex](https://developers.openai.com/codex/cli/) · [OpenCode](https://opencode.ai/) · [Antigravity](https://antigravity.google/)

> **Updating from 1.2.12 or earlier?** macOS asks for screen recording, microphone and folder access one last time. If KlipRun is already on in the list, remove it and add it again. Later updates should keep the permissions.

> **Updating from 1.2.2 or earlier?** If the old update check fails, quit KlipRun and replace the app in Applications once. Starting with 1.2.3, **Check for Updates** uses this repository.

### OpenCode 2

Open **Sessions** and choose **OpenCode** to find and resume a saved conversation. Migrated sessions appear once. For new tabs and resumed OpenCode 2 sessions, KlipRun looks for `opencode2` first, then `opencode`. You can choose a specific CLI in **Settings → Agents → OpenCode**.

**Open in Agent**, Orchestrator, automations in a terminal tab and Telegram work with OpenCode’s own background service. Leave `--standalone` and `--server` out of its **Args** in **Settings → Agents** to use them.

In **Kanban** and **Office** a window of OpenCode gets its card with the first message you send there. After `/new` the card follows you to the new session. OpenCode does not say which window shows which session, so with several windows open in one folder KlipRun goes by time and can keep the card of a session you have left.

If the OpenCode service is unavailable, KlipRun reads saved history from the local database. Open terminal cards show **Status unknown** and usage may be incomplete until the service reconnects.

## A day in KlipRun

**Pick up where you left off.** Find a conversation by project or agent in Sessions. Switch to Kanban to see who is working, who needs input and which tasks are done. Open the terminal dock to follow a matching session without losing the board. Text you select there with the mouse is copied when you let go.

| [Sessions](assets/sessions.png) | [Orchestrator](assets/orchestrator.png) |
| :--- | :--- |
| [![Project groups and recent sessions](assets/sessions.png)](assets/sessions.png) | [![Coding tasks moving from planning through implementation and review](assets/orchestrator.png)](assets/orchestrator.png) |
| Group sessions, tasks, automations and meetings by project, filter by type or date and return to a conversation. | Pick an agent and model for each stage. Stop at a review gate before moving on. |
| **[Files & Git](assets/git-changes.png)** | **[Usage](assets/usage.png)** |
| [![A file diff and changes ready to stage](assets/git-changes.png)](assets/git-changes.png) | [![Token activity and usage across agents and projects](assets/usage.png)](assets/usage.png) |
| Edit files, review diffs, stage and commit. Git features require the macOS Command Line Tools. | Check provider limits and compare token activity by project, agent or model. |

**Organize sessions.** Click **Add to project** or the project in a row, or the project under a Kanban card's title. Choose **New project… → Create & move** to put the session in a new project immediately. To move several sessions, select them and press **M**. Use **View** to open the destination or **Undo** to restore the previous projects and groups. The pencil beside a project or a group renames it, and the bin deletes it after asking you: its sessions stay. Your files stay in place. To rename a session, point at its row and click the pencil: the new title appears everywhere in KlipRun, and the agent keeps its own.

**Keep a project together.** The same projects hold Orchestrator tasks, automations and saved meetings. They appear in Sessions beside the conversations, and **All types** narrows the list to one kind. Choose the project in a task, an automation or a meeting, or move its row in Sessions. A session started by a task or an automation takes that item’s project by itself.

**Edit your projects in the same window.** Files keeps up to 20 folders open in one tree, and files, changes and commits share the tabs. **Open File**, **Open Folder**, **Recent** and a field that finds a file by its name (⌘P) are always at the top. **Split Editor** shows two files side by side. ⇧⌘F searches the text of every open folder, and ⇧⌘H replaces it after showing you each change. A click opens a preview that the next click replaces. Double-click, ⌘-click, middle-click or choose **Open in New Tab** to keep a file open. Files that your agents add, change or remove show up by themselves. If one changes a file you are editing, KlipRun says so and writes over nothing: compare both texts, take the new one or keep yours.

[![Two files side by side, with three folders open in one tree](assets/git-files.png)](assets/git-files.png)

**Open a file from Finder.** Choose **Open With → KlipRun**, or drop files and folders on the window or on the KlipRun icon in the Dock. KlipRun never makes itself the default app, but macOS gives it files that no other app on your Mac opens.

**Let a task run in its own folder.** Every Orchestrator task keeps its plan, reports and prompts in `orchestrator/<task>/` inside the working folder. Git ignores it, and your own files stay as they are. Edit the plan at its gate, and KlipRun offers to save your edit before the agent goes on.

**Close the window without losing work.** KlipRun asks before it closes running agents, unsaved files or a meeting in progress. If its engine stops, it starts again by itself, and your terminals stay open. Text you type into a new task or automation waits there until you save it or quit. When you open KlipRun again, the sessions you have read stay read and the panels keep their sizes.

**Make recurring work easier.** Schedule a routine in Automations and read its report in the Inbox. A routine that was due while your Mac slept starts when it wakes, and one whose agent is still working is not started twice. **Continue in terminal** goes on in the session of a run, also after a timeout. Pin an important session or follow a notification back to the work that needs you. Opening a session on the board marks its notifications as read, and a notification clears by itself once the agent is working again.

**Read the whole conversation.** Click a card to open its details. **User** has everything you wrote in the session, **Agents T** everything the agent answered, and **Agent** adds its tool calls, each group on one line that opens on a click. Histories go back to the first message for all four agents and load as you scroll. New messages do not move the text you are reading.

**Go from a message to the work.** **Answer** on one of your messages shows the agent’s answer to it, and **Request** on a reply leads back. Files the agent links in a reply open in Files, each in a tab of its own; PDFs and office documents open in their Mac app. The folder under the title opens the session’s folder in Files, with or without Git. The terminal button on a card brings its agent’s tab to the front, in KlipRun or iTerm2, or continues a finished session in a new tab. An agent that is still working is never started twice. If an agent cannot start, its tab stays open and shows the reason.

**Read a card at a glance.** A card shows how full the model’s context window is when its size is known. Mark a card with a priority: every marker has its own shape and colour, and the edge of the card takes the same colour. A card you drag keeps its place until it leaves the column.

## Your agents in one place

Open **Harness** beside **Settings**. It starts with one table of all MCP servers, where you switch a server on or off for OpenCode, Codex, Claude Code, Antigravity and Hermes. **Differs** finds the servers that are on in one agent and off in another.

[![MCP servers of four agents in one table, with a switch for each agent](assets/harness.png)](assets/harness.png)

Each agent also has a page of its own with its version, main settings, plugins and skills, and buttons that open its settings files. Plugins have switches too. OpenCode plugins come with a description and are grouped by what they do, so the ones that only change how the terminal looks are easy to tell apart.

A switch changes one value in the agent’s own settings and leaves the rest of the file as it was. The page says when the change takes effect, and **Undo** brings it back. Before the first change of a day KlipRun keeps a copy of the file on your Mac. API keys, headers and environment values are never shown.

If an agent is missing, **Install** shows its official install command, asks for confirmation and runs it in a new terminal tab, where you can read it and stop it. Hermes also lists its Codex and OpenCode watchers, which report agent turns to Telegram, and installs a missing one the same way.

### Marketplace

Add skills, MCP servers, plugins, subagents, rules and settings to your agents without opening a settings file. Go to **Harness → Marketplace**, press **Install** and tick the agents. KlipRun recognizes what they already have, says when there is a newer version and takes an item out again.

| [Marketplace](assets/marketplace.png) | [Popular skills](assets/popular-skills.png) |
| :--- | :--- |
| [![Skills and servers of a repository with the agents that have them](assets/marketplace.png)](assets/marketplace.png) | [![Claude Code plugins with their installs, and collections of other authors](assets/popular-skills.png)](assets/popular-skills.png) |
| Items from Git repositories: the public [kliprun-marketplace](https://github.com/klipbn/kliprun-marketplace) and those you add, private ones too. | Anthropic’s marketplace of more than 300 Claude Code plugins, the most installed first, and well-known collections of other authors. |

- **Look before you install.** The dialog shows the text, the files and what an item runs. KlipRun does not check what others have written, and your agents run servers and plugins with the rights of your account.
- **Your own version stays.** An item that differs from the one in the repository is replaced only after you have ticked that agent. Skills, subagents and the code of plugins then go to the Trash.
- **Share your own.** **Only on this Mac** lists what none of your repositories has. **Send to Git** opens a merge request or a pull request with one of these items and uses the sign-in your Mac already has. Before anything leaves, you see the files, the text of the request and what looks private. After the merge everybody who has the repository in KlipRun can install it.

These pages need Git, which comes with the macOS Command Line Tools. **Repositories** also names one that only colleagues of KlipRun’s author can read. Nothing depends on it, and you can take it off the list.

## From your phone

Connect a Telegram bot of your own in **Settings → Telegram** and follow your agents away from the desk. It is off until you do.

- **A topic for every session.** You see how long the agent has been working and with which tools, read its answers and write to it, also while it works. Its questions and requests for permission come with the same choices as in the terminal. A finished session goes on in a new tab.
- **All of them at a glance.** `/sessions` shows who waits for you and for what, who works, and the last words of each. The list keeps itself up to date. `/usage` and `/stats` show limits, tokens and time.
- **New tasks.** Write in a new topic, then choose the project and the agent. The tab opens behind the others and leaves your screen and keyboard alone.
- **Topics do not pile up.** The topic of a session is deleted a minute after you close the session on the Mac. `/close` closes it from the phone, after asking you.

To set it up, send `/newbot` to [@BotFather](https://t.me/BotFather) and paste the token into KlipRun. Scan the code with the phone and press **Start**. Make a bot for KlipRun alone, because Telegram gives the messages of a bot to one program only. Then choose **All projects** or tick only some folders. No session is sent before that.

The bot listens to one person, and KlipRun opens no port on your Mac. It answers while KlipRun is open and the Mac is awake. Chats with bots are not end-to-end encrypted: Telegram stores the titles, prompts, answers, questions and commands that the bot sends. Whoever gets into your Telegram account can give tasks to your agents, so turn on Two-Step Verification there.

## Live Assistant

One window follows the meeting: pick it, prepare, listen, then review the result. The latest suggested reply stays large in one place, with the transcript beside it.

- **Meetings** shows your day and everything you saved. Search transcripts and replies, filter by project, or select several meetings as context for a follow-up. Each meeting shows its project, one of those in Sessions. Click it to move the meeting or to create a project. You can open saved meetings while you listen. Right-click one to export or delete it.
- **Connect calendar** adds your CalDAV schedule. Enter your HTTPS server and credentials or choose **Import env…**. KlipRun stores the connection in macOS Keychain and reads one calendar. Pick an event to fill in its title, time, location and description. Times are in your time zone, declined meetings are left out and the schedule stays up to date while the window is open. Your calendar stays unchanged.
- **Prepare** keeps your notes, reports or a project folder together. Drop files on the window and ask for a brief before the call. The agent reads relevant passages from the files you add. Choose **Share excerpts only** to limit it to the displayed excerpts.
- **Live** suggests a reply to the latest question or answers one you type yourself. Press **Suggest reply** as soon as you hear the question. KlipRun finishes recognizing the phrase first. A reply starts with a sentence or two to say aloud, followed by supporting points. The transcript follows the newest words and stays where you are when you scroll back. Point at any line in it and click **Answer** for an explanation and a possible response.
- **Speakers** are told apart by voice. The transcript shows **Speaker 1**, **Speaker 2** and so on. Click a speaker to enter a name, which stays with the saved meeting. Voices are compared on your Mac and are never saved.
- **Auto answers** replies without a click. It notices questions and requests, waits for a brief pause and stays silent when nothing is needed from you. The line above the reply shows what it is doing. Enter **Your name** in **Settings → You** so it reacts when someone calls you. Every check counts toward your agent's usage.
- **Review** names the meeting, summarizes decisions and open questions and puts agreed next steps into **Action items**. Choose **Short**, **Detailed** or a summary style of your own, written in your words. Edit everything in place, then click **Save** or export text.
- **Open in Agent…** hands the meeting to Codex, Claude Code, OpenCode or Antigravity in a new terminal tab. Pick the model, effort and folder, and optionally what to do first, then keep working with the meeting there.
- **Settings** are in one panel: the gear in **Meetings** or **… → Settings** in a meeting. **Names and terms** tells speech recognition how to spell the people, products and abbreviations of your work. Describe yourself and how you want to be answered, choose the language of replies, and let **Stop** summarize and save the meeting by itself.
- **A call is not lost.** Closing the window puts it away while the recording goes on, and the **Live** button shows a red dot. If the microphone or the call drops out, the other one is still transcribed and KlipRun reconnects by itself. Until you save, a recovery copy of the text stays on your Mac and comes back as a draft after a crash. You can turn the copy off.
- The bottom bar holds the recording controls, audio source and agent. It remembers the audio source, Auto answers and your model and reasoning effort for each agent. You can switch agents while listening. For OpenCode, choose a model before setting **Effort**. Antigravity includes the level in its model ID.
- With the microphone on, choose which one to listen to in **Settings → Audio**. **System default** follows a new headset during the call. **Microphone sensitivity** below it ignores sound quieter than the marker, such as a noisy room.
- Live Assistant stays above the main KlipRun window when you switch back. **Keep on top** holds it above other apps too, on every desktop and over a call in full screen. Its buttons leave the keyboard to the call. **Hide to menu bar** puts the window away, and a click on the waveform icon in the menu bar brings it back. You can also minimize it to the Dock. **Hide from screen sharing** keeps the window out of screen sharing, recordings and screenshots while you still see it. Test it with your call app first. The titles of saved meetings also appear in Sessions in the main window, which a shared screen shows.
- **Voice** says text in a copy of your own voice, in a call or as an audio message for a chat. It is off until you turn it on in **Settings → Voice**. You record your voice in KlipRun by reading three short texts aloud, and audio files cannot be imported, so nobody else's voice can be copied. Nothing is spoken without your click, and Esc stops it from any app. Calls hear it through the free BlackHole 2ch driver. Once you stop the meeting and the call no longer listens, KlipRun lets go of your microphone. Voice needs macOS 14 or later and a one-time download of about 3 GB, and everything runs on your Mac. Tell the people you talk to that some phrases are spoken by a copy of your voice.
- **Speech is recognized on your Mac**, on macOS 13.3 or later, after a one-time model download. Choose the model in **Settings → Audio**: Whisper in three sizes, or TinyASR, a quick 39 MB model for Russian, English and Ukrainian. Every new part of a long line is heard together with the words before it, so the text gets better while the person is still talking. A separate 27 MB voice model tells callers apart. A 0.9 MB speech detector keeps key clicks, breaths and most coughs from turning into words nobody said. Both download with the speech model, or when you start listening if you already have it.

Each suggestion keeps its question, timestamp, agent, model and the files consulted.

Get consent before recording. KlipRun does not save meeting audio. The selected CLI and its provider receive meeting text and permitted source content when you request assistance or while **Auto answers** is on. They may retain that data. With Codex, the MCP servers from your configuration stay off during meetings.

## Meet the team

Office shows the same sessions as characters in a shared space. Each one wears a plate with its title, its agent and what it is doing, readable however many agents work. Signs over the heads show who needs permission, an answer or input, and a failed agent stays at its desk with a red plate. Rest the pointer on a coworker for its project, model, context and last reply, or press **N need you** to go through everyone waiting for you. Choose a room and click an agent to open its conversation.

| [Orbital Station](assets/office-orbital.png) | [Greenhouse](assets/office-greenhouse.png) |
| :---: | :---: |
| [![Agent desks aboard a space station](assets/office-orbital.png)](assets/office-orbital.png) | [![Agent desks among plants in the greenhouse](assets/office-greenhouse.png)](assets/office-greenhouse.png) |

<sub>All screenshots use fictional sessions and usage data. Click a screenshot to see it full size.</sub>

---

[All releases](https://github.com/klipbn/kliprun/releases) · [Report a problem](https://github.com/klipbn/kliprun/issues/new) · [License](LICENSE) · Made by [klipbn](https://github.com/klipbn)
