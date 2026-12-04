---
title: "I jailbroke my Kindle in 5 minutes with an AI agent (and installed KOReader)"
slug: kindle-jailbreak
date: 2026-12-04
summary: "One USB cable, one prompt, and a skill I built that checks your Kindle before touching it. The agent part took under 5 minutes."
tags: [ai, agents, kindle]
status: published
---

My old Kindle (8th gen, 2016) was just sitting there running Amazon's reader. I wanted KOReader on it: a much better reader with PDF reflow, proper fonts and downloading books over Wi-Fi.

You can jailbreak a Kindle by hand by following kindlemodding.org, which is the real source for all of this. But a lot of you asked how I did it in a few minutes, so here's the short version. I wrote the process up as a **skill**, a set of instructions plus small scripts that an AI agent follows. You give your agent one prompt, and it:

- checks your exact model and firmware against kindlemodding.org,
- backs up your books and highlights,
- copies the right files over, and
- tells you which buttons to tap on the Kindle, one at a time.

If your Kindle isn't supported, it stops and tells you why.

![The prompt pasted into Antigravity](img/01-paste-the-prompt.webp)

## Give this to your agent

Copy this and paste it into Antigravity, Claude Code, Codex, Cursor or any agent that can run commands on your computer. Plug your Kindle in first.

```prompt
Fetch the kindle/kindle-jailbreak skill from https://github.com/vatsal28/skills/tree/kindle-jailbreak-v1.0/kindle/kindle-jailbreak (including SKILL.md, references/, and scripts/) and follow SKILL.md strictly to inspect my plugged-in Kindle, jailbreak it, and install KOReader.
```

The skill is open source: [github.com/vatsal28/skills](https://github.com/vatsal28/skills) (folder `kindle/kindle-jailbreak`, tag `kindle-jailbreak-v1.0`). Read it before you run it. It's plain Markdown plus two small Python scripts.

## What you need

- **A Kindle.** Not every one can be jailbroken: the 2026 models, the Scribe 3 and the Scribe Colorsoft currently can't, and the answer for the others depends on your firmware. The skill checks this first.
- **A USB data cable.** It has to be a data cable, not a charge-only one. If your computer doesn't see the Kindle, the cable is usually why.
- **A Mac, Windows or Linux computer** with an AI agent. I used Antigravity with Gemini 4 Neon High. Its scripts need Python 3.8 or newer.
- **Airplane Mode on.** Turn it on before you start, so the Kindle can't download an update that closes the jailbreak.

## Steps

1. **Turn on Airplane Mode** on the Kindle, then plug it into your computer.
2. **Paste the prompt** into your agent and press Enter. It reads your model and firmware over USB and looks them up on kindlemodding.org.
    - If it can't read the model, it asks you for the model number printed on the back. Mine is SY69JL.
3. **Approve the copy.** It tells you exactly which files it will put on the Kindle, backs up your books and highlights, copies the files and ejects the Kindle. The whole computer part took me under 5 minutes.
4. **Follow its on-device steps, one tap at a time.** These depend on which exploit your Kindle needs, so go by what your agent says. On mine (WinterBreak2):
    - Turn Wi-Fi on.
    - Open the Kindle's web browser and go to the address the agent gives you.
    - Tap **Jailbreak**, then **OK**.
    - Some scary-looking scripts will scroll past. That's normal.
    - The Kindle restarts.

    ![The WinterBreak2 page in the Kindle browser](img/02-winterbreak2-page.webp)

5. **Check it worked.** A new book called **JAILBROKEN** shows up in your library.

    ![The JAILBROKEN book in the library](img/03-jailbroken-book.webp)

6. **Install KOReader.** In the Kindle's home search bar, type `;kpm update` and press Enter, wait for it to finish, then type `;kpm install koreader`. It now shows up in your library.
    - If you see a few lines across the top of the screen, press the power button off and on once and they'll clear.

    ![KOReader installed next to the JAILBROKEN book](img/04-koreader-installed.webp)

## Things to know before you do it

- **Your device, your risk.** Jailbreaking can void your warranty. On a supported Kindle the risk is low, because it doesn't flash anything, but it isn't zero.
- **Never factory reset a jailbroken Kindle** without following the safe-reset steps. That's the most common way people get stuck. The skill has those steps, and so does kindlemodding.org.
- **Don't try it on an unsupported model or firmware.** The skill stops for you, and you shouldn't try to get around that.
- **If something goes wrong, don't panic-reset.** Check kindlemodding.org first.
- **Use legal books only.** KOReader works great with DRM-free books and free public-domain libraries like Project Gutenberg and Standard Ebooks.

## Credit

All the jailbreaks themselves (WinterBreak2 and the rest), and the KPM package manager, come from the **KindleModding community** at [kindlemodding.org](https://kindlemodding.org). My skill just walks an AI agent safely through their process.

## Next

- **Part 2:** getting books onto it, both free and paid.
- **Part 3:** turning the Kindle into a custom e-ink dashboard for when you're not reading.
