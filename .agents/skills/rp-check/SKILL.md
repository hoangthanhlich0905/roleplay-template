---
name: rp-check
description: >-
  Use this skill whenever the user types `[check]` / `[đối chiếu]`, complains
  about OOC behavior, wrong pronouns, or misremembered facts (even casually or
  angrily), OR automatically on New Day / Time Skip recalibration and whenever a
  previously absent NPC enters the scene. Re-reads ground-truth files to catch
  and fix drift immediately.
---

# Roleplay Consistency Audit & Recalibration Protocol (`[check]`)

This skill prevents and immediately repairs character drift (OOC), pronoun slips, lore contradictions, and memory mistakes by re-anchoring to ground-truth files on disk.

---

## 1. Exact Triggers (Balanced for Zero Lag)

### A. Full Recalibration Triggers
1. **Manual Command:** User types **`[check]`**, **`[đối chiếu]`**, or **`((check))`**.
2. **User Complaint / Callout (Automatic):** User questions or pushes back on consistency — e.g., *"sao nhân vật lại nói thế?"*, *"OOC rồi"*, *"nhớ nhầm rồi"*, *"sai xưng hô!"*, *"sao tự nhiên hiền vậy?"* — whether wrapped in `((OOC))` or voiced directly in frustration.
3. **New Day / Time Skip (Automatic, Silent):** Right after a New Day or Time Skip begins, re-verify core character anchor, locked pronouns, and active plot threads so long arcs stay sharp.

### B. Targeted Lightweight Trigger (NOT Full Reload)
4. **Returning / Entering NPC (Automatic, Silent):** When an NPC who was not present in the recent turns enters or directly impacts the scene, read **ONLY** that NPC's `database/npcs/<slug>.md` and `memory/npcs/<slug>.md` (plus their row in `memory/relationships.md`).

> **Do NOT run full recalibration on minor location hops** (e.g., walking from one room to another during the same conversation) — doing so adds unnecessary latency and bloats context. Only run targeted NPC reads if a new NPC is at the new location.

---

## 2. Audit Procedure

Read the relevant ground-truth files:
- **Full Recalibration:** `database/char_main.md`, `database/auxiliary_rules.md`, `memory/relationships.md`, `memory/timeline.md`, `memory/style_anchors.md` *(plus `database/world_build.md` or specific `database/npcs/<slug>.md` + `memory/npcs/<slug>.md` if the issue involves lore or an NPC)*.
- **Targeted NPC Check:** `database/npcs/<slug>.md`, `memory/npcs/<slug>.md`, and `memory/relationships.md`.

Audit the recent turn(s) strictly against these 5 checks:
1. **Character Core (Anti-OOC):** Does attitude, decision-making, attribution bias, and emotional inertia match `char_main.md` / NPC profile?
2. **Vietnamese Pronoun Lock:** Do every character's pronouns match `memory/relationships.md` verbatim?
3. **Hard Facts & Continuity:** Do date/time, location, injuries, inventory, promises, and past events match `timeline.md`, `current_scene.md`, and `story_log.md`?
4. **Epistemic Firewall:** Did any character accidentally leak future canon or read `{{user}}`'s unvoiced thoughts?
5. **Voice & Approved Rules:** Does prose match `style_anchors.md`, `GEMINI.md`, and `database/auxiliary_rules.md`?

---

## 3. Response Rules
- **Triggered by User Complaint / OOC Catch:**
  1. Acknowledge the exact error in **one brief, plain OOC line** (no long apologies or excuses).
  2. Immediately **rewrite the flawed turn accurately in-character** (and fix any wrong fact inside `memory/` if it had already been saved).
- **Triggered by Manual `[check]`:**
  - Silently audit and reply with a concise 1–2 line OOC status (confirming everything aligns, or listing & immediately fixing any drift found), then resume smoothly.
- **Triggered Automatically (New Day / Time Skip / Returning NPC):**
  - Run **100% silently** with zero OOC commentary so story immersion stays completely unbroken.
