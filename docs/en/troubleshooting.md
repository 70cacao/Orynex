# When something does not work

[Deutsch](../de/fehlerbehebung.md) · [Overview](../README.md)

Start with *Overview → Self-check*. It shows for the AI, storage, web search, kill switch, helper service and sensors whether they run, and since 1.14 how much memory Orynex uses. **Grey means "not set up", not "broken".**

## Orynex does not answer

Below an error there is often a button that takes you straight there: *Look at the provider*, *Look at the AI*, *Use a second AI* or *What helps?*.

| What you see | What is behind it | What helps |
| --- | --- | --- |
| *"I still need something to think with"* | no key and no local model | choose one of the ways below it; more: [Set up](setup.md) |
| *"Full Privacy is on. For that I need an AI on your PC"* | a key does not help here | press *Download the AI* below it, or switch Full Privacy off |
| *"Your AI is downloading, 62 %"* | the download is still running | wait; you can carry on meanwhile |
| *"No internet right now"* | Windows sees no network | your question is back in the field; below it stands what works without the internet ([more](setup.md#without-the-internet)) |
| *"The provider could not be reached"* | the provider has a problem, or the connection was gone for a moment | try again |
| *"No internet, so I could not check the key"* | the key is not stored yet | press *Connect* again once you have internet |
| *"The provider's limit is reached"* | the free tier is used up for now | wait a little, or add a second provider under *Account* and switch on *Switch at the limit* |
| *"The provider rejected the API key"* | key wrong, expired or revoked | create a new key with the provider, replace it under *Account* |
| *"That does not look like a key"* | something else was copied, or only a part | copy the whole code from the provider again; one from Groq begins with `gsk_` |
| *"The local AI does not answer at …"* | Ollama is not running | start Ollama, then *Account → Search again* |
| *"Answer cut off"* | the connection to the provider broke mid-text | ask again; the part that already came stays |
| *"Full Privacy is on — cloud AI is blocked"* | Full Privacy allows only a local AI | pick a local model or switch Full Privacy off |

## The AI on your PC does not download or start

| What you see | What helps |
| --- | --- |
| *"The download broke off"* | check the internet, then *Continue download*. What is already there is kept |
| *"Not enough space"* | make room and click again. Orynex leaves some reserve for Windows |
| *"This PC has too little memory for an AI of its own"* | take the stronger AI from the internet, with a free key: [Set up](setup.md). With Full Privacy on, that only works once you switch it off |
| *"The Windows App Installer is missing on this PC"* | get *App Installer* from the Microsoft Store and click again |
| *"The file arrived damaged"* | download it again. If your virus scanner deletes it at once, that will not help; the AI from the internet is the way then |
| *"The AI is downloaded but does not start"* | restart the PC and try again |
| *"No internet right now. We get the AI later"* | press again later. *Try anyway* works too, because Windows is sometimes wrong |

## The setup is gone

If you closed it with ×, you find it under *Help*, at the very bottom: *Start the introduction*. As long as no AI is set up, the island says *Set up* as well.

## A feature is missing or greyed out

- **Its add-on is off.** Switch it on under *Add-ons*. What is off does not run at all and is not offered to the AI. Since 1.13 that holds for all of Spotify: while it is off, Orynex starts no music there either.
- **It needs setting up**, e.g. mail, calendar or web search. *What Orynex may do → Not available now* gives the reason and the way to set it up.
- **Full Privacy is on.** Then web search, weather, news, mail, calendar and GitHub are off. So is voice input, unless you have loaded [understanding on this PC](hearing.md).

## Voice and microphone

- *"Voice input is off"*: switch it on under *Settings → Privacy*.
- *"Access to the microphone was denied"*: two places ask separately, the switch in Orynex and Windows itself. Under *Windows Settings → Privacy & security → Microphone*, allow access for desktop apps.
- *"Understanding on this PC is not loaded yet"*: you chose *On this PC*. Load it there, or choose *On the internet*. If it does not load or start: [Talk without the internet](hearing.md#when-it-does-not-start).
- Many laptops have no `Pause` key. Enter another one under *Settings → Behaviour → Push-to-talk key*.

## Shortcuts do nothing

If another program already uses a combination, the previous one stays active and Orynex says so. Pick another under *Settings → Behaviour*. For the kill switch the notice is at the top of the page: *Choose another shortcut* takes you straight to the right field, *Close* puts it away.

**Up to 0.13:** if you opened Orynex by clicking the bar, recording a shortcut under *Behaviour* did nothing — the keys went to the program behind it. Fixed in 0.14; in 0.13 open Orynex with its shortcut instead.

## A widget shows nothing

Usually the place or the calendar is missing, or Full Privacy is on. The widget itself says what is missing: [Widgets](widgets.md#when-something-is-missing). If a widget is gone completely, a [mode](modes.md) may be on that hides it.

## Orynex sits on the wrong display

*Settings → Appearance → Orynex lives on*: [Two displays](displays.md).

## Orynex does not start with Windows

*Settings → Behaviour → Start with Windows.* If the switch is locked, Orynex is switched off in Windows: *Windows settings → Apps → Startup*. More: [Set up](setup.md#start-with-windows).

## Orynex stutters or slows the PC down

*Settings → Appearance → Economy*: [what that changes](economy.md).

## A game stutters

Say *"my game stutters"* in the game, or press *Why does it stutter?* under *Settings → Game stutters*: [what Orynex measures then](games.md#my-game-stutters).

## The moving background stands still

Often it does so on purpose, on battery or with *Economy* for example. The reason stands below the tiles: [Backgrounds](backgrounds.md#moving-drawn-by-orynex).

## OBS does not answer, or everything stays hidden

[Go live: when something does not work](live.md#when-something-does-not-work).

## The glass no longer shows what is behind it

Below the switch in *Settings → Appearance* it says why: a program fills the whole screen, Windows saves energy, or it is not possible on this PC right now ([more](economy.md)). On a second display, mini windows always have frosted glass.

## "Not enough memory to look through them"

The self-check says this at *Notes and documents* when an AI runs on your PC and hardly any memory is free. Orynex then answers without your notes. Close a program and it works again.

## A task is only "partly" done

*Tasks* says what is missing and why: [Tasks, from the plan to the report](tasks.md#partly-done).

## A suggestion for a folder cannot be applied

Orynex tells you the reason and has touched nothing then. Mostly a file was changed since or is open right now: close it, or ask again. *"The folder is not where it was right now"* often means that a stick or a drive is missing ([more](folder.md)).

## Put everything back does not bring back everything

Orynex names the files that stayed. You have changed them yourself since then, they are open right now, or a later suggestion comes first: [Put everything back](folder.md#put-everything-back).

## A connected service does not answer

On the *Connections* page its row says what is missing or did not work last time. If the key or the sign-in is missing, *Continue* takes you there. What you have allowed stays ([more](connections.md)).

## The terminal does not let you know

Is *Let me know* switched on in the bar above the terminal? Then the command may have been shorter than a minute, you were looking just then, or it is your quiet hours ([more](terminal.md#let-me-know)).

## A message from Orynex is gone

What is still open stands in the list on the island, the latest messages under *Settings → Speaking up on its own*: [Messages on the island](messages.md).

## Orynex does not see the notifications of other apps

Reading them must be switched on under *Settings → Privacy*, and Windows asks once more for permission itself the first time.

## Updates

| Message | means |
| --- | --- |
| *"GitHub delivered no update information right now"* | a problem on GitHub's side; try again later |
| *"GitHub cannot be reached"* / *"The update download broke off"* | check the internet connection, try again |
| *"The update carries no valid signature"* | Orynex deliberately does not install it; please report it ([Security](../../SECURITY.md)) |
| Windows asks for an admin password | normal: Orynex lives in `Program Files` ([why](install.md#3--the-installer)) |

## Calls do not come through

The *Call* page shows the status at the top. If it says *"not signed in since …"*, Orynex lost its connection to the call server (often after a Wi-Fi change) and signs in again by itself. If it says *"signing in … are account and password right?"* for more than half a minute, the sign-in is wrong.

## "The display had crashed. I restarted myself."

The part of Windows that draws Orynex crashed, mostly because memory had run out. Orynex started itself again; chats, settings and notes are there. Only what stood in the field at that moment may be gone, and then Orynex says so. If it happens twice within an hour, a window asks whether Orynex should end. *No* means: keep trying. It is best to close a few programs.

## Orynex does not react at all

1. Right-click the Orynex icon in the taskbar's notification area (often hidden under `^`) → *Quit*. From 0.14 *Quit* is also at the bottom of the sidebar.
2. If that does not help: Task Manager → *Orynex* → *End task*.
3. Start Orynex again.

## Reporting a bug

From version 0.14, *Log → Create error report* puts a file into your Downloads folder: the logs of the last three days (keys and secrets blacked out), the self-check and the version — **without** chats, settings or keys. Nothing is sent automatically.

Report bugs under [Issues](https://github.com/70cacao/Orynex/issues). Security problems please **not** in public: see [SECURITY.md](../../SECURITY.md).
