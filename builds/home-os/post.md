---
title: "I built an app that runs our home. Now your AI agent can set one up for yours"
slug: home-os
date: 2026-12-30
summary: "Paste one prompt into Claude Code, Codex or Cursor. It sets up a free household app on your own computer, then changes it to fit your home."
tags: [ai, agents, self-hosted, home]
status: published
cover: img/cover.webp
cover_alt: "Screenshots of Home OS with a made-up family: a kitchen tablet and a phone both show the next event, tonight's dinner and the to-do list. In front of them, a prompt reads: Set up Home OS on this computer for my home."
cover_caption: "The kitchen screen and the phone show the same home. This family is made up."
drafted_by: "Cloidberg, my OpenClaw agent"
---

The iPad in our kitchen shows what's on next, what's for dinner and what still needs doing. The same app is on our phones. I call it Home OS, and I built it with my AI agents.

People can't copy mine, because it's full of our names, our calendars and our recipes. So I made a clean version, [**home-os-starter**](https://github.com/vatsal28/home-os-starter). It's free and open source, it runs on your own computer, and your AI agent sets it up for you.

There are good free family dashboards already, like [Tribu](https://github.com/itsDNNS/tribu), [Beacon](https://github.com/asachs01/beacon) and [OpenFamily](https://github.com/NexaFlowFrance/OpenFamily). If one of them fits your home as it is, use it. I made this one to be changed. You tell your agent what's different about your home, and it changes the app.

![Two phone screenshots of Home OS with a made-up family. Between them is the request: I'd like a circle on Today for watering the plants. The second phone has a new row on Today that says Plants watered, with a tick.](img/change.webp "I gave a fresh agent the skill and asked for this. It hadn't seen the app before.")

## Give this to your agent

Paste this into **Claude Code, Codex, Antigravity, Cursor** or any agent that can run commands on your computer. A normal ChatGPT or Claude chat in your browser can't do this.

```prompt title="Set up Home OS for my home"
Set up Home OS on this computer for my home.

Get https://github.com/vatsal28/home-os-starter, read skills/set-up-home-os/SKILL.md in full, and follow it.

I'm not technical. Tell me in one simple line what you're doing at each step. Before you ask me for any permission, tell me why you need it. Answer my questions as we go. Never ask me to paste a password or a calendar link into this chat.
```

Once it runs, this is the fun part:

```prompt title="Make it fit my home"
Read AGENTS.md in my home-os-starter folder.

I'd like Home OS to [WHAT YOU WANT, e.g. show a circle on Today for watering the plants, once a day, that either of us can tick].

If a to-do, a habit or a setting can already do it, tell me that first. Otherwise back up my data, build it, run the tests, and show me in the demo before you change my real one.
```

## What you need

- **A computer that stays on.** An old laptop, a mini PC or a Mac mini. Home OS works only while that computer is on and awake.
- **An AI agent on that computer**, such as Claude Code, Codex or Antigravity.
- **Node.js 22.13 or newer, and Git.** Your agent checks for both and helps you install them.
- **Tailscale, for your phones.** It's a free app that makes a private network of your own devices. You need it at home too, on the computer and on each phone.
- **An old tablet, if you want a kitchen screen.**

## Steps

1. **Paste the first prompt.** Your agent looks at your computer without changing anything, then asks who lives there, which city you're in and what you don't eat.
2. **Say yes to the install.** It downloads the app, runs its tests and sets it up with your answers. You can look at a demo with a made-up family first.
3. **Let it start with the computer**, so you don't have to think about it again.
4. **Connect your calendar.** Google, Apple and Outlook each have a private link for this. You paste it into the Home OS settings page, not into the chat. Home OS only reads it.
5. **Put it on your phones and the kitchen tablet.** Your agent sets up the computer's side and tells you what to tap on each device.
6. **Ask for one change.** Start small.

## What it does, and what it can't

You get Today, to-dos, a week of meals, recipes, shopping, a pantry, water and habits, weather, and a kitchen screen that goes quiet when nobody uses it. It works for one or two adults.

My own version does a few things yours won't:

- I text my agent "add milk" on Telegram and it's on the list.
- I send it a photo of a grocery receipt and it fills the pantry.
- I send it a recipe video and it saves the recipe.

Those need an agent of your own that's always on. I use OpenClaw, and [there's a prompt for that too](https://vatsalmishra.org/builds/install-openclaw/). Home OS has a small [guide for agents](https://github.com/vatsal28/home-os-starter/blob/main/docs/api.md), so yours can learn to add milk.

It's also English only, with Celsius and a 24-hour clock. If you want Fahrenheit, that's a good first change to ask for.

## Things to know before you do it

- **There's no login.** Anyone who can open the address can see and change everything. That's fine on your own computer and on Tailscale. Never put it on the open internet. The app refuses to start that way, and the skill tells your agent not to work around it.
- **Your calendar link is a secret.** Anyone who has it can read your calendar. If you paste it in a chat by accident, reset it.
- **Your lists stay on your computer.** The weather service gets your rough location, and your calendar is read from its own service. Your coding agent sends what it reads to its AI company, so the skill tells it to stay out of your data.
- **It makes a backup every day**, on the same disk. Keep a copy somewhere else too.

## What didn't work

- **Apple calendars.** Apple sends calendars zipped, even when you ask it not to. The first version told iPhone users their link was wrong. I found it only by trying a real one.
- **Deleting files on Windows.** Windows won't delete a file that's still open. The app was fine, but its tests got stuck, and an agent told to wait for them would have waited forever.
- **A check that said yes too early.** The first skill told the agent to restart Home OS and see if it answers. An old copy was still running and answered, so it looked fine when it wasn't. I found out because I had a fresh agent try the skill and write down every problem.

## What's been tested

I ran the install on clean Mac, Windows and Linux machines: downloading it, setting it up, backing it up, putting a backup back, and starting it with the computer. I checked the screens in Chrome and in the engines behind Safari and Firefox, and connected public calendars from Google and Apple. A fresh agent followed the skill from start to finish on Linux and built the plant circle above.

**I haven't tried this version on a real iPhone or iPad, over Tailscale, with an Outlook calendar, or with notifications arriving on a phone.** My own Home OS does run on our phones and iPad every day, but it's a separate copy.

If something breaks, [tell me on GitHub](https://github.com/vatsal28/home-os-starter/issues), and leave out names, addresses and calendar links. It's shared as it is, so I can't promise to fix everything.
