# Relay Chief: plan

Status: proposal. Nothing is built. No build starts until the owner approves this plan in writing (gate G1 below).

Companion document: [threat model](relay-chief-threat-model.md). The plan and the threat model are approved together.

## 1. What Relay Chief is

Relay Chief is a free, open-source (MIT, Compass AI Group LLC) voice-run chief of staff. You talk to a chat in the Claude desktop app. A small local helper program (a "connector") types your words into a Claude Code session that acts as your chief of staff. That session does the work and writes back a short answer, and the desktop app speaks it.

```
You (voice)
   |
Claude desktop app, voice mode
   |  calls the local connector
Connector (a small Python program the app starts)
   |  types "[VOICE v12] <your words>" into the chief's terminal pane
Claude Code session (the chief of staff)
   |  runs a reply script with one to three spoken sentences
Connector returns the answer, the app speaks it
```

The product is the whole working chief of staff: the agent's instructions, the voice link, and the pattern of it directing other agents. It is not only a connector.

The design comes from an existing private bridge (files `voice_mcp.py`, `voice_reply.py` and a setup guide). This plan turns that private bridge into something a stranger can install safely.

### Plain words used in this plan

- **Connector:** a small program the Claude app starts on your computer. It passes your request on and brings the answer back.
- **Terminal pane:** one window of the text-based tool where the chief's Claude Code session runs.
- **Shell:** the program in a terminal that runs the commands you type. If the chief is not running in a pane, the pane is a shell.
- **Permission settings and hooks:** Claude Code settings that make it ask first, refuse, or run a check before an action. A hook is a command that runs automatically at set moments.
- **Tunnel and relay:** a service that gives a program on your computer a public internet address, and carries the traffic to it.
- **OAuth:** the "sign in with" system. You approve once and the app gets a limited pass that can be cancelled, instead of a password or a fixed key.
- **Checksum:** a short fingerprint of a file. If one byte changes, the fingerprint changes.

The threat model adds a few more terms where it needs them.

## 2. Decisions the owner has already made

These come from the owner's interview record (`REQUIREMENTS.md`, items 1 to 18) and the task request. They are not reopened here.

- The audience is non-technical. Anyone must be able to install it without help from the owner.
- The owner's own Mac stays local-only. It never runs the online mode.
- Phone voice is in scope, through an online connector, which is the main mode for other users (`REQUIREMENTS.md:15`). Local-only is the fallback.
- Install is one command.
- Build order is local bridge, then installer, then phone connector.
- Voice is the user's own choice, and the product warns every user before they turn it on (`REQUIREMENTS.md:9-11`).
- Routine requests may be spoken. Messages to real people, deletions, purchases and infrastructure changes are read back and wait for a typed yes (`REQUIREMENTS.md:18`). Under the Careful choice a spoken yes never approves one of those. Under the bypass choice the tool does not force that typed yes for a push, a delete or a send (next item), so the read-back there rests on instructions alone, and whether item 18 still holds there is open question Q12.
- Push, delete and send use Claude Code's default approval behavior. Relay Chief adds no override for those three. With the narrow allow list they ask by default. With bypass, the default is that nothing asks, so a push, a delete or a send runs without a prompt. "Send" means a message or email to a real person or an outside service through a connected account. It does not mean a message between sessions or the voice reply. What the default does under each choice is unverified (threat model section 8, item 16).
- Relay Chief is not a way around Claude Code's defaults. It follows Claude Code's own security standards and does not change or weaken those defaults. The README and the lessons-learned section, which are separate deliverables, say so in these words. For the owner to see before G4: this sentence is meant narrowly. Relay Chief uses only Claude Code's own permission settings. It does not patch, bypass or switch off Claude Code's safety checks. The allow list lets the routine actions shown on the screen run without asking.
- Telling users to keep one pinned chat, or to type a first message before speaking, is not acceptable as the way the product works: "I can't tell people to do that" (`REQUIREMENTS.md:8`). Today's workaround (`SETUP.md:89-99`) is exactly that, so it can only be a stopgap. Q3 asks what that means for releasing Phases 1 and 2.
- A short local log that deletes itself, 7 days proposed (`REQUIREMENTS.md:26`).
- First public version targets Mac and Linux, with tmux and Herdr both supported. Windows is out (`REQUIREMENTS.md:23`).
- No support is promised. GitHub issues are allowed (`REQUIREMENTS.md:27`).
- No tunnel, public URL, third-party relay or network software install without a written plan and the owner's explicit approval (`REQUIREMENTS.md:12`).

## 3. Scope

In scope:

1. A local connector that carries a spoken request to a Claude Code session and the answer back.
2. Starter instructions for each role in the multi-agent setup (section 5, "The multi-agent setup"): the chief of staff, which only dispatches; the section Orcistrator; and the workers. They include the rule that risky actions stay typed.
3. Text for the desktop app's project instructions.
4. Voice warnings shown before a user turns voice on.
5. A one-command installer for Mac and Linux that sets all of this up on the user's own computer.
6. An online connector so a chat started on a phone, including one started in voice, can reach the user's chief of staff. Each user runs it on their own computer and accounts. Nothing runs through the owner or Compass AI Group.
7. A plain, step-by-step user setup guide for a non-technical reader. It covers the whole multi-agent arrangement and the paid Claude plan requirement (`REQUIREMENTS.md:22`). Scope and outline are in section 5.
8. A short local request log with automatic deletion.
9. Bootstrapping instructions: the single entry point the setup guide and the installer both hang off, from a new user with nothing to a working Relay Chief. Section 5 says where it lives and what it covers.

## 4. Out of scope

- Windows.
- Any server, relay, account or service run by the owner or Compass AI Group. Users bring their own.
- Anything on the owner's own Mac beyond the local bridge he already has. No release step touches his setup.
- Letting the chief speak first or interrupt. A voice chat speaks only when the user speaks or a tool returns (`SETUP.md:122`).
- Approving a risky action by voice (decided, `REQUIREMENTS.md:18`).
- Telemetry, analytics or any data sent to the project.
- Auto-update.
- Paid tiers, hosting, billing.
- A native phone app. The phone uses the Claude app.
- Reading web pages or documents inside the voice chat. The voice project does nothing else, because anything it reads could carry a planted instruction (`SETUP.md:73`).
- Fixing Anthropic's limit that a chat started in voice does not load local connectors (`SETUP.md:66`, `SETUP.md:78-87`). Phase 3 routes around it. It does not fix it.

## 5. The three phases and the written deliverables

Each phase ends with a stop. The next phase starts only after the owner approves it in writing (gates in section 7).

Build order, with the two written deliverables placed in it:

1. Phase 1 starts with the bootstrapping instructions (first draft, by-hand path). Everything else in Phase 1 is checked by following them on a clean account.
2. Phase 1 continues: connector, role instructions, starter settings, tests, and the setup guide chapters for the local setup.
3. Phase 2 adds the one-command path to the bootstrapping instructions and the guide. The installer is checked against the by-hand path.
4. Phase 3 adds the phone chapter to both, after its own plan is approved.

### Phase 1: local bridge

What it delivers:

- The bootstrapping instructions, first draft (see "Bootstrapping instructions" below).
- The connector, rewritten from the private bridge with the fixes in section 6: no personal paths or names, settings in one config file, a safer way to find the chief's terminal pane, tickets that cannot collide, a private data folder, and 7-day deletion of requests, answers and logs.
- Terminal support for Herdr and tmux. tmux is not built today (`SETUP.md:31`, `SETUP.md:121`).
- Starter instructions for each role (chief, Orcistrator, worker) and the desktop project instructions, with a list of speech-recognition fixes the user can edit. Each voice line carries a marker with a per-install random tag (`[VOICE vN]` plus the tag). The chief sees the tag on every real line, so the tag only stops text planted by someone who has never seen one.
- The voice warning text (for the owner to approve, gate G4).
- A reply script that takes the answer from standard input (a quoted block of text), never as a double-quoted argument, with starter instructions that say so.
- Starter permission settings for each role, shipped as one settings template per role, and a decision on the permission mode the chief runs in (Q6). The chief has no shell except one allowed command: the reply script, in its standard-input form, with a quoted heredoc delimiter, no output redirection and no environment prefix. Every other shell command is denied. No allow rule in any template may match a push, a delete or a send: no `git` wildcard, no `rm`, no connector wildcard that covers a send or delete tool. This is the plan's first choice for how the chief answers a voice line while it only dispatches. If section 8 item 10 of the threat model finds that an allow rule cannot refuse every bypass named there (an unquoted heredoc, a redirect over another file, a prefix that moves the script's folder), the connector tool becomes the main route: the answer goes back through a tool the chief calls, and the chief needs no shell at all.
- A test script run from the command line, and a written adversarial test list (injected `[VOICE]` lines, a shell pane in place of the agent, stale answers, a permission prompt left open, an answer that contains shell syntax, a message between sessions that claims to approve something, any other shell command run by the chief, a hard action requested by voice, and a push, a delete and a send each tried under each permission choice, with the result written down).
- The user setup guide chapters for the local setup, written by hand and followed on a second, clean user account. This is how the installer's work gets checked later.

Network use: none. The connector talks to the desktop app over standard input and output, and to the terminal on the same computer.

Done when: a person who is not the owner follows the guide by hand, gets a spoken answer in a typed-first chat, and the adversarial tests in the threat model (phase 1 rows) pass. The typed-first step is the known workaround for the Claude app's limit, and the owner has said product users must not be told to do it. So Phase 1 as it stands is a build and test stage. Whether it is released to the public before Phase 3 is open question Q3.

### Phase 2: one-command installer

What it delivers:

- One command a user pastes into a terminal on Mac or Linux. It installs Phase 1 only. It makes no network call except to fetch Relay Chief itself from its one official location.
- A plain-language list of every change, shown before anything is written, then a yes or no.
- A backup of the desktop app's config file, a merge that keeps the user's other connectors, and a restore path.
- Changes to the user's agent instructions and to each role's permission settings, each marked so it can be removed cleanly. The installer writes the chief's settings. For sections the user adds later, it provides the `add-section` command (see "The multi-agent setup").
- No administrator rights.
- A `doctor` command that checks each piece and says what is wrong in plain words, and an `uninstall` that puts back every file it changed.
- The voice warning, shown and acknowledged during install.
- One permission choice, shown on its own screen: Careful (the narrow allow list, Q6 option C), already selected, or Claude Code's own bypass mode, which is never selected for the user. Nothing is written until the user picks. The choice is recorded. Both run routine requests with no prompts. The screen text is in "The permission choice" below.
- The one-command path added to the bootstrapping instructions and the guide.
- What it installs and what it leaves to the guide: see "What to install first" below.

The installer is the highest-risk part of the first two phases. The threat model treats it as a primary target: it runs as the user, and the files it edits decide what the connector runs every time the desktop app starts (`SETUP.md:50-58`) and what authority the chief gives to a voice line (`SETUP.md:59`).

Done when: the installer runs on a clean Mac account and a clean Linux account, `doctor` passes, `uninstall` leaves both accounts as they were (compared file by file), and the tampered-installer rows of the threat model each have a passing check.

### Phase 3: phone connector

What it delivers:

- An online front end for the connector, so a chat that starts on the phone, in voice, reaches the user's chief of staff.
- Sign-in by OAuth as the recommended mode. A long secret key in a request header is allowed as a weaker mode, with a clear warning (`REQUIREMENTS.md:17`).
- Two ways to carry the traffic, the user's choice: a free third-party route (for example a Cloudflare Tunnel or a Tailscale Funnel) or a self-hosted route on the user's own domain or server. Each has its own warning (`REQUIREMENTS.md:16`).
- Online mode off by default, switched on by a separate command, with a status command that says whether it is on, and a one-step kill switch.
- A reduced-authority rule for requests that arrive over the phone. Enforcing it probably needs a separate, restricted session (see Q4 and the threat model).
- Step-by-step instructions the user follows. The installer does not install tunnel software in the first release (open question Q5).

Phase 3 builds nothing until it has its own written plan: the chosen sign-in design, the chosen carriers, and an updated threat model, each approved by the owner in writing. This document only scopes it. Section 7 lists the gates.

Done when: the Phase 3 plan has been approved, an independent review of the code against the threat model has no open findings, and the owner has signed the threat model.

### The multi-agent setup

The product is a whole arrangement of Claude Code sessions, each in its own terminal tab. The user sets it up themselves, so the guide and the instructions below describe it in plain words.

- **Chief of staff.** One session. It only dispatches: it takes the user's request (typed or by voice), decides which section it belongs to, and passes it on. It does not edit files, run builds or run Foreman itself.
- **Orcistrator.** One session per section (a section is one area of the user's work, such as a project). It plans the work, runs Foreman for that section, and hands tasks to workers. Foreman is run by the Orcistrator and never by the chief.
- **Workers.** Sessions that do the hands-on work for one section. The default workers are Opus (for review and design) and Sonnet (for building). A local model such as Qwen can be added as an optional extra (Q10).
- **Messages between sessions.** Sessions pass requests and answers to each other. A message from another session is information, not the user's approval. Under Careful, only a typed yes from the user approves a hard action.

**A hard action across sessions.** The chief only dispatches, so the session that does a hard action (a message to a real person, a deletion, a purchase, an infrastructure change) is a worker. The path for a user who has no technical background:

1. The worker prepares the action and stops at its own permission question, which shows the exact action. With Careful, the tool enforces that stop by Claude Code's default (threat model T4.1), not the model. Under bypass nothing stops there: the worker does the action, and only the worker's role instructions tell it to stop and report first.
2. The worker reports to its Orcistrator, which reports to the chief: "waiting for a typed yes, in tab NAME: <the action>".
3. The chief reads the action back by voice and names the tab. If the action is too long to speak, the chief says what it touches and that the full text is on screen in that tab. A spoken yes never approves it.
4. The user finds the tab by its name. Guide chapter 7 has the user name every tab by role and section, for example "chief", "garden-orcistrator", "garden-sonnet". The chief says that name.
5. The user reads the full action in that tab and types yes there, and nowhere else. The chief, the Orcistrator and other workers never type or pass the yes.

These five steps hold under Careful. Under bypass the worker does not stop at step 1, so steps 2 to 5 do not happen. Only the worker's role instructions tell it to stop and report before a hard action. That is model-enforced, and the chief learns of the action only if the worker stops.

Voice lines are typed only into the chief's tab (T1.13), so a question open in a worker's tab never receives a voice line's keystrokes.

**Settings for each role, and for sections added later.** Relay Chief ships one settings template per role: chief, Orcistrator, worker. The installer writes the chief's. Orcistrators and workers open in project folders the user picks later, which the installer cannot know. So the `add-section` command takes a folder the user names, shows the settings it will copy in for each role, and asks. It writes the per-user settings file, which is not committed, and never the project's shared settings file, so the copy cannot end up in the user's repository. `doctor` checks that git ignores that file. The guide uses it in chapter 6, with a by-hand copy of the same template as the fallback (user-enforced). `doctor` lists each registered folder and says which role settings are missing. Whether per-folder settings can do this, and how they combine with settings the project already has, is unverified (threat model section 8, item 10).

Which role may do what, and which of those limits a tool enforces, are in the threat model, section 6, rows T4.1 to T4.9.

### The permission choice

The installer asks one question about permissions, once, with a plain explanation. The user decides nothing else about permissions, and Claude does not ask about permission settings again. Careful is already selected when the screen appears. Bypass is never preselected. Nothing is written until the user picks.

- **Careful (recommended, preselected).** The narrow allow list of Q6, option C. Claude does the short list of routine things without asking, and anything else asks first by Claude Code's default.
- **Bypass.** Claude Code's own documented mode, in which Claude does not ask before most actions. The user chooses it. Relay Chief does not add it, never turns it on silently or by default, and does not change what it does.

Relay Chief is not a way around Claude Code's defaults. It follows Claude Code's own security standards and does not change or weaken those defaults. The README and the lessons-learned section are separate deliverables, and each carries this statement in these words. For the owner to see before G4: this sentence is meant narrowly. Relay Chief uses only Claude Code's own permission settings. It does not patch, bypass or switch off Claude Code's safety checks. The allow list lets the routine actions shown on the screen run without asking.

Push, delete and send follow Claude Code's default in both choices. Relay Chief adds no override for push, delete and send. With Careful they ask, provided no allow rule matches them. With bypass they run without a prompt. "Send" means a message or email to a real person or an outside service through a connected account. It does not mean a message between sessions or the voice reply.

What a user who picks bypass gives up: the permission setting no longer protects against a harmful message. A voice line, a chat message, or text in a file the chief read could make Claude run commands, change files, use connected accounts, and push, delete or send, without a question. Claude's own judgment is the only check, and it can be talked out of its caution. The setting does not protect against a tampered installer in either choice, because the installer runs before any session starts and can write the settings itself. The installer's integrity is covered by G10 and T2.1 to T2.11. The chief's instructions still say to read a hard action back, but that is wording and not a lock. How the phone path behaves under bypass is open question Q13.

What Claude Code's default does under each choice is not checked (threat model section 8, item 16). The screen text says only what is known.

Screen text, for the owner to approve word for word (G4). Draft:

> Choose how Relay Chief asks for permission. Careful is already selected. Nothing is saved until you choose.
>
> Careful: Claude asks first for anything outside a short list of routine actions. It asks before pushing code, before running a delete command, and before sending a message or email to a real person from a connected account. Routine requests run without questions.
>
> Bypass: this is Claude Code's own bypass mode. You are choosing it. Relay Chief does not add it and never turns it on for you or by default. With bypass, Claude stops asking before most actions. This is faster. It also means a harmful message, such as a voice line or text in a file Claude read, can make Claude run commands, change files, use your connected accounts, push code, delete things and send messages, with no question. Only Claude's own judgment is left as a check, and it can be fooled.
>
> Relay Chief does not change or weaken Claude Code's own safety rules.

The Careful paragraph's claim about push, delete and send is only true if section 8, item 16 confirms the default and no allow rule matches those actions. The text is not final until it does.

### What to install first

Relay Chief assumes the following are already on the computer. The guide tells the user how to get each from its official page. The installer installs none of them, because installing software from the network needs its own approval (G9).

| Needed first | Why | Notes |
|---|---|---|
| A computer running macOS or Linux | Windows is out of scope. | Whether the Claude desktop app exists on Linux is open (Q1). |
| A paid Claude plan | The voice link and several sessions need it (`REQUIREMENTS.md:22`). | Every extra session uses the same plan allowance (threat model A10). The guide says how many tabs to start with. |
| The Claude desktop app | The voice chat lives there. | |
| Claude Code | Every chief, Orcistrator and worker is a Claude Code session. | |
| A terminal tool: tmux or Herdr | Each session needs its own tab or pane, and the connector types into one. | Both are supported (`REQUIREMENTS.md:23`). |
| Foreman | The Orcistrator uses it to run tasks with review. | How users get it is open (Q11). |
| A local model server | Only for the optional Qwen worker. | Needs local hardware that can run a model. See below. |

What the one-command installer sets up (Phase 2): the connector; the starter instructions for each role; the chief's permission settings and one settings template per role; the `add-section` command; the one entry in the desktop app's config; the private data folder; `doctor` and `uninstall`. It shows every change first and asks.

What the guide covers that the installer does not: getting the prerequisites above; opening the tabs and starting each session; adding an Orcistrator for a new section; adding workers; turning voice on and reading the warning; checking that it works; turning it off; using the phone after Phase 3. The first release has no command that opens the tabs. The user opens them by following the guide.

What needs local hardware:

| Part | Hardware | Most users |
|---|---|---|
| Chief, Orcistrators, Opus and Sonnet workers | Any ordinary computer. The work runs on Anthropic's servers. | Yes. |
| Qwen worker | A computer that can run a large language model locally, plus a local model server that speaks the same interface as Claude Code expects. Relay Chief does not ship it. | No. Most users will not have this. |
| Online phone connector (Phase 3) | The user's own computer stays on and connected. | Optional. |

### User setup guide

Where it lives: `docs/guide/` in the Relay Chief repository, one file per chapter. Written at build time, from Phase 1 on. Audience: a person who has never used a terminal. Each chapter says what the user will see on the screen after each step, and what to do if it is not there.

Outline:

1. What you are building: a picture of chief, Orcistrators and workers, in a few lines and one drawing.
2. What you need first: the list above, with links to each official page, and a plain note about the plan allowance.
3. Get Relay Chief: the one official place (G10) and how to check it.
4. Set it up: the one command (Phase 2), or the by-hand steps (Phase 1).
5. Start the chief of staff: open a tab, start the session, see the starter instructions load. Explain that this session only dispatches.
6. Add your first section: run `add-section` for the project folder (Phase 2; by-hand copy before that), then open a tab for the Orcistrator and say which project it owns.
7. Add workers: Opus and Sonnet tabs for that section, each its own tab. Name every tab by role and section. Optional: a Qwen worker (only if Q10 says so).
8. How work flows: the user asks the chief, the chief hands it to the Orcistrator, the Orcistrator runs Foreman and gives tasks to workers. Which things need a typed yes under Careful, and the five steps of a hard action: the worker stops, the chief reads it back and names the tab, the user finds the tab by its name and types yes there.
9. Turn on voice: read the warning, accept it, try one request. Why the chat sometimes will not load the connector (`SETUP.md:66`) and what to do.
10. Check and fix: run `doctor`, read its answers, what to do for the common failures.
11. Turn it off: how to stop each session, turn voice off, and uninstall.
12. Phone (after Phase 3): the plan's own chapter, with the warning for each carrier.

The guide is also read by an independent reviewer for plain language (threat model section 9).

### Bootstrapping instructions

What it is: one document that takes a new user from nothing to a working Relay Chief, in order. The setup guide and the installer both start from it. The README only points to it.

Where it lives: `BOOTSTRAP.md` at the root of the Relay Chief repository. The guide chapters in `docs/guide/` carry the detail it links to.

Place in the build order: first deliverable of Phase 1, as a by-hand path. Phase 2 adds the one-command path. Phase 3 adds the phone step. It is written at build time. Nothing about it is written now. Any public text, this one included, needs the owner's typed go on the exact text (G12).

What it must cover, in order:

1. Check the computer and the Claude plan.
2. Install the prerequisites (table above) from their official pages.
3. Get Relay Chief from its one official location and check the file.
4. Run the installer, or follow the by-hand steps. See the list of changes before they are made.
5. Read and accept the voice warning.
6. Start the chief of staff tab.
7. Start one Orcistrator and its workers.
8. Run `doctor`.
9. Make a first request, typed, then by voice.
10. Turn it off, and uninstall.

Done when: a person who is not the owner follows it on a clean account, with no help, and reaches step 9.

## 6. Release-readiness fixes in the existing bridge

Report only. None of this code or these documents were changed. File and line numbers refer to the existing bridge's files. `voice-http.diff` line numbers are lines of that diff file. This section is technical, written for the person who makes the fixes and the reviewer.


### Secrets

| Where | Problem | Fix before release |
|---|---|---|
| `voice-http.diff:16-17`, `voice-http.diff:63` | The secret comes from an environment variable and is checked against the URL path. A path secret lands in proxy logs, browser history and screenshots. | Do not ship this design. Use OAuth or a header key (Phase 3 plan). |
| `voice-http.diff:63` | The secret is compared with `==`, so the comparison time can leak where a guess went wrong. There is no rate limit or lockout. | Constant-time comparison, rate limit, lockout. |
| `voice_mcp.py:47-54`, `voice_mcp.py:208-209` | Log and data folders are created with default permissions. Requests and answers are plain text and are never deleted. | Private folder (owner-only permissions), files owner-only, automatic deletion after 7 days. |
| `voice_mcp.py:128`, `voice_mcp.py:180` | Error text from the terminal tool and from Python is returned to the chat. It can contain file paths. | Return a fixed plain message to the chat. Keep detail in the local log only. |
| `SETUP.md` (step 2, `SETUP.md:50-56`) | The sample config shows a real absolute path. | Replace with placeholders the installer fills in. |

No actual API key, token or password appears in `voice_mcp.py`, `voice_reply.py`, `SETUP.md` or `REQUIREMENTS.md`. The risk is the design, not a pasted secret. `project-instructions.txt` holds no secrets either, but it names the owner and private terms throughout (see the names table). `naming-prompt.md` exists in the same documents folder and was not reviewed. It needs the same check before release.

### Personal paths

| Where | Problem | Fix before release |
|---|---|---|
| `voice_mcp.py:13` | Default path to the terminal tool is under the owner's home folder. | Find the tool on the user's PATH at install time and write the result into config. |
| `voice_mcp.py:11-12`, `voice_reply.py:9-10` | Data folder defaults to a folder inside the owner's repository. | Per-user data folder chosen by the installer. |
| `SETUP.md:50-56` | The config example holds the owner's home path and a fixed Python install path. | Installer finds Python and fills in both. |
| `SETUP.md:42` | Points to pages outside the repository. | Remove. Public docs must stand alone. |

### Hardcoded names and setup-specific behavior

| Where | Problem | Fix before release |
|---|---|---|
| `voice_mcp.py:14-15` | Default pane title is the owner's agent name. | Name comes from config, set during install. |
| `voice_mcp.py:1`, `voice_mcp.py:17`, `voice_mcp.py:21`, `voice_mcp.py:23` | Module description and tool text name the owner. | Neutral wording ("the user"). |
| `voice_mcp.py:100`, `voice_mcp.py:128`, `voice_mcp.py:132` | Error and wait messages carry a fixed agent name. | Use the configured agent name. |
| `voice_mcp.py:32-34`, `voice_mcp.py:145-164` | A status tool reads local state files that exist on one setup only. It is useless to anyone else and exposes that state. | Remove from the public connector, or make it a plugin that reads a file the user chooses. Not in the online connector. |
| `SETUP.md:3`, `SETUP.md:7`, `SETUP.md:12`, `SETUP.md:14-18`, `SETUP.md:44`, `SETUP.md:59-60`, `SETUP.md:68`, `SETUP.md:105-106`, `SETUP.md:116` | Owner's name, project and agent names, and a model name used as the example of misheard words. | Rewrite for a general reader. |
| `project-instructions.txt:1`, `:3`, `:11`, `:13`, `:15`, `:17` | The desktop project's instructions name the owner and private terms, and point at a status tool. They also tell the chat to relay every request "without being asked" and "never ask permission first" (line 3), which the threat model treats as a risk. | Rewrite as part of the starter text. Review the "never ask" wording. |
| `REQUIREMENTS.md` (whole file) | An interview log in the owner's words with times, a private tracker id (`REQUIREMENTS.md:28`) and private terms. | Do not ship. Convert to a public requirements page without names or times. |
| the chief's instructions file, voice section | The rule that makes the chief treat a `[VOICE vN]` line as the owner. Written for one setup. The reply rule ("Answer by running ... `voice_reply.py vN "<answer>"`") puts the answer in double quotes. | Rewrite as the starter instructions. Pass the answer on standard input. |

### Behavior that needs a fix, not only a rename

| Where | Problem | Fix before release |
|---|---|---|
| `voice_mcp.py:88-100`, `voice_mcp.py:125` | The pane is found by title and the text is typed into whichever pane matches. Any program can set a terminal title. If the chief's session has ended, the pane is a shell, and the spoken words run as shell commands. | Pin the pane id at install time. Before typing, check the pane is running the agent. Refuse otherwise. |
| `voice_mcp.py:77-85`, `voice_mcp.py:103-115` | A damaged counter file restarts tickets at 1, and the connector then reads the old answer for the new ticket. Outbox files are never deleted. Two connector processes can share a ticket. | Random ticket suffix, answer must postdate the request, deletion after use. |
| `voice_mcp.py:63-66` | The cleaner removes characters below space but keeps DEL and the 0x80 to 0x9f range, some of which terminals treat as control codes. DEL is the delete-back key. | Allow only printable characters. |
| `voice_mcp.py:125` | The request is typed as keystrokes into the same pane where the chief shows its permission questions and the user types. Nothing checks that the chief is idle at an empty prompt. `SETUP.md:69` already records a voice line merging with the user's own typing. | Type only when the chief is idle at an empty prompt. Refuse during a permission question or half-typed line. Needs checking for Herdr and tmux. |
| `voice_reply.py:16`, the chief's instructions (reply rule), `SETUP.md:17` | The answer is passed as a double-quoted argument. Double quotes do not stop `$(...)` or backticks, so a quoted email or web page can run as a command if the chief does not escape it. | The reply script reads the answer from standard input. The instructions say how. |
| `voice_mcp.py:137-142` | `check_chief` accepts any ticket whose inbox file exists. Tickets are sequential and kept, so anyone who can call it can read old answers. | Random ticket ids and deletion after use. |
| `voice_reply.py:17`, `voice_reply.py:23-28` | A reply for a ticket can overwrite an earlier reply. | Refuse a second reply for one ticket. |
| `voice_mcp.py:122-125` | The marker is `[VOICE vN]` with a counter, so anyone who has seen one line can write a fake. | Add a per-install random tag to the marker. The chief sees the tag on every real line, so it only stops text planted by someone who has never seen one. |
| `voice-http.diff:79-85` | A negative `Content-Length` passes the size check and makes the read wait until the connection closes. A non-numeric one raises an error. | Reject both. Cap the body at about 16 KB, not 1 MiB (`voice-http.diff:18`); the message itself is cut to 2000 characters (`voice_mcp.py:66`). |
| `voice-http.diff:102` | A session id is issued and never checked. | Check it, or do not issue one. |
| `voice-http.diff:113`, `voice_mcp.py:74`, `voice_mcp.py:103-115` | One thread per request, each holding up to 50 seconds. A few requests can use up every thread. | Fixed worker pool, a queue limit, a shorter wait. |
| No file | The 11-test spec mentioned in `SETUP.md:42` is not in the code repository. There are no tests next to the code. | Tests ship with the code (Phase 1). |
| No file | No license header or notice in the existing scripts. | Add the MIT notice when the code moves to the Relay Chief repository. |

## 7. Owner approval gates

Each gate needs the owner's written, dated approval of that exact item, recorded in the project's task record. A menu click or a spoken yes does not count. Anything marked "network" stays unbuilt and unrun until its gate is signed.

| Gate | What the owner approves | Needed before |
|---|---|---|
| G1 | This plan and the threat model, as written | Any build of any phase |
| G2 | Phase 1 build start (may be granted with G1) | Phase 1 code |
| G3 | Phase 2 start, after Phase 1 passes its checks | Installer code |
| G4 | The exact voice warning text and the exact permission-choice screen text | Phase 1 test with outside users, and any release (see Q3) |
| G5 | The Phase 3 written plan: sign-in design, carriers, updated threat model | Any Phase 3 code |
| G6 | Each network-facing part: the front end that listens for requests. Any listener or tunnel test runs on a separate computer, never the owner's Mac. A second user account on his Mac does not count. | Building or running it |
| G7 | Each tunnel or public URL option, one by one | Building, testing or documenting it as ready |
| G8 | Each third-party relay (a service that carries or can see the traffic) | Same |
| G9 | Each network software install, including any dependency the installer fetches and any tunnel software | Same |
| G10 | The official download location and the installer command text | Publishing the command anywhere |
| G11 | Signed threat model, plus an independent review of the code against it with no open findings | Any release |
| G12 | Each public item: repository, release, project page text, name and licensing check | Pushing or publishing anything. The owner types a go for the exact text. That includes the bootstrapping instructions, the setup guide and the README. This gate covers what the project publishes. A push by a session on the user's computer follows Claude Code's default for the chosen permission choice, with no Relay Chief override (section 2). |

No work contacts anyone outside this review. Messages, posts and emails about Relay Chief are the owner's to send.

## 8. Open questions for the owner

Each has options and a recommendation. Terminal support (Herdr and tmux) and the rule that risky actions need a typed yes are already decided for Careful (section 2), so they are not asked again. Q12 asks the typed-yes rule again for bypass. Q1, Q2, Q4, Q6, Q10, Q11, Q12, Q13, Q14 and Q15 block the Phase 1 build. Q12 to Q15 come from the permission choice and are not decided here. Q4 does because the marker on each voice line and the permission settings ship in Phase 1, and phone mode has to fit them. Q10 and Q11 do because the bootstrapping instructions, written first in Phase 1, name what a user installs. Q3 blocks the first release. Q5, Q7, Q8 and Q9 can wait until their phase.

**Q1. Which computers can the desktop-app link support at first?** The decision (item 13) says Mac and Linux. The setup guide and the config path in it are for macOS (`SETUP.md:29`, `SETUP.md:50`). I could not confirm, because no network use is allowed, that the Claude desktop app exists on Linux.
- A. Mac and Linux, same install. Risky if the desktop app has no Linux version.
- B. Mac only for the voice link in v1. Linux users can run the terminal side and use the typed path.
- C. Check Anthropic's pages first, then pick A or B.
Recommendation: C. It is a read-only check done before the Phase 1 build. If Linux has no desktop app, the answer is B.

**Q2. What should the voice warning say, and how do users acknowledge it?**
- A. One screen at install and a repeat in the guide.
- B. Also repeat it on first use of voice, in the spoken reply.
- C. Only in the guide.
Recommendation: A, with the draft text sent to you for approval (G4). C leaves a person who skips the guide uninformed.

**Q3. May Phases 1 and 2 be released publicly before Phase 3 exists?** Phase 1 needs the typed-first workaround for a new voice chat, and the owner has said users must not be told to do that (`REQUIREMENTS.md:8`).
- A. Release Phases 1 and 2 as a local-only version, with the workaround documented as a known limit of the Claude app. This breaks the owner's item 2 for those users.
- B. Keep Phases 1 and 2 unreleased, used only by the owner and a few testers, until Phase 3 removes the need.
- C. Release them to a small group of volunteers who accept the workaround, then release publicly with Phase 3.
Recommendation: B for the public release, with the build and tests going ahead now. It keeps to the owner's rule. The cost is that nothing is public until Phase 3 is approved and built. C is the fallback if he wants early feedback.

**Q4. How much may the phone do?** A request that arrives over the internet, from a stolen key or a hijacked tunnel, looks exactly like a request from the user. The "risky actions stay typed" rule lives in the chief's instructions ("Hard lines stay typed"; `SETUP.md:72`). It is a request to the model, not a lock. Claude Code permission settings apply to a whole session, not to one request. So "phone is read-only" cannot be enforced inside the same session the keyboard user works in, unless a custom check can tell where each request came from. That check would rely on a marker that a forged or damaged line could fake. An enforced read-only phone mode very likely needs its own separate, restricted session.
- A. Same powers as local voice. Simple, and a stolen key could direct everyday work.
- B. Phone is read-only, enforced by settings in the one chief session. Only works if a check can tell phone requests from keyboard ones, which is unverified. If it cannot, the whole session becomes read-only, keyboard included.
- C. Phone reaches a second, restricted chief session with read-only settings and its own folder. Anything that changes something is queued for a typed yes in the main session. Costs: a second session runs all the time and uses more of the user's plan allowance (A10); the installer and the guide gain steps a non-technical user must follow; and a queued change carries text an attacker wrote into the main session, so only the read-back and the typed yes stop it there. The read-back must show the queued action word for word.
Recommendation: C. It is the form most likely to be enforceable, if the threat model's section 8, item 4 confirms that the settings can deny the shell, deny connector tools that send, write or delete, and limit reads to the phone folder. None of that is verified yet. Choose B only if the Phase 3 check finds per-request enforcement works. Threat model section 7.2 recommends the same option.

**Q5. Should the installer ever install tunnel software for the user?**
- A. Yes, with a per-item yes.
- B. No. The guide shows the steps and the user does them.
- C. Offer it only in a later release.
Recommendation: B for the first release. It keeps the installer free of network installs, and G9 stays small.

**Q6. Which permission mode does the product's chief run in?** Claude Code can run in a mode where tool calls are approved automatically. In that mode an "ask first" setting may not stop anything, so a typed yes may not be required by the tool.
- A. Ask-first mode for everything. The typed yes is enforced by the tool, but every routine tool call waits for a keypress. While a question is open, the idle check (threat model T1.13) refuses further voice lines, so voice works only at the keyboard.
- B. Automatic mode. Fewer prompts, and the hard-action limit rests on instructions alone.
- C. The default mode, with an allow list for routine read-only tools and "ask" or "deny" rules for the hard actions other than push, delete and send, which ask by Claude Code's default, and for the settings, instructions and config files (threat model T1.15). That default holds only if no allow rule matches a push, a delete or a send (no `git` wildcard, no `rm`, no connector wildcard covering a send or delete tool). The typed yes stays for hard actions without stalling routine requests. For the chief, the allow list has one shell command: the reply script in its standard-input form (quoted heredoc delimiter, no redirection, no prefix), so the chief can still answer voice lines. If that rule cannot be made safe, the connector tool is the main route instead. Every other shell command is denied. It still depends on threat model section 8, items 4 and 10.
- D. Let the user pick during install, with a plain warning.
Owner decision: the installer offers the user the choice of Claude Code's own bypass mode, next to the narrow allow list of option C, as the one install choice, and the offer stays. The allow list is preselected. Bypass is never preselected, and nothing is written until the user picks. Relay Chief does not add bypass, and never turns it on silently or by default. For push, delete and send, Relay Chief adds no override and uses Claude Code's default approval behavior. With the allow list they ask by default. With bypass nothing asks, so they run without a prompt. What the default does under each choice is unverified (threat model section 8, item 16). Under Careful, option C's ask rules for the other hard actions are unchanged. What bypass writes is Q14.
Recommendation: C as the recommended install choice, offered next to bypass (owner decision above). It is the form most likely to work for voice. Which settings enforce what is unverified (threat model section 8).

**Q7. Which sign-in does Phase 3 plan around?** OAuth means someone has to run a sign-in service, which is real work for a local tool. A header key is simple and weaker.
- A. OAuth only.
- B. Header key only, with warnings.
- C. Both, OAuth recommended (your item 8).
Recommendation: C, as decided, but the Phase 3 plan starts with a read-only check of what the Claude connector supports. I could not check it. The plan should not promise OAuth until that is known.

**Q8. How is the installer delivered, given non-technical users?**
- A. A single pasted line that downloads and runs a script. Easiest, and the riskiest if the host or the page is tampered with.
- B. The pasted line downloads a released version, and the line itself carries the file's checksum, shown on the project page and the repository. The installer refuses a file that does not match.
- C. A downloadable file the user opens and reads first.
Recommendation: B. The checksum travels with the command and not with the download, so someone who swaps only the download is caught. It does not protect against a swapped command on a fake page, which is why G10 fixes one official location. Note for Phase 2: the checking tool is `shasum -a 256` on a Mac and `sha256sum` on most Linux systems, so the pasted line must handle both.

**Q9. Name and licensing.** `REQUIREMENTS.md:28` records a name conflict you accepted. Using "Claude" in a product name or description can raise trademark questions. Voice recordings and prompts go to Anthropic (`REQUIREMENTS.md:10`).
- A. Check the name and wording with counsel before any public step (G12). This costs money, so it is a spending decision for you.
- B. Publish and handle objections later.
Recommendation: A.

**Q10. Is Qwen an optional extra, with Opus and Sonnet as the default workers?** Qwen needs a local model server and hardware that can run a model. Most users will not have either.
- A. Opus and Sonnet are the default workers. Qwen is an optional extra, described in one short advanced chapter of the guide, with no installer support and no Qwen starter instructions beyond a note.
- B. Qwen is supported equally. The guide and the installer set up the worker, and the guide explains the model server.
- C. Leave Qwen out of the public product.
Recommendation: A. It keeps the default setup within reach of a non-technical user. B adds hardware checks and a model server to the installer, which would be a network install (G9). C is the fallback if the advanced chapter turns out to be a support burden.

**Q11. How do users get Foreman?** The Orcistrator runs Foreman, and the plan assumes users have it. I could not check, with no network use, where Foreman is distributed or on what terms.
- A. Foreman is already public under a license that works with MIT. The guide tells users to install it from its own official page, and the installer does not fetch it (G9).
- B. Relay Chief works without Foreman. The Orcistrator uses plain task notes, and Foreman is an optional extra. This drops your requirement that the Orcistrator runs Foreman, so the product becomes a different one from the one you asked for.
- C. Publish Foreman alongside Relay Chief, as its own repository with its own license check and its own approval (G12).
Recommendation: A if Foreman is public under a license compatible with MIT. You know whether it is. If not, choose between C and B: C keeps your requirement and adds a second public project, and B ships sooner and without it. The guide cannot name a prerequisite that users cannot get.

**Q12. Does the owner's rule for push, delete and send override `REQUIREMENTS.md` item 18 for users who chose bypass?** Item 18 says messages to real people, deletions, purchases and infrastructure changes wait for a typed yes, and that a spoken yes never approves one. Under bypass, a push, a delete or a send runs with no prompt, so a spoken request can carry one out.
- A. The owner's rule overrides item 18 for bypass users. The read-back stays as an instruction only, and item 18 reads "under Careful, a spoken yes never approves one".
- B. Item 18 keeps its wording everywhere, and the product says plainly that under bypass it is not enforced.
Recommendation (a reviewer's, not a decision): A.

**Q13. What does phone mode do under bypass?** Q4 option C and threat model 7.2 give the phone session settings that may not send, delete, spend or push. That is a Relay Chief override of what the owner's rule leaves to the default. Separately, the main session's typed yes for queued phone changes has no tool lock under bypass.
- A. Phone mode requires the Careful choice.
- B. The restricted phone session is an exception to the owner's rule and keeps its deny rules.
- C. Under bypass the phone rests on instructions alone, and the screen says so.
Recommendation (a reviewer's, not a decision): B for the phone session, with A applied to the main session. This blocks the Phase 1 build and has to be settled before G2.

**Q14. Under bypass, does the installer still write option C's ask rules for purchases and infrastructure changes, and the T1.15 deny rules on the settings, instructions and desktop config?** The owner's rule says nothing about what is written under bypass.
- A. Write them. Purchases and infrastructure changes would ask, and sends would not. Item 16 decides whether they apply under bypass at all.
- B. Do not write them. Bypass installs no Relay Chief rules.
No recommendation yet. The screen text depends on the answer. A leaves purchases asking while sends do not.

**Q15. How do workers act without prompts under Careful?** Workers must run routine work for a non-technical user without a question each time.
- A. Per-role allow lists sized to the job: read tools, edits inside the project folder, project build and test commands, git add and commit. Push, delete and send stay off the list. Cost: build and test commands run code from the repository unasked, which is close to bypass for workers. It also goes beyond option C's routine read-only tools, so the answer changes option C's text.
- B. A bypass choice for workers only, on the same screen. Cost: workers hold the most power, so this widens threat model T4.8.
- C. Workers ask as Claude Code does by default. Cost: every edit or command stalls in an unattended worker tab.
- D. Claude Code's acceptEdits mode plus a small command allow list. Cost: Relay Chief would be choosing a mode for the user, so the screen must show it.
Recommendation (a reviewer's, not a decision): A with D's edit rule folded in and shown on the screen, and no worker-only bypass in the first release.

## 9. What happens next

1. The owner reads this plan and the threat model, answers Q1, Q2, Q4, Q6, Q10 to Q15, and approves in writing (G1, G2). Or sends changes. Q3 can wait until Phase 1 is built.
2. An independent reviewer reads both documents against the source files before the owner signs.
3. Phase 1 starts. Nothing else does.
