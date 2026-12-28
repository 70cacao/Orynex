# Messages on the island

[Deutsch](../de/meldungen.md) · [Overview](../README.md)

When Orynex tells you something by itself, it says it on the island: one sentence, the button you need now, and a ×. The message waits there until you have dealt with it.

## How it works

1. The small island opens for 6 to 12 seconds. As long as your mouse is on it, it stays open.
2. Press the button, or × for *done*.
3. Missed it? A small golden dot on the island says that something is still open. Open the island fully and click *"2 open"* at the top. Up to five messages stand there.

In the list the keys work too: arrow keys choose, `Enter` presses the first button, `Delete` marks as done, `Esc` closes only the list.

## Which buttons there are

| Message | Buttons |
| --- | --- |
| Task done | *View* |
| Task not reached or interrupted | *Try again* (Orynex makes a new plan and asks you first), *View* |
| A watcher found something | *Open page*, *Watcher* |
| A drive is almost full | *See storage*, with Pro also *Clean up* |
| WiFi is gone | *See network* |
| Appointment | *Again in 10 minutes* |
| Important mail | *To the chat* |
| Timer is up | *+5 minutes* |
| A terminal waits, is done or calls you | *To the terminal* |
| Orynex was ended while it was changing something in a [folder](folder.md) or putting it back | *View* |

*Clean up* takes only what is harmless: temporary files, crash reports and thumbnails. Whatever Orynex asks about elsewhere, it asks about here too.

## How long a message stays

A timer half an hour, an appointment one hour, most other things a day at most. When something new comes about the same matter, it takes the place of the old message.

## Messages about a terminal

They only say *that* something waits, is done or calls, never what stands there. For your own terminal you switch them on with [*Let me know*](terminal.md#let-me-know).

- **They go by themselves** as soon as you were at the terminal again or the program goes on alone.
- **In your quiet hours** none comes. If something still waits afterwards, Orynex tells you then.
- **On your phone** they come only with *On my phone too*, for your terminals and for Orynex' own.

## When Orynex keeps quiet

- **While it listens or thinks,** the message waits until that is over.
- **In a game** you only see one word in the strip. Windows tells you what is urgent as well. Afterwards the island shows what came.
- **In a [mode](modes.md) with quiet,** what is not urgent waits. Urgent things and timers still come.
- **While you are [live](live.md) with OBS** or have [hidden everything](helpers.md#hide-everything), urgent messages wait as well. A timer rings, its words wait.
- **Quiet hours,** and what Orynex speaks up about at all, are under *Settings → Speaking up on its own*.

## Settings

| You want | There |
| --- | --- |
| Windows to always or never say the same thing again | *Settings → Speaking up on its own → Windows notification as well*. It starts as *only when urgent*. With the island off, or over a fullscreen game, the Windows notification always comes |
| no messages on the island at all | *Settings → Design: island → Messages on the island*. Then Windows tells you as before |
| Orynex to stop with ideas of its own | *Stop telling me* in the list. To switch it on again: *Speaking up on its own* |

## Good to know

- Orynex announces an appointment **once**, 45 minutes before it at the earliest. If you want to hear it again, press *Again in 10 minutes*.
- A message does not notice by itself that it is settled, for example a low battery after you plugged in the charger. Press × then. Only those about a terminal go by themselves.
- What a button does is fixed. It never depends on the words of the message, so a mail from somebody else cannot turn a button to its own ends.
