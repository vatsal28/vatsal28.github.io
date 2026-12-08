---
title: "I built a pixel-art desktop cleaner for Mac & Windows (and put Harry Potter on a broom)"
slug: sweepie
date: 2026-12-08
summary: "Sweepie is an open-source Mac & Windows app where a pixel-art companion sorts your desktop, auto-files new downloads, and lets you undo in 1 click."
tags: [ai, agents, macos, desktop]
status: published
cover: img/cover.webp
cover_alt: "Illustration: a messy cluster of loose desktop files flows along a mint-green stream with a wooden broom and glowing wand into six neat folders labeled Docs, Images, Media, Apps, Zips, and Review under a pinned ~/Desktop note."
cover_caption: "Loose files, screenshots, and installers sorted into clean folders, with For Review catching anything unsure."
drafted_by: "Antigravity (Gemini)"
---

My desktop always ends up the same way: a wall of screenshots, raw video clips, random PDFs, and half a dozen installers piled up from the last two weeks. I didn't want a silent background script hiding my files behind my back. I wanted something I could actually watch working — and undo in one click if it moved something I still needed.

So I built [**Sweepie**](https://github.com/vatsal28/sweepie), a free, open-source animated desktop cleaner for **Mac and Windows**. You pick a 32-bit pixel-art companion — **Harry Potter** (riding a Nimbus 2000 and shooting wand sparks to line up your icons), **Mochi**, **Neko**, **Dexter**, **Elliot**, **Byte**, or **Clippy** — and watch them move across your screen to visit messy files, sweep them into tidy folders, auto-sort new downloads as they arrive, and put anything unsure into a **`For Review`** folder.

![Illustration of Sweepie's four desktop safety guardrails: practice mode first, rules plus For Review, auto-sort downloads, and trash with 1-click undo.](img/sweepie-flow.webp "Practice mode first, custom rules, live download auto-sort, and full 1-click undo.")

You don't have to write code or open a terminal to install it. The whole app is on GitHub at [github.com/vatsal28/sweepie](https://github.com/vatsal28/sweepie), and you can copy-paste the prompt below into an AI agent on your computer to have it set everything up for you in a few minutes.

## Give this to your agent

**Note:** Paste this into an AI app that can run actions on your computer (**Antigravity**, **Claude Code**, **Codex**, or **Cursor**). Regular ChatGPT or Claude in a browser tab can't install apps on your laptop.

Send it as-is — no brackets to edit. It tells the agent to install any missing tools (after asking your OK), build a normal clickable app, and open it in safe Practice mode first.

```prompt title="Install Sweepie on my Mac or Windows PC"
Please install and set up Sweepie (https://github.com/vatsal28/sweepie) on my computer so I can open it like a normal app.

I'm non-technical, so please handle all terminal commands for me and explain any system pop-ups in plain English before they appear.

Steps to follow:
1. Detect my operating system (Mac Apple Silicon, Mac Intel, or Windows).
2. Check if Git and Node.js 20+ are installed. If either is missing, ask for my permission in plain English and install them automatically (using Homebrew or the official installer on Mac, or winget on Windows). Tell me clearly if a step needs my computer password.
3. Clone https://github.com/vatsal28/sweepie into a `Sweepie` folder inside my home directory, run `npm install`, and run `npm run typecheck` and `npm test` to confirm everything works.
4. Build a clickable standalone app:
   - On Mac: run `npm run package:mac:dir`, run `codesign --force --deep --sign -` on the built `Sweepie.app` inside `release/` so macOS opens it cleanly, and copy `Sweepie.app` into `/Applications` so I can launch it from Spotlight or Launchpad.
   - On Windows: run `npm run package:win` and show me the built app/installer in `release/` (or offer to run it / add a shortcut for me).
5. Launch Sweepie in Practice mode first — do NOT touch my real Desktop yet.
6. Explain in plain English how to:
   - Try Scan, Sweep, and Undo safely in Practice mode first
   - Pick my companion and size (Small, Medium, or Large)
   - Switch to my real Desktop in Settings, and click "Allow" if macOS asks whether Sweepie can access Desktop or Finder
7. Ask me if I want any custom sorting rules (for example, sending receipts, design files, or study notes into their own folder).
```

Want a companion that isn't in the built-in roster? Sweepie loads custom pixel-art packs straight from `.sweepie/characters/` (in your home folder) without touching the app's code.

```prompt title="Create your own custom pixel-art companion"
Create a custom Sweepie character pack for [YOUR CHARACTER, e.g. a pixel-art corgi holding a tiny broom] and install it into `.sweepie/characters/` inside my home folder.

1. Pick a clean lowercase folder ID for the character and generate a 4x4 pixel-art sprite sheet on a solid #00FF00 green background:
   - Row 1: idle (4 frames)
   - Row 2: walk (4 frames)
   - Row 3: sweep (4 frames)
   - Row 4: celebrate (2 frames) and sleep (2 frames)
2. Run Sweepie's built-in slicer from the Sweepie repo folder:
   `node tools/slice-spritesheet.mjs <path-to-sheet.png> "$HOME/.sweepie/characters/<character-id>" --size 96`
3. Create a `manifest.json` in that folder with the character's name, accent color, and fun speech lines for idle, walk, inspect, sweep, celebrate, and sleep.
4. Inspect the sliced PNG strips to make sure transparency and alignment look clean, then tell me to click "Reload Custom Packs" inside Sweepie -> Characters.
```

## What you need

- A **Mac** (Apple Silicon or Intel) or **Windows 10/11** computer.
- An AI agent that can run on your computer (**Antigravity**, **Claude Code**, **Codex**, or **Cursor** — not a browser-only chat).
- About 5 minutes (and your computer password once if your machine doesn't have Node.js or Git installed yet).

## Steps

1. **Open your AI agent and paste the first prompt above.** Let it download Sweepie, install any missing prerequisites, and put the finished app in your Applications folder (Mac) or `release/` folder (Windows).
2. **Test it in Practice mode first.** Sweepie launches on a pretend desktop on first run so you can click **Scan**, **Sweep**, **Arrange Icons**, and **Undo** with zero risk to your real files.
3. **Pick your companion and size.** Open **Characters** to choose between Harry Potter, Mochi, Neko, Dexter, Elliot, Byte, or Clippy, and set **Small**, **Medium**, or **Large** in **Settings**.
4. **Add any personal sorting rules.** Out of the box, Sweepie sorts into `Screenshots`, `Images`, `Documents`, `Installers`, `Archives`, `Media`, and `Code & Data`, leaves apps, shortcuts, and existing folders untouched, and routes unknown file types into **`For Review`**. You can add your own rules anytime in **Settings -> Sorting Rules**.
5. **Switch to your real Desktop.** Flip the toggle in **Settings** from **Practice** to **Desktop**. On Mac, click **Allow** if macOS asks whether Sweepie can access Desktop or control Finder — that's what lets your companion fly directly to each icon and line them up neatly.
6. **Scan, review, and Sweep.** Sweepie shows every planned folder move, exact duplicate, and gentle Trash suggestion before changing anything. Leave any Trash suggestion unchecked to keep it — Sweepie will still file it into its matching folder instead of leaving it loose.
7. **Enjoy live download auto-sort.** Keep **Auto-Sort New Downloads** switched on in Settings. Whenever you save a new image, PDF, or installer to your Desktop, Sweepie waits for the download to finish and sends your companion over to file it automatically.

<details>
<summary>Developer or prefer installing manually in Terminal? (Needs Node.js 20+ and Git)</summary>

```bash
git clone https://github.com/vatsal28/sweepie.git
cd sweepie
npm install
npm run dev

# Optional: build a standalone app
# Mac:     npm run package:mac:dir && codesign --force --deep --sign - release/mac-arm64/Sweepie.app
# Windows: npm run package:win
```

</details>

## What didn't work

- **Mac Finder icon coordinates aren't an array.** On macOS, asking Finder for `item.desktopPosition()` via JXA returns an `{x, y}` object instead of a `[x, y]` list. Reading indices `[0]` and `[1]` quietly returned `undefined`, so icons refused to line up on the first Mac build until we normalized both shapes.
- **Unchecked Trash suggestions stayed stranded on the Desktop.** Large videos and older installers show up in Trash Suggestions so you never delete them blindly. Originally, leaving them unchecked meant the planner skipped them completely and left dozens of files outside folders. Updating the planner so unchecked items automatically fall through to their category rule (or `For Review`) cleaned up every last straggler.
- **Apple Silicon rejected the local `.app` build until ad-hoc signed.** Building an unsigned Electron app locally leaves an invalid signature that macOS refuses to open cleanly. Adding a single `codesign --force --deep --sign -` pass right after packaging solved it without needing a paid Apple Developer certificate.

## Result

The app is open source (MIT) at [github.com/vatsal28/sweepie](https://github.com/vatsal28/sweepie) and runs on both Mac and Windows.

Here's what you get out of the box:

- **7 built-in 32-bit pixel-art companions** (Harry Potter with Nimbus 2000 sweep & wand spark levitation, plus Mochi, Neko, Dexter, Elliot, Byte, and Clippy) and a drop-in custom pack loader in `.sweepie/characters/` (in your home folder).
- **3 companion sizes** (Small, Medium, Large) plus a quiet mode when you want them parked while you focus.
- **Zero-straggler sorting** with editable extension rules, a **`For Review`** catch-all folder, and exact content-based duplicate detection.
- **Download-safe live auto-sort** that watches for new files on your Desktop and waits until browser downloads finish before animating them into place.
- **Full 1-click Undo** that never permanently deletes files — trashed items go to macOS Trash or Windows Recycle Bin with tracked recovery paths, moved files return home, empty created folders are cleaned up, and Desktop icons snap back to their original spots.
