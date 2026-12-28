# Tasks, from the plan to the report

[Deutsch](../de/aufgaben.md) · [Overview](../README.md)

A task is a bigger job that Orynex does in the background (part of Pro). Switch on *As a task* in the chat, or just say what should get done. Orynex shows you the plan and the limits first and starts only after your yes. At the end it checks the result and says honestly what came of it.

## Tasks about your PC look first

When it is about your PC, for example *"Clean up my PC"* or *"What takes up my storage?"*, Orynex first looks at what is really there: free space, the size of your folders, your programs and what starts with Windows. In the plan this is the first step, it begins with *Look at this PC*.

**Only names and sizes are read,** no contents. With an AI on the internet they go to your AI provider, already for the plan, that is, before you say yes. The card says who gets them. With an AI on this PC they stay here.

In tasks and rules, Orynex runs the PC check without the load test.

## What a task takes

A *request* is one question from Orynex to your AI. Free plans count by them.

- **Before,** the card has an estimate from your last tasks, for example *"Usually 17 to 32 requests and 5 to 9 min"*. Waiting time is not in it. Orynex needs three tasks for the first estimate.
- **If your provider does not have enough left,** and says so, the card says that too. Orynex then waits up to six hours and goes on.
- **Afterwards,** the line below the report says what it really took, for example *"Used: 17 requests in 12 min, 8 of them waiting · Groq"*. Orynex does not work out an amount of money.

## Large goals: first a part that gets done

*"Find 50 job offers"* is a lot for one go, above all on a free plan. From 16 things on that each have to be looked up, the card says so before anything runs:

- **Without the tick** Orynex looks for 15 good ones first. The report names both numbers, for example *15 of 50*, and the task counts as done with that. You ask for the rest afterwards.
- **With the tick *Try for all 50 anyway*** it goes for all of them. That takes longer and may not get everything.

Only a number in digits in front of a thing counts: *50 job offers*, but not *1200 euros*, *120 words* or *2027*. On Telegram, on the phone and on a call there is no tick, so it is always the first 15.

## What stands there at the end

| On the *Tasks* page | means |
| --- | --- |
| **done** · *Goal reached — checked* | everything is there |
| **partly** · *Partly reached* | Most of it is there, a piece is missing. Which one and why is below it or in the report. |
| **not reached** | The goal is missing, for example the file you wanted. |
| **interrupted** | Orynex was closed while the task was running. |
| **waiting for you** | Orynex needs your yes for a step. |

## Partly done

Such a task was often called *not reached* before, even when almost everything was finished. Now Orynex says *"Task partly done"*, and you keep what is finished. The most common reasons:

| What it says | What you can do |
| --- | --- |
| *"This did not work: …"* | One step failed, for example because Telegram is not connected. Set it up and ask for just that part again. |
| *"The check at the end got no answer."* | All steps are through, only the check is missing. Have a quick look yourself. |

If it is unclear whether a step changed something, Orynex says so and does not repeat it by itself.

## The report

What the task wrote is in the chat, after a restart too. Under *Tasks* you find the whole report and the files it made. You can copy it, save it as a PDF, or send it to yourself on Telegram or by mail.

## When a step does not work

The *Tasks* page says in the plan what the reason was. Since 1.20 Orynex is more exact about some of them:

| What it says | means |
| --- | --- |
| *"found nothing"* | The search brought no hits. Ask more exactly or in other words. |
| *"was to search the web and did not"* | The AI answered without looking. That is why the step does not count as done. |
| *"was not allowed to save after reading, nor the second time"* | The file is missing. What the task found is in the report, and that you can save yourself. |

*Activity* says in one sentence what did not work. The technical text is behind *Details*.
