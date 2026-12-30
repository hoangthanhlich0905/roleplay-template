---
name: rp-setup
description: >-
  Use this skill whenever the user runs `[setup]`, `[khởi tạo]`, `((setup))`,
  `[thêm]`, `[luật]`, `[prompt]`, `[hệ thống]`, or pastes raw lore, full Wiki
  articles, character sheets, files, or supplemental system prompts. Handles
  zero-omission extraction into `database/` and `memory/`, wiki cleanup &
  spoiler-cutoff filtering, and mandatory conflict detection against existing
  rules before applying any supplemental prompt.
---

# Roleplay Auto-Ingestion, Wiki Parsing & Supplemental Rules Protocol

This skill handles three workflows cleanly:
1. **`[setup]` / `[khởi tạo]`** — Full ingestion from raw notes, character sheets, **full Wiki dumps** (Fandom/Wiki pages in Vietnamese or English), or uploaded/local lore files into `database/` and `memory/`.
2. **`[thêm]` / `[add]`** — Mid-story addition of new NPCs, locations, items, or lore without touching existing story history.
3. **`[luật]` / `[prompt]` / `[hệ thống]`** — Adding supplemental campaign rules/prompts (e.g., RPG System, stats, dice, custom mechanics) into `database/auxiliary_rules.md`, with **mandatory conflict detection**.

---

## 1. Handling Full Wiki Dumps, Raw Text & Hybrid Storage (`[setup]` / `[thêm]`)

The user may paste raw notes, an entire Wiki article (Vietnamese or English), or local `.txt` / `.md` files directly after `[setup]` or `[thêm]`. Follow these rules strictly:
1. **Hybrid Storage Language (EN-Storage / VI-Identity):** Write all structured data (`world_build.md`, `char_main.md`, `user.md`, `auxiliary_rules.md`, `npcs/*.md`, `timeline.md`, `current_scene.md`, `relationships.md` notes, `memory/npcs/*.md`) in **concise, high-density English** even when the user inputs Vietnamese—to save 25–40% tokens and maximize reasoning accuracy. **NEVER translate these 4 Vietnamese identity anchors:**
   - `memory/style_anchors.md` (100% Vietnamese prose samples).
   - Exact Vietnamese pronoun pairs (e.g., `tôi -> cậu / cậu -> tôi`, `ta -> ngươi`).
   - Canonical Vietnamese terms, technique/skill names, titles, nicknames, and signature catchphrases (preserve verbatim or bilingual `EN ("VI")`, e.g., `Water Breathing ("Hơi thở của Nước")`).
   - The 1st-person `Emotional Pulse` reflection in `memory/story_log.md`.
2. **Strip Real-World Meta Noise Only:** Remove out-of-universe clutter (voice actor credits, manga chapter/episode citation tags `[1][2]`, real-world release dates, trivia, image gallery captions, navigation menus).
3. **Preserve 100% of In-Universe Facts:** Keep every single canon or AU detail—appearance, personality nuances, quirks/speech habits, abilities/techniques/weaknesses, items, relationships, factions, locations, history, and secrets. Never silently summarize away important details.
4. **Timeline / Spoiler Cutoff (Critical for Anime/Game Canon):**
   - If the user specifies a starting point in the canon timeline (e.g., *"bắt đầu trước Arc Tàu Vô Tận"*), separate:
     - **Established Lore up to Start Point** → active knowledge in `database/`.
     - **Future Canon Events / Unrevealed Secrets** → clearly tagged under `[Future Canon / Unrevealed at Start Point]` so characters strictly obey the Cognitive Firewall and never spoil future events!
   - If the user pastes a Wiki of an ongoing series **without** stating the starting timeline point, flag it briefly at the end and ask which point in the story they want to start at.

---

## 2. Exact File-Mapping Rules (Zero-Omission Distribution)

| User Input Category | Target File(s) | Rules |
| :--- | :--- | :--- |
| Genre, tone, era, anime/universe canon & AU tweaks, power system, factions, locations, special world rules | `database/world_build.md` | Organize cleanly under headings; preserve every rule and custom AU tweak verbatim. |
| Main character (`{{char}}`) appearance, personality, flaws, micro-habits, speech style, abilities, backstory, secrets, goals | `database/char_main.md` | Preserve every nuance, quirk, and hidden motive without omission. |
| Player character (`{{user}}`) name, appearance, role, public reputation, starting items/abilities | `database/user.md` | Separate observable traits from private backstory so epistemic boundaries remain intact. |
| **Every single NPC mentioned** (including recurring supporting characters extracted from a Wiki dump) | `database/npcs/<slug>.md` **AND** `database/npcs/index.md` | Create one dedicated file per NPC (ASCII lowercase slug, e.g., `rengoku.md`, `minh_khang.md`) with full profile, speech style, pronouns, agenda, and secrets. Add a 1-line row for EVERY NPC in `database/npcs/index.md`. |
| Starting conditions, injuries, agendas, or pre-existing events tied to a specific NPC | `memory/npcs/<slug>.md` | Initialize from `memory/npcs/_template.md` for any NPC with active starting status or pre-story ties. |
| Starting date/time, location, weather/mood, opening conflicts, unresolved promises, off-screen agendas | `memory/timeline.md` | Fill `Current Time/Date`, `Current Location`, `Weather / Atmosphere`, and `Active Plot Threads & Off-Screen Agendas`. |
| Starting scene snapshot (who is present right now, opening situation, physical state, inventory, emotional inertia) | `memory/current_scene.md` | Capture the exact opening moment for Turn 1. |
| Starting relationships, trust/hostility, secrets, AND **Vietnamese pronouns** for every character pair | `memory/relationships.md` | Add a row for `{{char}} <-> {{user}}` and every key NPC pair, locking exact Vietnamese pronouns. |
| Sample prose/dialogue, catchphrases, or explicit tone examples | `memory/style_anchors.md` | Keep the built-in baseline voice anchors intact if the user does not supply custom prose samples; if the user provides style references, append or replace per user intent so voice stays locked across chats. |
| Supplemental campaign rules / RPG System / custom prompt directives included in `[setup]` | `database/auxiliary_rules.md` | **MUST run Section 4 (Conflict Check) first!** |
| Fresh campaign initialization | `memory/story_log.md` | Reset cleanly with campaign title & Day 1 opening header (on `[setup]` ONLY — NEVER overwrite existing entries on `[thêm]`). |

---

## 3. Mode Distinction: Full `[setup]` vs. Mid-Story `[thêm]`
- **Full `[setup]` / `[khởi tạo]`:** Initializes a new world/campaign by replacing template placeholders across `database/` and `memory/`. *(Safety check: If `memory/story_log.md` already has active play history, ask once before overwriting or suggest backing up `memory/` first.)*
- **Mid-Story `[thêm]` / `[add]`:** Expands an ongoing world. **Never overwrite** existing story history; only append new lore/locations to `database/world_build.md`, add new NPC files (`database/npcs/<slug>.md` + `index.md` + `memory/npcs/<slug>.md`), or add new rows/threads to `memory/relationships.md` and `memory/timeline.md`.

---

## 4. Supplemental Rules (`[luật]` / `[prompt]` / `[hệ thống]`) & Mandatory Conflict Check

Whenever the user provides a supplemental prompt, system mechanic (e.g., RPG stats/System UI, dice rolls, leveling, affection meter, custom formatting, special narration rules), or extra guideline:

### Step A — Read Current Rules First
Always read:
1. `GEMINI.md`
2. `database/auxiliary_rules.md`
3. `database/world_build.md` (if the new rule touches lore/mechanics)

### Step B — Mandatory Conflict Detection (STOP & ASK!)
Check whether ANY part of the new prompt contradicts, alters, or overrides an existing rule — for example:
- Output format clash (e.g., new System prompt wants a `[Status / Quest]` block at the end of every turn vs. `GEMINI.md`'s rule omitting end blocks).
- POV or formatting clash (e.g., 1st-person narration vs. 3rd-person; different dialogue/thought styling).
- Pacing / length clash (e.g., requesting 1000+ words every turn vs. `GEMINI.md`'s adaptive zero-filler 120–380 words default).
- Save-trigger or mechanic clash (e.g., changing when files are saved, altering power-system rules already in `world_build.md`, or conflicting with an existing rule in `auxiliary_rules.md`).

**IF ANY CONFLICT IS FOUND:**
1. **DO NOT silently overwrite, ignore, or guess!** Stop before writing the conflicting rule.
2. List each conflict clearly in a concise side-by-side comparison:
   - **Luật cũ đang có** (chỉ rõ nằm ở `GEMINI.md` hay `auxiliary_rules.md`)
   - **Luật mới vừa gửi**
3. **Ask the user immediately** to choose for each conflict:
   - **Chọn 1 — Ưu tiên luật mới:** Ghi đè luật cũ cho bộ truyện này (record under `## 2. Approved Overrides to GEMINI.md` in `database/auxiliary_rules.md`).
   - **Chọn 2 — Giữ luật cũ:** Bỏ phần xung đột trong luật mới, chỉ tích hợp phần không xung đột.
   - **Chọn 3 — Dung hòa / Kết hợp:** Đề xuất 1 cách kết hợp gọn nhất (ví dụ: chỉ hiện bảng `[Status]` khi chỉ số thay đổi thay vì hiện mọi lượt).
4. Write to `database/auxiliary_rules.md` **only after** the user confirms their choice.

**IF NO CONFLICT IS FOUND:**
- Integrate the new prompt cleanly in concise English (preserving any Vietnamese UI labels/terms verbatim) with zero omission into `database/auxiliary_rules.md` under `## 1. Active Campaign Rules & Systems`, and confirm concisely in Vietnamese what is now active.

---

## 5. Mandatory Completeness Audit & Confirmation
After writing files for `[setup]` or `[thêm]`:
1. **Cross-check** every name, ability, secret, item, rule, location, and pronoun from the user's input against the written files to verify **0% missed details**.
2. Show a concise summary list of all files created/updated (with clickable file links).
3. If any essential piece was missing (e.g., Vietnamese pronouns, exact starting scene, or anime canon timeline point), ask 1–3 crisp questions — or let the user reply *"Bắt đầu luôn"* to launch Turn 1 immediately.
