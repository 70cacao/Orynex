# What Orynex may do, and what happens to your data

[Deutsch](../de/rechte-und-daten.md) · [Overview](../README.md)

## What Orynex may do

Everything is on one page: *What Orynex may do*. It says in everyday words what Orynex can do, whether it asks you first, and when it last did it.

At the top are four numbers. Click a number to see everything that belongs to it:

| Number | Examples |
| --- | --- |
| **Does it without asking** | opening programs and folders, changing the volume and Windows settings, searching the internet, setting a timer, creating new files in the folder *Documents\Orynex* |
| **Asks you first** | closing programs, renaming files or moving them to the recycle bin, sending mail, adding appointments, buying or sending something on a website |
| **Not available now** | what is off or still needs setting up, with the reason and the way there |
| **Part of Pro** | what needs a Pro licence |

On the left are the areas (This PC, Files and pictures, Mail …), and the search finds every word. Where there is a switch, it stands right beside the line. If Orynex read something private, the page shows only when. The list of every single tool is still there, under *More settings → Technical view*.

### Or ask in the chat: "What can you do?"

The answer comes from this page and not from the AI. It says what works, what asks you first and what is off right now. It needs no AI and no internet, and below it stands *Answered without AI* with a button to the page. On the phone and on a call it is shorter and names only what works from there.

Clear questions about one thing get the same kind of answer, for example *"Can Orynex send mails?"*. A sentence that sounds like an order (*"Can you open Spotify?"*) counts as an order. Everything else is answered by the AI as before, and that can be wrong.

### The level

A **level** sets seven switches at once; afterwards you can change each one. Whether Orynex asks first stays the same at every level.

| Level | what Orynex then does |
| --- | --- |
| **Low** | only read Windows notifications |
| **Medium** | also listen to you while you hold the push-to-talk key, know which program is in front (never what is in it), and learn from habits |
| **High** | also click and type in programs, send mails and take appointments from mails. It still asks before sending |

### The same at every level

- **Deleting, sending mail and buying always ask first.** The card shows exactly what will happen (for a mail, the whole text), and your yes holds for exactly that. No answer means no. One exception is yours to set: a rule may send mail to addresses on your list without you (see below).
- **A yes on the phone** only counts for a question that was read to you to the end on that call. When Orynex understands you [on this PC](hearing.md) and something goes out, a single word is not enough: *"yes, send it"*.
- **Going live or recording with OBS** asks every time, and only a click at this PC answers the question ([more](live.md)).
- **If Orynex read someone else's text before** (a mail, a web page, the screen), it always asks before clicking or typing in another program. Outside text could have slipped instructions to the AI.
- **The kill switch** (`Ctrl + Alt + Shift + Esc`, from away `/stop` in Telegram) stops everything that changes something at once. Answering questions goes on. If another program already uses this shortcut, Orynex says so and takes you to choosing another one.
- **Orynex never runs with administrator rights.** The few actions that need them go through the small helper service from the installation, and the kill switch stops those too.
- **No silent watching:** Orynex reads what is in a window only when you ask. The microphone is open only while you hold the push-to-talk key.
- **One exception, only for the glass:** while *Glass shows what is behind it* is on, Orynex keeps reading the area directly behind its own glass. The pictures stay on the graphics card, are never saved or sent, and the AI never sees them. Nothing is read over fullscreen games and while the PC is locked. On new installations this is on since 1.14, except on weaker PCs; the switch is in the first start and under *Settings → Appearance* ([more](economy.md)).
- **Your own terminal** is something Orynex cannot use ([more](terminal.md)). With [*Let me know*](terminal.md#let-me-know) only the page that draws it anyway checks whether something waits or is done. What it says does not leave your PC and goes to no AI.
- **In a [folder you share](folder.md)** Orynex only makes suggestions. What you tick and apply is changed, and nothing there is ever deleted.
- **[Services of others](connections.md) may only do what you tick.** Orynex asks every time for looking something up, too, until you switch that off for this service.

### Don't ask again for one hour

If you quit several programs or add several appointments to your calendar in a row, tick *Don't ask again for one hour* on the card. It exists for these two things only. While it lasts there is a small clock on the island, and there or under *What Orynex may do* one click takes it back.

It also ends when you lock the PC, hide everything, use the kill switch or close Orynex. After reading something from others, a mail or a web page, Orynex asks all the same. **Save first:** quitting a program loses what is not saved in it.

### Automations and tasks (when you are not looking)

Each rule under *Automations* says how far it may go without you, in five rings:

| Ring | may do without you |
| --- | --- |
| 0 · Read | weather, news, web search, system values |
| 1 · Read private | plus mail, calendar, files, notifications |
| 2 · Change locally | plus scenes that end nothing, media, opening apps and folders |
| 3 · Send out or end | plus mail to addresses on your list, ending programs |
| 4 · Irreversible | deleting, reading or controlling the screen — **never runs without you** |

Anything above a rule's ring waits 30 minutes for your yes on a card; after that it is no. A *task* (*As a task* in the chat) shows its plan and limits first and runs only after your yes. If the goal is too large for one go, the card says so ([more](tasks.md)).

### From away (Telegram, calls)

What comes from away goes through a **traffic light**: reading and harmless things run as at the PC; anything that goes out or ends something is checked by a second AI, which then asks you on the phone; the screen, terminals, commands and anything irreversible work only at the PC. Chats with Telegram bots are not end-to-end encrypted.

**Telegram off means off, also afterwards.** What you send while it is switched off is not carried out later either. Once it is on again, Orynex tells you on the phone how many messages came. Full Privacy counts like the switch. If only the PC was off, Orynex catches up on what it missed.

**Typing into a terminal only works at the PC.** From away no terminal can be read, opened or used. One exception is up to you: if Orynex quoted something from its own terminal in an answer at the PC, that stands in the conversation, and you see the conversation on your paired phone too.

### Undo

What Orynex creates in its own data (a rule, a tracker entry, a timer, a note, something it remembered) can be taken back under *Activity* for seven days, and so can files it saved, renamed or changed in a project or a shared folder ([more](undo.md)). A mail that was sent or a program that was closed cannot be brought back, which is why Orynex asks before that.

## What goes where

| What | where to |
| --- | --- |
| Your messages, the conversation, the context sent along | to your AI provider — with a local AI, nowhere |
| What Orynex reads from mail, calendar, screen, files | to your AI provider, when an answer needs it |
| Voice input and [dictation](dictation.md) (the recording) | to Groq for recognition, not stored. With [*On this PC*](hearing.md), nowhere |
| What you say to Orynex (the recognised text) | to your AI provider, like everything you type |
| Loading *On this PC* once | fetches two files from GitHub and Hugging Face, only after your click |
| What you dictate (the text) | into the program you are writing in, nowhere else |
| What lies on the [shelf](ring.md) | onto this PC, nowhere else |
| What you frame or circle with [*What is this?*](helpers.md) | to your AI provider, only when you press *Ask* or one of the three buttons beside it; the picture is not saved |
| What Orynex reads in a [shared folder](folder.md) | to your AI provider; the question before sharing names it. With a local AI, nowhere |
| What Orynex asks a [service of somebody else](connections.md) | to that service; what it answers, to your AI provider |
| Decisions, goal and notes of a [workbench](workbench.md) | to your AI provider, with every job there |
| Names and sizes of folders and programs, when a [task](tasks.md) is about your PC | to your AI provider, already for the plan |
| What stands in your own terminal | nowhere, unless you [point at it yourself](terminal.md#good-to-know) |
| What you share from the [memory](memory.md) | into the files on this PC or your clipboard, each line only after your yes |
| Text read aloud | nowhere (Windows voice, Piper), or to ElevenLabs if you choose it |
| What Orynex says to OBS | only to the OBS on this PC, never to another one |
| Which program is in front, if you have set up the [ring by program](ring.md) | nowhere, and it is not written down |
| Weather and lyrics, in the [widgets](widgets.md) too | the place to Open-Meteo, title and artist to LRCLIB; none of it under Full Privacy |
| Updates for your other programs | through winget, a program that comes with Windows, to the internet; under Full Privacy too, and then the card says so first |
| The picture behind the glass, while *Glass shows what is behind it* is on | onto the graphics card, nowhere else |
| Keys and passwords, the one from OBS too | into the Windows Credential Manager, nowhere else |
| Chats, memory, trackers, rules | onto this PC, nowhere else |

Orynex has **no telemetry** and no server of its own. Updates are looked for only when you press the button. Which connections went out since it started is listed under *Settings → Privacy*.

All of it together, with every service by name: [Privacy policy](privacy.md).

## Backup and deletion

**Where the data is:**

| Folder | contains |
| --- | --- |
| `%APPDATA%\com.ceruleancircle.copilot` | `orynex.db` (chats, memory, rules, trackers, contacts …), `prefs.json` (settings), `ordner` (suggestions for your folders with the old versions), the recording if you switched it on |
| `%LOCALAPPDATA%\com.ceruleancircle.copilot` | log files, voices, call data, understanding on this PC |
| Windows Credential Manager | API keys, app passwords, tokens (entries with `com.ceruleancircle.copilot` or `orynex-sip` in the name) |

The name `com.ceruleancircle.copilot` is a technical leftover from before Orynex was called Orynex; it stays so that an update loses nothing.

**Backup:** quit Orynex (right-click its icon in the taskbar's notification area → *Quit*), then copy the folder `%APPDATA%\com.ceruleancircle.copilot`. Keys are not part of it; you enter them again after a reinstall.

**Orynex makes a copy by itself** before a new version opens your data for the first time: chats, memory and settings, no keys, in the folder `sicherung` beside the database. At most two are kept, for 30 days at most. If you delete the chat history or what was remembered, the copies go with it. You find them under *Settings → Data*.

**An older Orynex does not open newer data.** It says so and offers the newer version or the copy from before.

**Deleting in the app:**

- *Settings → Data:* clear the chat history, delete what was remembered, delete learned habits, delete remembered commands, delete the recording.
- *Memory:* forget single entries, or *Forget everything*.
- *Account:* remove each key and each connection on its own.

**Removing everything:**

1. *Settings → Delete everything:* chats, memory, settings, voices and every key and password of Orynex go, then Orynex starts as on the first day. Before that you can back up the database and settings there as a ZIP, without keys.
2. If the program should go too: uninstall Orynex afterwards (see [Install](install.md#uninstalling)).
3. For Gmail, revoke the app password at `myaccount.google.com/apppasswords`; for Google Calendar and Telegram, revoke access there or delete the bot.
