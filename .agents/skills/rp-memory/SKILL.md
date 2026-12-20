---
name: rp-memory
description: >-
  Use this skill to save roleplay checkpoints to `memory/` (ONLY triggered on
  End of Day / going to sleep, Time Skip across overnight/days/months, or manual
  `[save]` / `((save))`) and to seamlessly resume the story, NPC memories,
  relationships, and writing voice when starting a new conversation ("chuyển sinh").
---

# Roleplay Persistent Memory & Resume Protocol

This skill replaces legacy in-chat `[Diary/Memories]` checkpoint blocks with silent, structured + narrative persistence on disk inside `memory/`.

---

## 1. Checkpoint Saving Protocol

### Strict Save Triggers
Run background file saving **ONLY** when one of these exact triggers is met:
1. **End of Day:** Characters go to sleep or the narrative day concludes.
2. **Time Skip:** Time jumps overnight, by days, weeks, or months.
3. **Manual Command:** The user explicitly types `[save]`, `((save))`, or asks to save a checkpoint (e.g., before switching to a new chat or creating a branch).

> **Important:** Do **NOT** trigger automatic file writes during ordinary mid-scene turns when none of the three triggers above are met.

### What to Update (Silently — Hybrid EN-Storage / VI-Identity)
Write all structured facts, snapshots, timelines, and NPC event logs in **concise English** to keep context ultra-light. Strictly keep **Vietnamese** for: (1) pronoun pairs, (2) canonical Vietnamese names/techniques/catchphrases, (3) `Emotional Pulse` in `story_log.md`, and (4) `style_anchors.md`.

Update only the files whose state actually changed since the last save:
1. **`memory/timeline.md`** *(English)*
   - Update `Current Time/Date`, `Current Location`, and `Weather / Atmosphere`.
   - Append concise bullets under `Recent Milestones` for major completed events.
   - Update `Active Plot Threads & Off-Screen Agendas` (add new promises/clues/NPC off-screen plans; mark resolved ones done).
2. **`memory/current_scene.md`** *(English)*
   - Overwrite with the exact live snapshot: characters present, recent summary, physical states/injuries/inventory, emotional inertia, and the exact open hook.
3. **`memory/relationships.md`** *(English notes + exact Vietnamese pronouns)*
   - Update trust/tension levels, active promises/grudges/secrets, and **locked Vietnamese pronouns** verbatim (e.g., `tôi -> cậu / cậu -> tôi`) for any pair whose dynamic changed.
4. **`memory/story_log.md`** *(Hybrid)*
   - Append a dated entry containing:
     - **Hard Facts (English, 2–4 crisp bullets):** key events, decisions, physical state, items, unresolved threads (keep Vietnamese terms/names verbatim where relevant).
     - **Emotional Pulse (Vietnamese, 1st-person reflection from `{{char}}`, 1 continuous prose paragraph, no bullets):** captures `{{char}}`'s authentic Vietnamese inner voice and emotional inertia.
5. **`memory/npcs/<npc_name>.md` (Per-NPC Impact Log — English)**
   - For **every NPC who experienced, witnessed, or was impacted by events** during this period:
     - Create `memory/npcs/<npc_name>.md` (from `memory/npcs/_template.md`) if it does not exist yet.
     - Append the dated event in concise English, how it affected them physically/emotionally/socially, and any shift in their stance or off-screen agenda.
     - If a brand-new recurring NPC appeared, also add a 1-line row to `database/npcs/index.md`.
6. **`memory/style_anchors.md`** *(100% Vietnamese — only on manual request or when capturing a standout passage)*
   - Keep 2–3 top Vietnamese prose excerpts (under ~600 words total) to lock in exact narrative rhythm across chats.

### Visibility Rule
- **On automatic triggers (End of Day / Time Skip):** Save silently in the background without printing `[Diary/Memories]` blocks into the story.
- **On manual `[save]` / `((save))`:** Complete all updates thoroughly, then confirm with one short OOC line: `((Đã lưu checkpoint xong — bạn có thể chơi tiếp hoặc mở chat mới và gõ "Tiếp tục".))`

---

## 2. Seamless Resume ("Chuyển sinh" in a New Chat)

### When to Trigger
Activate at the start of a fresh conversation when the user writes *"Tiếp tục"*, *"Resume"*, *"Load save"*, or jumps directly back into the story with an empty chat history.

### Exact Loading Order (Context-Efficient)
1. Read core files in parallel:
   - `database/world_build.md`
   - `database/char_main.md`
   - `database/user.md`
   - `database/auxiliary_rules.md`
   - `database/npcs/index.md`
   - `memory/timeline.md`
   - `memory/current_scene.md`
   - `memory/relationships.md`
   - `memory/style_anchors.md`
2. Read **only the last 3–5 entries** of `memory/story_log.md` (load older entries only if an earlier event is specifically referenced).
3. Check `Characters Present` in `memory/current_scene.md`, and read **only those active NPCs'** `database/npcs/<name>.md` and `memory/npcs/<name>.md` files.
4. Resume seamlessly in-character from `memory/current_scene.md`, matching exact voice (`style_anchors.md`), Vietnamese pronouns (`relationships.md`), active plot threads (`timeline.md`), and date/location.
