---
name: rp-export
description: >-
  Use this skill whenever the user runs `[export]`, `[download]`, `[đóng gói]`,
  `[export mẫu]`, `[export clean]`, `[export share]`, or `[export truyện]` to
  package the roleplay workspace into a downloadable `.zip` archive (full backup
  or clean shareable world kit) or a readable story file, complete with hidden
  `.agents/` skills and a clickable file link.
---

# Roleplay Export, Backup & Share Packaging Protocol

This skill packages the active roleplay workspace into a clean, verifiable archive inside `exports/` and returns a clickable `file:///` link so the user can download, back up, move devices, or share with friends.

---

## 1. Export Modes

| Command | Mode | What Is Included |
| :--- | :--- | :--- |
| `[export]` / `[download]` / `[đóng gói]` | **Full Backup (Default)** | Entire workspace: `GEMINI.md`, `HUONG_DAN.md`, `.agents/`, `database/`, and live `memory/` (all saves & NPC memories). **Excludes** `exports/`, `.git/`, and existing `*.zip` files. |
| `[export mẫu]` / `[export clean]` / `[export share]` | **Shareable World Kit** | `GEMINI.md`, `HUONG_DAN.md`, `.agents/`, and populated `database/` (world, characters, NPC profiles, auxiliary rules), **WITHOUT** personal playthrough history in `memory/` (stages clean blank `memory/` templates so recipients start fresh on Day 1). |
| `[export truyện]` / `[export story]` | **Story Digest (`.md`)** | Generates a single clean Markdown chronicle inside `exports/` combining `memory/timeline.md`, `memory/relationships.md`, and `memory/story_log.md` for easy reading or sharing. |

> **Pre-Export Tip:** In Full Backup mode, if the user has unsaved turns in the active chat, offer or run a quick checkpoint save (`rp-memory`) first if they haven't saved yet, or state clearly that the archive reflects the latest saved files on disk.

---

## 2. Packaging Procedure (Guaranteeing `.agents/` Is Included)

1. **Create `exports/`** at the workspace root if it does not exist.
2. **Generate a clean timestamped filename:**
   - Full Backup: `exports/<workspace_name>-backup-YYYYMMDD-HHMM.zip`
   - Clean Share Kit: `exports/<workspace_name>-share-YYYYMMDD-HHMM.zip`
   - Story Digest: `exports/<workspace_name>-story-YYYYMMDD-HHMM.md`
3. **Never skip hidden folders (`.agents/`):**
   - On **Windows (PowerShell 5.1)**, do **NOT** use wildcard `Compress-Archive` (which can skip `.agents/`). Use `.NET` `System.IO.Compression.ZipFile` by staging a clean temporary copy (excluding `exports/`, `.git/`, and `*.zip`), zipping the staged folder with `[System.IO.Compression.ZipFile]::CreateFromDirectory(...)`, verifying every entry inside the zip, and deleting the temporary staging folder.
   - On **macOS / Linux**, use Python `zipfile` or `zip -r` with explicit exclusion of `exports/*` and `.git/*`.
4. **In `[export mẫu]` / `[export clean]` mode:**
   - Copy `GEMINI.md`, `HUONG_DAN.md`, `.agents/`, and `database/` into the temporary staging directory.
   - Create clean blank starter files inside staged `memory/` (`timeline.md`, `current_scene.md`, `relationships.md`, `story_log.md`, `style_anchors.md`, `npcs/_template.md`) while keeping any initial `Current Time/Date` or starting pronoun defaults if helpful (strip all played diary logs and personal scene history).
   - Zip the staged folder, verify entries, then delete the staging folder.

---

## 3. Mandatory Verification & Output
After creating the archive:
1. List and verify the zip entries (confirming `.agents/skills/` and all intended files are present, and no recursive `exports/*.zip` was included).
2. Reply concisely in Vietnamese with:
   - **Clickable `file:///` link** to the created `.zip` (or `.md`) file.
   - Total file count and file size.
   - Clear confirmation of the mode used (Full Backup vs. Clean Share Kit vs. Story Digest).
