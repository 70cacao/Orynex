# Go live or record, with OBS

[Deutsch](../de/live.md) · [Overview](../README.md)

Do you stream or record with OBS? Then Orynex clears itself away first, so that nothing of yours ends up in the picture, and OBS begins. When it is over, everything is back.

## Connect once

You need OBS 28 or newer, on this PC.

1. In OBS: *Tools → WebSocket Server Settings*. Tick *Enable WebSocket server*, then click *Show Connect Info*. There you find the password.
2. In Orynex: *Automations → Scenes*, further down at *Go live with OBS*, paste the password.
3. *Connect*. If OBS shows another port than 4455, enter that one too.

The password is kept in the Windows Credential Manager only. Orynex never asks for your stream key.

## Begin

Press *Go live* or *Record*, or say *"I'm going live"* or *"Start recording"*. Then a card comes, every time: *Really begin?* It names the scene and the profile that are set in OBS.

- **Only a click at this PC answers it.** Not the phone, not your voice, no rule, and never the AI by itself.
- **Without an answer it means no after a minute.** Nothing has happened in OBS then.
- **If you change something in OBS before your yes,** the scene or the profile, nothing begins. Just press again.

## What disappears, what stays

| Gone | Still to be seen |
| --- | --- |
| the island, the large window, widgets, mini windows, the ring, the figure and your terminals | the bar and your background |

Before OBS begins, Orynex checks whether everything is really gone. If one of its windows is still there, it does not begin and tells you.

**Messages from Orynex wait**, urgent ones too. A timer rings, its words wait. **Messages from other programs** can only be stopped by Windows: the menu on the card *Go live with OBS* has *Open "Do not disturb" in Windows* for that.

## Stop

- End the stream or the recording in OBS, as always.
- Or hold the talk key and say *"End the stream"* or *"Stop recording"*.
- Or open Orynex once more. At the top it then says *End the stream* or *End the recording*.

Orynex does not ask before ending. If a stream and a recording run at the same time, everything comes back only when both are over. If you had [hidden everything](helpers.md#hide-everything) yourself before, it stays hidden.

Changed your mind while OBS is still connecting? Ending works then, too. Orynex remembers it and ends the stream as soon as it runs.

## When something does not work

| What you see | What helps |
| --- | --- |
| *"OBS does not answer …"* | start OBS and check whether the WebSocket server is switched on there |
| *"The password is not right"* | copy it from OBS again and paste it once more. If everything was connected before, the menu of the card has *Change the connection* |
| *"OBS did not begin …"* | have a look in OBS: the stream key may be missing, or a window is waiting for you there. Orynex is back |
| *"OBS is live already …"* | Then Orynex changes nothing, nor anything on the screen |
| *"I cannot reach OBS, so everything stays hidden"* | The stream may still be running. Everything comes back as soon as OBS answers again or is closed. If you do not want to wait: open Orynex, *Show it anyway* |

If something is running in OBS already when Orynex starts, it starts hidden. You find the way back at the top when you open it once more.

## Good to know

- **Press in Orynex, not in OBS.** If you begin right in OBS, Orynex does not notice and does not clear itself away.
- **While your glass shows what is behind it,** the bar is missing from the recording as well ([why](economy.md#glass-that-shows-what-is-behind-it)).
- Orynex only talks to the OBS on this PC. It cannot switch scenes there, nor control the sound or the chat.
- From the phone you can neither begin nor end: from there you do not see what is on the screen.
- *Forget OBS* deletes the password. That works as soon as nothing runs in OBS any more.
