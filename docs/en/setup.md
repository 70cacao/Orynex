# Set up: what Orynex thinks with

[Deutsch](../de/einrichten.md) · [Overview](../README.md)

Orynex itself is free and has no server of its own. The answers are written by a language model, and that comes from you: **either an API key from a provider (cloud) or a model on your PC (local).** Both are set under *Account*.

## The first start

When you start Orynex for the very first time, the big window opens once by itself and leads you through five steps. You can skip each of them.

1. **Hi, I am Orynex.** What is new on your screen: the island, the bar and the little figure. You switch bar and figure off here, and then the Windows taskbar is back, too. Below stands the switch for the [glass that shows what is behind it](economy.md), or on a weaker PC the reason why Orynex draws economically.
2. **What should I think with?** First the free AI on your PC, below it the stronger one from the internet. If your PC cannot manage its own, it says so. Nothing is downloaded before you press.
3. **What may I do?** Three levels, and none is chosen for you. Below stands what holds without a choice and what the AI learns with every question. You can change every switch later: [What Orynex may do](permissions-and-data.md).
4. **Try me out.** Three things to press: check the PC, a timer, a question. They work without an AI and without the internet, too.
5. **That is all.** How to get Orynex, put it away and quit it, and whether it starts with Windows. You connect mail, calendar and phone when you need them.

You can stop in between, Orynex goes on from there. To begin again: *Help*, at the very bottom, *Start the introduction*.

If you had Orynex before 1.20, nothing opens by itself after the update.

**Asked something before anything is set up?** Then the ways stand right below it, and your question is back in the field.

## Start with Windows

*Settings → Behaviour → Start with Windows.* The switch is for your own Windows account, and an update leaves it as it is.

- **If it is locked,** you switched Orynex off in Windows itself. It can only be switched back on there: *Windows settings → Apps → Startup*.
- **If somebody else installed Orynex with their admin password,** the switch is off for you. One click switches Orynex on for your account.

## With a free key: the quickest way to a large AI

In the first setup this way is called *A stronger AI from the internet*. A key is a free access code. Under *Account → AI provider (cloud)* the steps stand above the field:

1. *Open Groq in the browser* and sign in. It costs nothing.
2. Click *Create API Key* there and copy the long code. It starts with `gsk_`.
3. Paste it in Orynex and press **Connect**.

Orynex recognises the provider from the key itself and picks the model. The key is checked once with the provider and then kept in the **Windows Credential Manager** — never in a file, never in the log. Orynex sends it only to that provider.

**What goes out:** with a cloud AI, your messages, the conversation and the context Orynex sends along go to the provider. Part of that context, with every question, is which program is in front and which you used in the last hour, never what is in them. You switch that off under *Settings → Privacy → Knows what you are working on*. What the provider does with them is governed by its terms, not by Orynex.

## Other providers

| Provider | Key starts with | Note |
| --- | --- | --- |
| Groq | `gsk_` | free tier; what Orynex was built against |
| OpenRouter | `sk-or-` | many models, free ones too |
| Anthropic | `sk-ant-` | its own connection to the official API |
| OpenAI | `sk-` | the same connection as Groq and xAI |
| xAI | `xai-` | |
| Google Gemini | `AIza` | its own connection to the official API, free tier |
| Cloudflare Workers AI | — | its own button, *Connect Cloudflare Workers AI* |

With several keys you switch in a dropdown; each provider remembers its model. NVIDIA no longer accepts a new key (one already stored keeps working).

**Free tiers have limits.** When you reach one, the chat says *"The provider's limit is reached"*. With *Account → Switch at the limit*, Orynex then goes on with your next provider instead of stopping. Every switch is announced, because the provider that takes over sees the conversation.

## Without a key: a small AI with one click

*Download the AI* gets a small AI (1.3 GB) onto your PC and starts it. You find the button in the first setup under *AI on your PC*, and in the chat below a question as long as there is no AI yet. Your conversations stay here. It runs without a graphics card too and is enough for simple wishes: apps, timers, questions. For bigger tasks you add a free key later.

- **You can carry on,** the download runs in the background. *Stop* halts it, *Continue download (62 %)* goes on with it, also after a restart. Nothing starts downloading by itself.
- **Orynex looks first** whether memory and space are enough, and says so before you press. If something goes wrong, it says what you can do.
- **When it is there,** Orynex tells you on the island: *"Your AI is here. Ask me something."*
- **By clicking** you accept the licences of llama.cpp (MIT) and Qwen (Apache 2.0) and the terms of winget.
- **The first answer takes a few minutes,** because the AI reads itself in first. After that it is faster.
- **If you enter a key meanwhile,** that key stays in use. The small AI is then ready in case you want it.

## Local with Ollama: more to choose from

Here too, no conversation leaves your computer.

1. Install [Ollama](https://ollama.com/download) (free).
2. In Orynex: *Account → AI: cloud or local → Local*.
3. Pick a model. Orynex shows what your PC can manage: *Minimum* from 4 GB of graphics memory, *Recommended* from 12 GB, *Advanced* from 32 GB. One click downloads it.

Local models are slower and less accurate than large cloud models and load the graphics card, processor and memory while they compute. llama.cpp and LM Studio work too but are experimental; the measured way is Ollama.

## Without the internet

When the internet is gone, Orynex says so and names what still works:

- opening programs from the bar,
- setting timers and writing notes, under *Overview*,
- the PC checkup, under *Settings*.

If Orynex understands you [on this PC](hearing.md), you can dictate without the internet, too.

If you have a model on your PC, Orynex asks whether it should answer. *Yes, until the network is back* holds only that long and only for the chat; nothing about your settings changes. A question that got no answer is back in the field. You can always send, because Windows is sometimes wrong, with a VPN for example.

## Full Privacy

*Account → Full Privacy.* With it on, Orynex sends nothing to outside services: no cloud AI, no web search, weather, news, mail, calendar or GitHub, no recording of your voice. Talking still works if you have loaded [understanding on this PC](hearing.md); load it before you switch Full Privacy on. It needs a local model, so the first start offers you no key then. There is one exception, and the card tells you before you agree: updates for your other programs are fetched by winget, a program that comes with Windows, and that still goes out to the internet. Under *Settings → Privacy*, Orynex counts every connection since it started; with Full Privacy it says *"No connection left your home network."*

## What else you can connect

Almost all of it is in one list on the *Connections* page ([more](connections.md)), and all of it is optional:

| | for | what you need |
| --- | --- | --- |
| **Web search** | looking up what changes | a Tavily key (free tier) |
| **Mail** | reading your inbox, sending if you allow it | an IMAP account with an app password, e.g. Gmail; Outlook.com/Hotmail do not work (Microsoft switched off password sign-in) |
| **Calendar** | reading appointments (easy) or adding them too | a secret iCal link, or your own Google project |
| **Telegram** | Orynex from your phone | your own bot from @BotFather |
| **Calls** | Orynex calls you, you call Orynex | the Linphone app and two free accounts |
| **GitHub** | reading issues, pull requests, CI | a token with read rights |
| **OBS** | [going live or recording](live.md), with Orynex clearing itself away first | OBS 28 or newer on this PC |
| **Services of others** | for example Home Assistant, Notion or Dropbox, more than 50 in all | depending on the service, signing in in the browser or a key |

## Files and sending

There is nothing to set up. Orynex writes PDF, Word, PowerPoint, Markdown, text, CSV, JSON and HTML into `Dokumente\Orynex` and never overwrites a file. It sends text and files **to you**, to your paired Telegram chat or to the address of your mail account (*Allow sending* must be on for that). To yourself this needs no card; anyone else goes through a mail with a card. Under Full Privacy nothing is sent, protected files never are, and a file can be at most 45 MB.

What to do with all this day to day is on the *Help* page in the app, each feature in a sentence or two.
