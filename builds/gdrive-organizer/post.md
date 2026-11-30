---
title: "I let an AI agent clean up my 126 GB Google Drive (without reading my private files)"
slug: gdrive-organizer
date: 2026-11-30
summary: "337 loose files in root, 77 duplicate groups, and 27 Untitled docs. Now it has 0 loose files, 9 clean folders, and an AGENTS.md at root."
tags: [ai, agents, gdrive]
status: published
# MEDIA PLACEHOLDER (cover): run `python3 scripts/builds.py images gdrive-organizer frame_0500.png --cover`, then uncomment and check the alt text:
# cover: img/frame-0500.webp
# cover_alt: "Google Drive root after the cleanup: numbered category folders, the untouched shared and app folders, and AGENTS.md."
# cover_caption: "337 loose files down to 0, without breaking a single shared folder."
# MEDIA PLACEHOLDER (hero video): video files are not allowed in this repo. Upload gdrive-organizer-demo.mp4 (or the vertical cut) to YouTube/Instagram and uncomment:
# video: https://www.youtube.com/watch?v=REPLACE_ME
---

<!-- MEDIA PLACEHOLDER: hero video. The repo cannot host video files. Upload gdrive-organizer-demo.mp4 (16:9) or gdrive-organizer-vertical-cyberpunk.mp4 (9:16) to YouTube or Instagram and set `video:` in the front matter (shows as "Watch the video" under the title). Caption: "337 loose files down to 0, without breaking a single shared folder." Delete this comment once done. -->

My Google Drive had slowly turned into a junk drawer. Over 126 GB across 1,335 items, 337 loose files dumped straight in root, 15 `.DS_Store` files, 27 files called "Untitled document" or "Untitled spreadsheet", and dozens of duplicate copies of PDFs and resumes.

I wanted an AI agent to clean the whole thing up, but I had two big worries: I didn't want it reading my private files (passports, tax returns, bank statements, password vaults), and I didn't want it breaking shared folders or app-synced folders like Colab and Google AI Studio.

So I gave it a strict set of guardrails, had it audit everything read-only first, and then got it to leave an `AGENTS.md` file in my Drive root with all the new Folder IDs so any future agent knows where things belong.

A lot of you asked how I did it, so here’s the prompt (and the exact steps). You can paste it straight into Antigravity, Claude Code, Codex, Cursor, or any agent you have connected to Google Drive.

## Give this to your agent

Copy the prompt below and paste it into your agent once Google Drive is connected. Swap the highlighted `[BRACKETS]` for your own preferences first.

Send it as-is: it tells the agent to audit read-only and ask you a few quick questions before it moves, renames, or trashes a single file.

```prompt title="Clean up and organize your Google Drive"
I want you to organize my Google Drive cleanly and safely. Do NOT move, rename, or delete anything yet. Start with a read-only metadata audit and come up with a plan first.

Hard safety rules:
1. Deduplicate WITHOUT reading file contents. Use metadata only (exact byte size + MIME type + filename/timestamps). Note that native Google Docs/Sheets/Slides often report a placeholder size of 1024 bytes across completely different files. Never auto-trash Google Workspace docs based on size alone.
2. Do NOT touch shared folders (leave them and their contents completely untouched so collaborator permissions never break).
3. Do NOT touch app-managed or synced folders at root (like Google AI Studio, Colab Notebooks, Gemini Gems, Play Books Notes, Saved from the Google app, or [ANY OTHER SYNCED FOLDERS YOU USE]).
4. Keep self-contained submission bundles (like visa packets, tax packs, or [CLIENT/PROJECT BUNDLES]) intact: don't strip copies out of them.
5. NEVER permanently delete anything or empty Trash. Move confirmed junk (.DS_Store, Thumbs.db) and exact binary duplicates to Trash only, and keep a local JSONL rollback log of every file ID, original name, and original parent folder.

For same-name files with different byte sizes (likely older drafts/versions):
- Keep the newest version in the main category folder and archive older copies into `99_Review_and_Archive/Old_Versions/`.

For descriptive naming:
- [CHOOSE ONE:
  Option A (Strict zero-read): Rename readable files from metadata only, and put opaque/Untitled files into `99_Review_and_Archive/Needs_Naming/`.
  Option B (Hybrid, what I used): Never read sensitive/personal files (password vaults, IDs, passports, bank/tax/medical/visa docs). Only inspect the title/first ~200 characters of non-sensitive `Untitled` or opaque work/project docs so you can give them clean, searchable names like `YYYY-MM-DD - Topic - Description`.]

Before executing anything:
- Run a full read-only metadata audit of My Drive.
- Tell me what you found (loose root files, shared folders, app folders, duplicate groups, opaque files).
- Propose a clean numbered top-level folder taxonomy (`01_` through `08_` plus `99_Review_and_Archive/`) tailored to what is actually in my Drive.
- Ask me any clarifying questions and wait for my explicit approval before making any changes.

After I approve and you finish organizing:
- Verify 0 loose files remain in root, retry any transient API rate-limit errors, and verify all shared folder permissions are 100% unchanged.
- Upload an `AGENTS.md` file (`text/markdown`) to my Drive root documenting the hard guardrails, protected folders, naming conventions, and every category folder along with its exact Google Drive Folder ID so any future AI agent knows where files go in 1 call.
```

<!-- SKILL LINK PLACEHOLDER: once the packaged skill folder (skill/gdrive-organizer/) is on GitHub, add a link to it in the note below. -->

> **Want the full packaged skill too?** I also bundled this workflow (`SKILL.md`, a cross-platform read-only Node.js audit script, a folder taxonomy blueprint, and an `AGENTS.md` template) into a reusable **`gdrive-organizer`** skill folder you can drop into `.gemini/config/skills/` (in your home folder) or `.agents/skills/`.

## What you need

- An AI coding agent connected to your Google Drive (I used **Antigravity** with the built-in `/gdrive` plugin, which splits commands into `readonly` and `mutate` namespaces; any agent with a Google Drive CLI or MCP server works too).
- About 2 minutes after the initial scan to review the proposed folder layout and answer 4–5 quick guardrail questions.
- Optional: The `gdrive-organizer` skill folder if you want the reusable `SKILL.md` + `audit-drive.mjs` helper script instead of pasting the prompt.

## Steps

1. Connect Google Drive to your agent and confirm it can list your root folder read-only.
2. Copy the prompt above, fill in the brackets (especially whether you want **Option A: Strict zero-read** or **Option B: Hybrid renaming**), and send it.
3. Wait for the agent's read-only audit and proposed plan. Check the list of **Shared folders** and **App-managed folders** it found so nothing important gets moved.
4. Confirm your preferences (e.g. "don't touch shared folders, go with Hybrid renaming, go ahead").
5. Let it create the folders, trash confirmed exact duplicates, archive older drafts, move loose files, rename opaque docs, and verify every shared folder's permissions.
6. Check `My Drive / AGENTS.md` once it finishes. Next time you point *any* agent at your Drive, just tell it: *"Read `AGENTS.md` in my Drive root first."*
7. At your own pace, glance through `99_Review_and_Archive/` (`Needs_Naming/`, `Empty_or_Scratch/`, `Old_Versions/`) and empty Drive Trash whenever you're ready.

## Result

My Drive root went from **337 loose files** and 31 mixed folders down to **0 loose files** and 20 tidy top-level folders (9 numbered categories, 6 untouched shared folders, and 5 untouched app-managed folders).

<!-- MEDIA PLACEHOLDER: reorganized Drive root. Run `python3 scripts/builds.py images gdrive-organizer frame_0500.png` (from trailer_frames/), then replace this comment with:
![Google Drive root after the cleanup: numbered category folders, the untouched shared and app folders, and AGENTS.md.](img/frame-0500.webp "My Drive root after the cleanup.")
Check the real file name the images command prints. -->

Here's the exact breakdown from the final verification audit:

- **337 → 0** loose files left in root
- **73** exact binary duplicates and `.DS_Store` files safely moved to Trash (0 content read, 30-day recovery intact)
- **98** cryptic or `Untitled` files given clean, searchable names (like `Untitled document` → `2026-09-06 - SHIP Framework - Video Script` and `PRD.md` → `Redo AI - PRD v2.1.md`)
- **17** older file versions archived cleanly into `99_Review_and_Archive/Old_Versions/`
- **13** confirmed blank/1-word scratch files isolated in `Empty_or_Scratch/`
- **15** unread personal PDFs/videos placed safely in `Needs_Naming/` for me to check later
- **6 / 6** shared folders verified with 100% identical collaborator permissions

The unexpected favourite part is **`AGENTS.md` in the Drive root**. Because it lists every category and its exact Google Drive Folder ID (plus all the "do not touch" rules), any agent I connect later (Antigravity, Claude Code, Codex, or Cursor) knows where to file new docs in a single API call instead of dumping them back into root.

<!-- MEDIA PLACEHOLDER: AGENTS.md Quick-Look sheet. Run `python3 scripts/builds.py images gdrive-organizer frame_0620.png` (from trailer_frames/), then replace this comment with:
![The AGENTS.md file in the Drive root, open in Quick Look, listing the guardrails and each category folder.](img/frame-0620.webp "The AGENTS.md file any future agent reads first.")
Check the real file name the images command prints, and that no real Folder IDs or private file names are visible in the image. -->
