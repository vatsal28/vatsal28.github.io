---
title: "I made a skill that lets your AI agent install OpenClaw for you"
slug: install-openclaw
date: 2026-12-26
summary: "Paste one prompt into Claude Code, Codex or Antigravity. It installs OpenClaw, says what it's doing in plain words, and explains every permission."
tags: [ai, agents, openclaw]
status: published
cover: img/cover.webp
cover_alt: "Illustration: a pinned note labelled SKILL.md leads along a mint-green stream to a chat window, where an agent says it is on step 2 of 6 and explains why it needs permission, and on to a laptop with a tick on its screen."
cover_caption: "You paste one prompt. It does the terminal part and tells you why it needs each permission."
---

[OpenClaw](https://openclaw.ai) is a free, open-source AI agent that runs on your own computer. You can message it from Telegram, and it can work with your files, run commands and look things up. I run it at home.

Installing it isn't hard, but it does mean using a terminal, and that puts a lot of people off. So I made a **skill**: a set of instructions that your AI agent reads and follows. You paste one prompt, and it:

- checks that your computer can run OpenClaw,
- installs it and checks that it works,
- tells you what it's doing in one simple line per step,
- says **why** before it asks for any permission, and
- answers your questions along the way, like "will this cost me money?" or "can it see my files?"

I looked for an official version first. OpenClaw has a good installer and good docs, but I couldn't find an official skill that has your coding agent do the setup and explain it to you. There are a few community ones. The ones I checked were out of date, tied to one cloud service, or written for a different audience.

## Give this to your agent

Paste this into **Claude Code, Codex, Antigravity, Cursor** or any agent that can run commands on your computer. A normal ChatGPT or Claude chat in your browser can't do this.

```prompt title="Install OpenClaw on my computer"
Help me install OpenClaw on this computer.

Download these three files with the terminal, read them in full, and follow SKILL.md:
https://raw.githubusercontent.com/vatsal28/skills/install-openclaw-v1.0/openclaw/install-openclaw/SKILL.md
https://raw.githubusercontent.com/vatsal28/skills/install-openclaw-v1.0/openclaw/install-openclaw/references/answers.md
https://raw.githubusercontent.com/vatsal28/skills/install-openclaw-v1.0/openclaw/install-openclaw/references/troubleshooting.md

I'm not technical. Tell me in one simple line what you're doing at each step. Before you ask me for any permission, tell me why you need it. Answer my questions as we go. Never ask me to paste a password, API key or bot token into this chat.
```

The skill is three text files with no scripts, so you can [read all of it on GitHub](https://github.com/vatsal28/skills/tree/install-openclaw-v1.0/openclaw/install-openclaw) before you use it. OpenClaw itself comes from its official installer.

## What you need

- **Your own Mac, Windows or Linux computer.** OpenClaw only answers while that computer is on and awake.
- **An AI agent installed on it,** such as Claude Code, Codex or Antigravity.
- **An AI account for OpenClaw to use.** That can be a Claude plan (with Claude Code signed in on that computer), a ChatGPT plan, an API key, or a model running on your own computer. OpenClaw is free, but the AI behind it may not be. Your agent can explain the options.
- **Telegram,** if you want to message it from your phone.

## Steps

1. **Paste the prompt.** Your agent checks your computer without changing anything, then asks you three quick questions.
2. **Say yes to the install.** It tells you why it needs permission first.
3. **Connect your AI.** It opens a separate window where you choose **Quick start** and sign in. You do this part yourself, so your login doesn't pass through the agent.
4. **Say hi.** OpenClaw opens a page in your browser. Send it a message and check that it replies.
5. **Connect Telegram if you want.** You make a bot with @BotFather and paste its token into the window your agent opens.
6. **Let it run the safety check.** Then it shows you how to open, update and turn off OpenClaw.

![Illustration of who does what. The agent checks the computer, installs OpenClaw and tests it. You say yes or no, sign in to your AI and paste your Telegram token.](img/who-does-what.webp "The agent does the terminal work. Decisions and passwords stay with you.")

## Things to know before you do it

- **OpenClaw is powerful.** It can read your files and run commands. Use your own computer, not a work one, unless your employer says it's OK.
- **Never paste a password, API key or bot token into the agent chat.** If you do it by accident, cancel it and make a new one.
- **Start small.** Web pages and emails can hide instructions that try to trick an AI agent, so don't connect your email or bank on day one.
- **You can undo it.** Ask your agent to uninstall OpenClaw. It shows you what will be deleted and asks first.

## What didn't work

These came up while testing, and the skill now handles them:

- **Letting the agent do the whole setup.** OpenClaw's setup needs a real terminal window, so it won't run inside an agent. Opening a separate window fixed that, and it keeps your login private too.
- **Computers that ask for an admin password.** An agent can't type yours, and it shouldn't. OpenClaw has a second official installer that doesn't need one, so the skill uses that.
- **A wrong Telegram token.** If one gets saved, changing or removing it can fail with a confusing error. The skill knows how to clear it.

## What's been tested

This was tested on a clean Linux machine with OpenClaw 2026.12.21 and a stand-in AI model: installing, replying, the safety check and uninstalling. An agent that had never seen the skill also ran it from start to finish with a scripted, nervous user, and the parts that confused it were fixed. **It hasn't had a full test run on a Mac or Windows yet,** or with a live Telegram bot. Those parts follow the official docs. If something goes wrong, [tell me on GitHub](https://github.com/vatsal28/skills/issues), and leave out any keys or tokens.

This is my own project, not an official OpenClaw one. If you'd rather do it by hand, follow the [official getting started guide](https://github.com/openclaw/openclaw/blob/main/docs/start/getting-started.md).
