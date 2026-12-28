# Talk without the internet

[Deutsch](../de/hoeren.md) · [Overview](../README.md)

Orynex can understand you entirely on your PC. You load 425 MB once, and after that talking and [dictation](dictation.md) work without a key, without the internet and with Full Privacy. **Your recording does not leave the PC then.**

## Load it

1. Open *Settings → Privacy* and go to *Where Orynex understands you*.
2. At *On this PC*, press *Load · 425 MB*.
3. Wait. At the end Orynex tries a sample, without your microphone, and says how long it took.

*Cancel* stops the loading. Next time *Go on loading* continues from there. If Full Privacy is on, switch it off for the moment of loading.

**What comes:** the program whisper.cpp from GitHub (MIT) and the model Parakeet v3 by NVIDIA (CC BY 4.0, converted by ggml-org) from Hugging Face. Orynex checks every file before it uses it. It loads nothing by itself.

## What stays where then

| | where to |
| --- | --- |
| **Your recording** | stays on this PC, also when something does not work |
| **What you dictate** | into the program you are writing in |
| **What you say to Orynex** | as text to your AI, like everything you type. With a cloud AI that means to your provider |
| **Voice messages from Telegram and calls** | reach you over other companies' servers. They are then understood on your PC |

If the text should stay on your PC as well, add an [AI on your PC](setup.md#without-a-key-a-small-ai-with-one-click). You also need one if Orynex should answer without the internet.

## Both there? You choose

| You choose | This happens |
| --- | --- |
| *On this PC* | No recording goes out. That holds from the click on, even if nothing is loaded yet. Until then Orynex does not understand you, and says so |
| *On the internet (Groq)* | The recording goes to Groq. If Groq cannot be reached, your limit is reached, there is no key or Full Privacy is on, your PC steps in, if you have loaded it |

## A yes on the phone

If you are on the phone with Orynex and it understands you on your PC, a yes needs a little more there. When something goes out, a mail for example, a single word is not enough: *"Please say: yes, send it."* So a cough or a mumble does not turn into a yes. For a no, one word is enough.

## Good to know

- **On a weak PC it takes longer.** The island then says that it is still at it.
- **While nobody speaks, nothing runs for it.**
- **Long recordings** are understood in pieces. If one is missing, Orynex says so. A voice message can be five minutes long at most.
- **Which language you speak** it finds out by itself here.

## When it does not start

| What you see | What helps |
| --- | --- |
| *"Microsoft's Visual C++ run-time is still missing on this PC for it"*, or it is too old | press *Get it from Microsoft*, install it, then *Load* again |
| *"Only … GB free …"* | free up space ([this is how](space.md)). 1 GB should stay free after that |
| *"Stopped at … MB"* | check the internet, then *Go on loading* |
| *"The file is not the one Orynex knows"* | load again. Orynex deleted the wrong file |
| *"Windows does not let the program start"* | Then the way over Groq is left: choose *On the internet* |
| *"This PC took too long for it"* | close other programs and try again, or choose *On the internet* |

*Try a sample* shows you at any time whether it works.

## Remove it

*Remove* frees the space again. Your choice stays: Orynex understands you again only when you load it anew or choose *On the internet*.
