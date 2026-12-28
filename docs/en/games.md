# Start games, find out why they stutter, place windows

[Deutsch](../de/spiele.md) · [Overview](../README.md)

## Start a game

Say "Start Valorant", or just "start cs2". Orynex knows the games installed through Steam, Epic Games and Riot. It opens the game and looks for nearly half a minute whether it really comes up. Then it says what is there:

- **The game is running.** If a window of Steam or the Riot Client opened for it, that closes again. One you opened yourself stays open, and so does Epic's: its X can end the whole program.
- **It is opening.** The window is there, but still loading. Then everything stays open.
- **The client is open, the game is not yet.** Maybe an update is loading, or you have to press *Play*. Orynex shows you the button if you like.
- **Nothing happened.** It says that, too.

If the game is running already, Orynex brings it to the front. If two games fit the name, it asks. It never touches anything inside a game, and it ends no program when it starts one: at most it clicks the X of the window that opened for your game.

## My game stutters

Hold the talk key in the game and say *"my game stutters"*. Or press *Why does it stutter?* under *Settings → Game stutters* and go back to the game. Orynex measures for ten seconds, and you just keep playing. After that it says in Orynex what slows the game down:

- **other programs,** by name, on the processor or on the graphics card,
- **too little free memory,** and who takes the most of it,
- **the battery:** Windows slows down then, so plug the PC in,
- **a graphics card** that is too hot, or fully used by the game,
- **Orynex itself.** It says that too, and how to quit it.

If nothing on the PC slows it down, it says so as well. Then it is rather the game or the connection.

**Closing (Pro):** below the answer the programs stand with a tick. What helps while gaming, Discord for example, is not ticked. After your yes Orynex asks each one to close. One that asks about saving stays open. After that Orynex measures once more and says honestly whether it helped. Measuring is free, and you can always close the programs yourself.

**Good to know:** Orynex measures only when you ask, and changes nothing about the game. It reads what Task Manager shows as well. The game has to fill the whole screen. Single short hitches do not show in a measurement like this. Orynex counts frames per second only with its helper service, and not in every game.

**Everything for gaming with one press:** the [mode *Gaming*](modes.md) hides the widgets and takes simple glass, which spares the graphics card.

## Place windows

Say "Chrome on the left, Discord on the right". Halves, corners, thirds, *full*, *in the middle* and *on the other display* all work, for up to four programs at once. "As before" puts them back.

This is about programs, not pages in a browser: if Discord is closed, Orynex says so, even if Discord is open in a browser tab.

A full-screen game or film stays where it is, and so does a program running as administrator. Orynex tells you then. While something covers the whole screen in front, Orynex places the other windows behind it and brings nothing forward.
