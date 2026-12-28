# What Orynex can do, and what is planned

[Deutsch](../de/faehigkeiten.md) · [Overview](../README.md) · [Plain text for other AIs](https://raw.githubusercontent.com/70cacao/Orynex/main/docs/en/capabilities.md)

*State: Orynex 1.2.0 of 11 November 2026, plus what is new in 1.18.0 and 1.20.0. What came in between is on the [help pages](../README.md). A Windows 11 desktop assistant, native (Rust, Tauri v2, React), free to use, with no account and no server of ours in between.*

**How to read the status:**

| Mark | Meaning |
|---|---|
| **In 1.0** | Released and tested; most of it in daily use by the developer |
| **In 1.0, tests only** | Released and tested, not yet seen on real services |
| **In 1.18**, **In 1.20** | New in this version |
| **Experimental** | Released, little real use, may change |
| **Coming next** | Being built or next in line, not released |
| **Idea** | Wanted one day, nothing started, no promise |

## New in 1.20

Everything here is free, unless it says that it needs a Pro licence.

| | Status |
|---|---|
| **[Work in a folder](folder.md):** share a folder and say what you want: sort, rename, change texts, add new files. You see every change first, tick what you want, and take it all back for seven days. Suggestions need a Pro licence | In 1.20 |
| **[Tasks look first](tasks.md)** and say before how many requests it usually takes, and afterwards how many it was. Needs a Pro licence | In 1.20 |
| **[Decisions for your workbench](workbench.md#decisions-say-it-once-and-it-holds):** say it once and it holds for every new job there. Needs a Pro licence | In 1.20 |
| **[Let me know](terminal.md#let-me-know):** your terminal speaks up when something waits, is done or rings, without saying what stands in it. Needs a Pro licence | In 1.20 |
| **[Sound only](browser.md):** hide the picture in Orynex' browser and keep listening | In 1.20 |
| **[Connections in one list](connections.md),** with a search in your own words. Services of others also ask before looking something up, until you switch that off | In 1.20 |
| **[Circle and ask](helpers.md#what-is-this):** *Explain*, *Translate* or *What does it cost?*, also from the ring | In 1.20 |
| **[Last 7 days](undo.md#last-7-days)** names your latest tasks | In 1.20 |
| **[The first five minutes](setup.md):** five short steps, with a free AI on your PC first, and three things that work at once without any AI | In 1.20 |
| **Help you can search,** and an error that leads to the place that fixes it | In 1.20 |
| **The time, the date and sums** at once, without an AI. *"Can you print?"* and questions like it get a clear answer, even when it is no | In 1.20 |

## New in 1.18

Everything here is free, unless it says that it needs a Pro licence.

| | Status |
|---|---|
| **[Modes](modes.md):** one press changes background, glass, widgets, quiet and music together, the next one puts everything back. *Work*, *Free time*, *Gaming* or your own | In 1.18 |
| **[Talk without the internet](hearing.md):** Orynex understands you on your PC. Load 425 MB once, then it works without a key and with Full Privacy. The recording stays on the PC then | In 1.18 |
| **[Go live or record](live.md)** with OBS on this PC: Orynex asks every time, clears itself away and comes back afterwards | In 1.18 |
| **[My game stutters](games.md#my-game-stutters):** measure for ten seconds and say what slows it down. Having programs closed needs a Pro licence | In 1.18 |
| **[Bar at the left or right](displays.md#the-bar-at-the-left-or-right),** large windows end beside it | In 1.18 |
| **[Four glasses to click](economy.md#four-glasses-to-click):** *Clear*, *Frosted*, *Dark*, *Calm*, and *Your own* | In 1.18 |
| **[Six moving backgrounds](backgrounds.md#moving-drawn-by-orynex),** drawn by Orynex, without a video | In 1.18 |
| **[Ring by program](ring.md#buttons-of-its-own-for-each-program):** buttons of its own in the browser, the editor and in folders | In 1.18 |

## What it thinks with

| | Status |
|---|---|
| Your own key: Groq, xAI, OpenRouter | In 1.0 |
| OpenAI (same connection as Groq and xAI) | In 1.0 |
| Anthropic, Google Gemini (connections of their own) | In 1.0, tests only |
| Cloudflare Workers AI | In 1.0, tests only |
| A local model through Ollama: no key, nothing leaves the PC | In 1.0 |
| llama.cpp, LM Studio | Experimental |
| Moving to your next provider at a limit | In 1.0 |
| Full Privacy: no cloud at all | In 1.0 |

## What it does on your PC

Over sixty tools. What changes something asks first or can be undone, and everything that ran is listed.

| Area | What | Status |
|---|---|---|
| Programs | Start, bring to the front, close, open folders | In 1.0 |
| Files | Read folders and text files, with a block list for secrets | In 1.0 |
| Writing files | PDF, Word, PowerPoint, Markdown, text, CSV, JSON, HTML. Never overwrites | In 1.0 (PowerPoint looks plain) |
| Web | Search, read a page without a browser, open a page, news and RSS, weather | In 1.0 |
| Mail | Read, write with a card before each send (Outlook.com and Hotmail do not work) | In 1.0 |
| Calendar | Read through a link, add or change with your Google project | In 1.0 |
| Screen | Read it, click and type, only on your request | In 1.0 |
| Pictures | Free photos from Wikimedia Commons with their credit, new pictures with your Cloudflare key, on slides, as a wallpaper with a way back | In 1.0.4 |
| Lock, sleep, shut down, a screenshot to your Telegram | On your word; shutting down asks first | In 1.0.4 |
| Music and sound | Spotify plays what you asked for, media keys, volume | In 1.0 (a Spotify update can break it) |
| System | State of the PC, power plan, settings, clipboard, a checkup | In 1.0 |
| Windows notifications | Read them, answer in a messenger | In 1.0 |
| GitHub | Issues, pull requests, CI, read only | In 1.0 |
| [Connections](connections.md) | More than 50 services of others, plus servers (MCP) and APIs (OpenAPI) of your own, each capability approved by you | Experimental |
| Restart a service, set a process priority | Through a small helper with admin rights, needs a Pro licence | In 1.0 |

## Bigger jobs, without you

| | Status |
|---|---|
| **Tasks:** you approve goal and plan, Orynex works in the background, checks the result and gives you a report, with copy, PDF and send buttons. Needs a Pro licence | In 1.0 |
| **Rules:** by time, when a program starts, on new mail and more, each with a limit on how far it may go alone. Three rules and watchers together are free, more need a Pro licence | In 1.0 |
| **Watchers:** prices, availability, news | In 1.0, tests only |
| **Scenes:** set up your desktop with one sentence | In 1.0 |
| **Flows:** several steps planned at once, across programs. Needs a Pro licence | Experimental (the model does not always pick them) |
| Offers habits you repeat as a rule, and prepares a morning report | In 1.0 |
| **Agents:** general rules, agents with rules of their own bound to folders. Orynex picks who works, at the desk, on Telegram and on a call. Files sent over Telegram go into the agent's folder. Needs a Pro licence | In 1.0.1 |
| **Workbenches:** several jobs at once, worked through one after the other, pausing at limits. Finished mails wait for your yes. Needs a Pro licence | In 1.0.4 |
| **Recipes:** a rule puts your own text blocks on a workbench; saving approves exactly that text. Needs a Pro licence | In 1.0.4 |
| **Workshop:** Orynex writes code and runs it in a cage that sees only its own folder. Internet only if you allow it, installs always ask. Needs a Pro licence | In 1.0.4 |
| **From your phone:** chat, tasks, agents, workbench and quick commands on phone, tablet or another PC in your home network. Login only by a QR code that changes every minute, plus a yes at the PC; seven days at most. Needs a Pro licence | In 1.1 |
| **The companion talks:** a line on a click, a chat field on a double click, remarks when a game starts or you are back, aloud if you like; lines from the AI only if you switch them on | In 1.1 |
| **About you:** confirm or correct what Orynex learned; confirmed facts count as facts, and the companion asks now and then | In 1.1 |
| **Focus:** *Make me more productive* starts a scene with a timer, quiet music, Orynex quiet and a card per distracting program; scenes can start by sentences | In 1.1.1 |
| **The island:** the four stages as a glass island at the top centre, frosted or tinted, moments by themselves, pinned tiles, a strip over games, everything adjustable; the orb stays selectable | In 1.2 |

## Reaching it from away

| | Status |
|---|---|
| Telegram: text and voice messages, cards with yes and no, sends you messages and files | In 1.0 (a file sent by mail has not been used for real) |
| Calls: Orynex calls you and you call it, through the Linphone app and two free accounts, also with a locked PC | In 1.0 |
| It tells you on its own when something matters, with quiet hours and a daily limit | In 1.0 |

Your PC has to be on and awake. Orynex has no server.

## Memory and you

| | Status |
|---|---|
| Remembers what you tell it and what it learns from mail, shows everything, forgets on request | In 1.0 |
| Cleans up duplicates, keeps addresses and phone numbers from mail out of your requests | In 1.0 |
| Personality: presets, sliders, or your own words | In 1.0 |
| Trackers: food, water, sleep, training, habits, all on the PC | In 1.0 |
| Companion on the desktop, with a wardrobe | In 1.0 |
| German and English, hold-to-talk, voices that run on your PC | In 1.0 (understanding you on your PC: in 1.18) |

## Safety

| | Status |
|---|---|
| Keys only in the Windows Credential Manager | In 1.0 |
| Five risk rings and cards before anything serious | In 1.0 |
| Kill switch on a shortcut and by `/stop` | In 1.0 |
| Activity page with undo for what Orynex created | In 1.0 |
| A dialog to end Orynex if its window freezes | In 1.0 |
| Delete everything, keys included | In 1.0 (tried on a test profile) |
| Local log and a bug report you send yourself. No telemetry | In 1.0 |

## Known limits

Not code-signed, so Windows warns on the first start. Updating needs an administrator password. More: [limits](limits.md).

## Coming next

In this order. Nothing here is released yet, and the order can change.

1. **Workbench.** Drop all your work in, and Orynex works through it.
2. **Your own workbenches.** Connect any MCP server and build your own bench; Orynex sees what fits together and suggests how to use it.
3. **Orynex learns your world.** It asks a good question now and then, picks the right moment, tells fact from guess. You can see, correct and delete all of it.
4. **Orynex Anywhere.** Your own website, hosted by your PC: a full, customisable interface for every feature, working on every device like an app, with accounts and permissions for other people. Together with it, the camera in a call: *"what is this?"*.
5. **Linux and Tails.** The local features on Linux, and a whole assistant on a Tails stick, installed with one command.

## Ideas, no promise

A companion that reacts to what you do and acts when you ask. Smart home. A car, read only. A watch.

*What you ask for and follow is free: chat, every provider, voice, Telegram, calls, single files, connections. What works through several steps on its own needs a Pro licence: tasks, agents, flows, more than three rules and watchers, skins. Nothing you made is lost when a licence ends. You can [request a Pro licence for a limited time](https://github.com/70cacao/Orynex/issues/new?title=Pro%20licence%20request) and enter it on the Account page.*
