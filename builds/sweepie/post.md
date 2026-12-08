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

My desktop always ends up the same way: a wall of screenshots, raw video clips, random PDFs, and half a dozen `.dmg` installers piled up from the last two weeks. I didn't want a silent cron job hiding my files behind my back. I wanted something I could actually see working — and undo in one click if it moved something I still needed.

So I built [**Sweepie**](https://github.com/vatsal28/sweepie), an open-source animated desktop organizer for **macOS and Windows**. You pick a 32-bit pixel-art companion — **Harry Potter** (riding a Nimbus 2000 and shooting wand sparks to line up your icons), **Mochi**, **Neko**, **Dexter**, **Elliot**, **Byte**, or **Clippy** — and watch them move right across your screen to visit messy files, sweep them into tidy folders, auto-sort new downloads as they land, and put anything unsure into a **`For Review`** folder.

![Illustration of Sweepie's four desktop safety guardrails: practice mode first, rules plus For Review, auto-sort downloads, and trash with 1-click undo.](img/sweepie-flow.webp "Practice mode first, custom rules, live download auto-sort, and full 1-click undo.")

A few people asked how to run it (or add their own custom character), so I put the whole app on GitHub at [github.com/vatsal28/sweepie](https://github.com/vatsal28/sweepie) along with the exact prompt below. Paste it into Antigravity, Claude Code, Codex, or Cursor and your agent will clone, build, and launch it for you.

## Give this to your agent

Copy the prompt below and paste it into your coding agent. Swap the `[BRACKETS]` for your own preferences, or leave the defaults as-is.

```prompt title="Install and build Sweepie on your Mac or Windows PC"
Set up and build Sweepie from https://github.com/vatsal28/sweepie on this machine.

1. Check that Node.js 20+ and Git are installed. If either is missing, tell me before installing anything.
2. Clone https://github.com/vatsal28/sweepie into [FOLDER PATH, e.g. ~/Projects/sweepie] and run `npm install`.
3. Run `npm run typecheck` and `npm test` to verify everything builds and passes locally.
4. Package a standalone app for my OS:
   - On macOS: run `npm run package:mac:dir`, then run `codesign --force --deep --sign - release/mac-arm64/Sweepie.app` (or `release/mac/Sweepie.app` on Intel) so macOS launches the local build cleanly.
   - On Windows: run `npm run package:win` and show me the installer/portable build in `release/`.
5. Launch Sweepie in Practice mode first (do NOT touch my real Desktop yet).
6. Once I verify it opens cleanly, walk me through:
   - Picking my companion and size ([Small / Medium / Large])
   - Adding any custom sorting rules I want, such as [OPTIONAL CUSTOM RULES, e.g. ".fig and .sketch -> Design" or ".csv -> Spreadsheets"]
   - Switching from Practice mode to my real Desktop and granting Finder Automation permission on macOS if prompted.
```

Want a companion that isn't in the built-in roster? Sweepie loads custom PNG sprite-sheet packs straight from `.sweepie/characters/` (in your home folder) without touching the app's source code.

```prompt title="Add your own custom pixel-art companion to Sweepie"
Create a custom Sweepie character pack for [YOUR CHARACTER, e.g. a pixel-art corgi with a tiny broom] and install it into `.sweepie/characters/[CHARACTER-ID]/` inside my home folder.

1. Generate a clean 4x4 pixel-art sprite sheet on a solid #00FF00 green background:
   - Row 1: idle (4 frames)
   - Row 2: walk (4 frames)
   - Row 3: sweep (4 frames)
   - Row 4: celebrate (2 frames) and sleep (2 frames)
2. Run Sweepie's built-in slicer from the repo root:
   `node tools/slice-spritesheet.mjs <path-to-sheet.png> "$HOME/.sweepie/characters/[CHARACTER-ID]" --size 96`
3. Write a `manifest.json` in that folder with a name, accent color, and fun speech lines for idle, walk, inspect, sweep, celebrate, and sleep.
4. Inspect the sliced PNG strips to confirm clean transparency and foot alignment, then tell me to click "Reload Custom Packs" in Sweepie -> Characters.
```

## What you need

- A **Mac** (Apple Silicon or Intel) or **Windows 10/11** PC.
- **Node.js 20+** and **Git**.
- An AI coding agent (Antigravity, Claude Code, Codex, or Cursor) — or 2 minutes to run the setup commands directly in your terminal.
- On macOS: about 30 seconds to approve Desktop access and Finder Automation when you switch from Practice mode to your real Desktop (needed so your companion knows each icon's screen coordinates and can line them up).

## Steps

If you'd rather run it yourself without an agent, clone and start it in dev mode first:

```bash
git clone https://github.com/vatsal28/sweepie.git
cd sweepie
npm install
npm run dev
```

1. **Start in Practice mode.** Sweepie opens on a fake sandbox desktop by default so you can click **Scan**, **Sweep**, **Arrange Icons**, and **Undo** with zero risk to your real files.
2. **Pick your companion and size.** Open the **Characters** tab to choose between Harry Potter, Mochi, Neko, Dexter, Elliot, Byte, or Clippy, and pick **Small**, **Medium**, or **Large** in **Settings** depending on your monitor size.
3. **Review your sorting rules.** Sweepie sorts into `Screenshots`, `Images`, `Documents`, `Installers`, `Archives`, `Media`, and `Code & Data` out of the box, leaves `.app` bundles, shortcuts, and existing folders alone, and routes unknown file types into **`For Review`**. Add your own extension rules right inside **Settings -> Sorting Rules**.
4. **Switch to your real Desktop.** Flip the mode toggle in Settings from **Practice** to **Desktop**. On macOS, approve the Finder prompt if you want real icon tracking and column alignment.
5. **Run a Scan, review, and Sweep.** Sweepie shows every planned folder move, exact SHA-256 duplicate, and gentle Trash suggestion before touching anything. Uncheck any Trash suggestion you want to keep — Sweepie automatically files it into its matching category folder instead of leaving it loose.
6. **Try live download auto-sort.** Leave **Auto-Sort New Downloads** on in Settings. Next time you save an image, PDF, or installer to your Desktop, Sweepie waits for browser temp files (`.crdownload`, `.download`, `.part`) to finish writing, then sends your companion over to sweep it into the right folder.
7. **Package a real app (optional).** Run `npm run package:mac:dir` (followed by `codesign --force --deep --sign - release/mac-arm64/Sweepie.app` on Apple Silicon) or `npm run package:win` so you can keep Sweepie in your Applications folder or menu bar.

## What didn't work

- **Finder JXA icon coordinates aren't an array.** On macOS, calling `item.desktopPosition()` through JXA returns an `{x, y}` object instead of a `[x, y]` tuple. Reading indices `[0]` and `[1]` quietly returned `undefined`, so icons refused to line up on the first Mac port until we normalized both shapes.
- **Unchecked Trash suggestions stayed stranded on the Desktop.** Large videos and older installers show up in Trash Suggestions so you never delete them blindly. Originally, leaving them unchecked meant the planner skipped them completely and left dozens of files outside folders. Updating the planner so unchecked suggestions fall through to their category rule (or `For Review`) fixed the loose stragglers.
- **Apple Silicon rejected the local `.app` build until ad-hoc signed.** Building an unsigned Electron bundle locally leaves a broken signature that macOS refuses to launch cleanly. Adding a single `codesign --force --deep --sign -` pass right after `npm run package:mac:dir` solved it without needing a paid Apple Developer cert.

## Result

The app is open source (MIT) at [github.com/vatsal28/sweepie](https://github.com/vatsal28/sweepie) and runs on both macOS and Windows.

Here's what you get out of the box:

- **7 built-in 32-bit pixel-art companions** (Harry Potter with Nimbus 2000 sweep & wand spark levitation, plus Mochi, Neko, Dexter, Elliot, Byte, and Clippy) and a drop-in custom pack loader in `.sweepie/characters/` (in your home folder).
- **3 companion sizes** (Small, Medium, Large) plus a quiet mode when you want them parked while you focus.
- **Zero-straggler sorting** with editable extension rules, a **`For Review`** catch-all folder, and two-stage byte-size + SHA-256 duplicate detection.
- **Download-safe live auto-sort** that watches for new files on your Desktop and waits until browser downloads finish before animating them into place.
- **Full 1-click Undo** that never permanently deletes files — trashed items go to macOS Trash or Windows Recycle Bin with tracked recovery paths, moved files return home, empty created folders are cleaned up, and Desktop icons snap back to their original `(x, y)` spots.
