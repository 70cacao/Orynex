# Known limits

[Deutsch](../de/grenzen.md) · [Overview](../README.md)

What Orynex 1.20 deliberately cannot do yet, or where there is a risk we know and accept. Better here than as a surprise.

| Limit | Why |
| --- | --- |
| The installer is not signed; Windows SmartScreen warns on the first start ([what to do](install.md#2--the-windows-warning-windows-protected-your-pc)). The checksums are on the release page next to each file; the updates themselves are signed. | a certificate costs money every year; Orynex is a private project |
| Installing and every update need an admin password. | Orynex lives in `Program Files` so that no program can change it; the helper for admin actions relies on that |
| Anthropic and Google Gemini are checked with automated tests only, not with a real key. OpenAI and xAI use the same path as Groq. | no key to test with |
| NVIDIA no longer accepts a new key. | NVIDIA's terms allow the free access for development only |
| From away (Telegram, calls), Orynex works only while your PC is on and Orynex is running. | Orynex has no server; everything runs on your PC |
| Calls go through the Linphone app and two free accounts, not through an app of its own or a phone number. | no cost, no server |
| Undo covers what Orynex creates in its own data (a rule, a tracker entry, a timer, a note, something it remembered) and files it saved, renamed or changed in a project or a shared folder, for seven days. A mail that was sent or a program that was closed it cannot bring back. | a way back that does not hold for sure would be a false promise |
| Orynex reads PDFs only in a [folder you share](folder.md). It recognises the text from a picture of the page, and a digit can be wrong. | invoices hold an address and an account number, and that goes to your AI provider. Have a quick look at amounts |
| A suggestion for a folder has at most 200 files, and there is one only in the chat, not in tasks, rules and calls. Folders on another device in the network do not work yet. | somebody has to look at a suggestion, and nobody reads a longer list |
| *Stop* ends the wait for the AI at once; a tool that is already running finishes. | a half-run tool would be worse |
| Tasks run only while Orynex runs. After a restart, a running task shows as *interrupted* and is not resumed; a step that changed something and has no recorded end is *unclear* and is never repeated by itself. | nothing should happen twice by accident |
| Big tasks on a free plan take time. They wait until the provider answers again. | the provider limits how much is free |
| With two displays, Orynex lives on one. There is no second bar or island, and in Windows hiding the taskbar automatically applies to all displays ([more](displays.md)). | one home that is right instead of two halves |
| 1.14 has not been tried yet on two real displays and on a weaker PC (8 GB, no graphics card). The sizes from 100 to 200 % are worked out. | there was only one display and one strong PC to test with |
| If a borderless game runs where Orynex lives and you click on your other display, the bar and the island come back over the game. | Orynex only looks at the program in front |
| While the glass shows what is behind it, the bar, the island and the mini windows are missing from screenshots and shared screens. | otherwise the glass would see itself; the switch is under *Settings → Appearance* |
| With large goals Orynex only notices a number in digits in front of a thing. Without the tick, and always from away, it looks for 15 first ([more](tasks.md)). | in doubt a task should not get smaller by mistake |
| *Yes, until the network is back* is for the chat only, not for tasks, watchers and rules. | those go on asking the provider in your settings |
| *"Clean up my PC"*: Orynex knows that it is about your PC by words like *my PC*, *my storage* or *my downloads*. Without them the [task](tasks.md) does not look first. | what Orynex reads then goes to your AI provider; in doubt it rather reads nothing |
| Widgets have not been tried yet on two screens, during a real game, and with real data (weather, calendar, a song that is playing). With *Automatic*, a single-color Windows background always gets white letters with a shadow. | as above: only one display to test with |
| With bar, island and glass, Orynex takes about 410 MB of memory (measured with 1.11; 1.14 at rest, without bar and glass: 305 MB), and five widgets about 50 to 75 MB more. After a question its memory needs about 550 MB on top, for ten minutes. Version 1.10.0 once grew to several GB after almost a day; restarting Orynex frees the memory. | the goal is 300 MB; the cause of the growth is very likely fixed since 1.12, but nobody has measured a whole day yet |
| [Modes](modes.md) cannot be put on the ring yet. They hide widgets but bring none of their own, and what their steps started stays open. | closing a program by itself could cost you your work |
| When you [go live](live.md), Orynex stops only its own messages, not those of other programs. | only Windows can do that, with *Do not disturb* |
| Orynex goes live only with OBS on the same PC, from OBS 28 on. If you begin right in OBS, Orynex does not notice. | that way the password and the line to OBS stay on this PC, and Orynex does not look by itself |
| Voice messages from Telegram and calls come to your PC over other companies' servers, also when Orynex then [understands them here](hearing.md). | that is how Telegram and the calls work |
| When your PC understands you, it cuts long recordings in the pauses. If you speak for long without a breath, a word can be wrong at such a place. | in one go, long recordings would take it much longer |
| *"My game stutters"* measures only games that fill the whole screen, and does not see single short hitches ([more](games.md#my-game-stutters)). | it measures ten seconds on average |
| The [ring by program](ring.md) knows nine fixed shortcuts for certain browsers, editors and folders. There are no shortcuts of your own. | the same key does something quite different in another program |
| You cannot sign in to Google in Orynex' browser. A button opens the page in your normal browser. | Google does not allow signing in inside built-in browsers |
| Local models are slower and less accurate than large cloud models. Without a graphics card, the first request that needs a tool takes about one and a half to three minutes. | the time is worked out from the measured reading speed of a laptop |
| Orynex announces an appointment once, 45 minutes before it at the earliest, and not again shortly before. *Again in 10 minutes* brings the message back ([more](messages.md)). | every message comes only once, so that it does not get on your nerves |
| A message on the island does not notice by itself that it is settled, for example a low battery after you plugged in the charger. × clears it, otherwise it goes after a day at the latest. Only messages about a terminal go by themselves. | Orynex only says what is new and does not keep checking whether the old is still true |
| [*Let me know*](terminal.md#let-me-know) rather says one thing too few. *Finished* does not mean *worked*. | Orynex only sees that something has ended, not how |
| [*Sound only*](browser.md) saves work for the graphics card, not data. | what is loaded the page decides |
| *"What can you do?"* and clear questions about one ability are answered from Orynex' own list. Any other wording is answered by the AI, and that can make something up. | better once too seldom than to take an order for a question |
| In the English app a few things are still German: the start page in the phone's browser and notes about your mails. | these texts are not translated yet |
| On a call Orynex speaks with the voice of the app's language. If you speak another language, the answer is read out with the wrong accent. | one voice is chosen per app language |
| [Connections](connections.md) to services of others are experimental, also a server or an API of your own. | the permissions are checked (no connection silently widens what Orynex may do), but they have seen little use with real accounts |
| Google Drive, Slack, Microsoft Teams and WhatsApp cannot be connected. | they ask for a paid review or for being registered as an app of its own, or there is no access at all |
| Uninstalling leaves data and keys behind on purpose; *Settings → Delete everything* removes them together ([more](permissions-and-data.md#backup-and-deletion)). | so a reinstall finds your history |
| Mail: Outlook.com and Hotmail accounts do not work. | Microsoft switched off password sign-in |
| What a cloud AI does with your messages is governed by your provider's terms. With a local AI and Full Privacy nothing goes out. | Orynex has no server of its own and sees none of it |
