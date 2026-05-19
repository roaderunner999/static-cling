# Changelog

All notable changes to Static Cling will be documented here. Versions follow
the order they shipped, with the most recent at the top.

Static Cling does not strictly follow [semver](https://semver.org/) — the
version number is a build counter that increments with each shipped change,
not a contract about API stability. There is no public API; this is one HTML
file you run locally.

---

## V3.19.9 — 2026-05-19

### Changed
- **Alex talks; Claude Jr. retires.** The over-the-head bubble visual added in V3.19.8 shifted the conceit — bubble-with-tail-pointing-down reads as "Alex thinking," not "Junior texting from below." Went with it.
- Bubble system rebuilt with five categories: special-floor milestones, floor-arrival climbing flavor (random pool of ~30 lines), token milestones (25K/50K/100K/200K input), cost milestones ($0.50/$1/$5/$10), save reminders (10+ turns), cache-stale warnings.
- Template engine — `{TIME}`, `{INPUT_TOKENS}`, `{COST}`, `{FLOOR}`, `{TURN_COUNT}` substituted at fire time. `{TIME}` reads the user's live wall-clock.
- 90-second cooldown between any two bubbles. Save reminder gets an additional 5-minute internal cooldown.
- Anti-repeat memory per pool — last 3 lines tracked, can't be re-picked.
- All bubbles emoji-free (Walter's preference). Theme-aware: cream/navy in light, light-cyan/dark in dark.

---

## V3.19.8 — 2026-05-19

### Fixed
- **Phone bubbles now follow Alex up the building.** Previously pinned to the top of the panel, visually disconnected when Alex was low on the wall. Bubble's `top` is now set every frame to `headY - bubbleHeight - 14` so it hovers above his head with a speech-tail pointing down at him.
- **"Balanced" web search now informs the model the tool exists.** Previously: balanced mode attached `web_search` tool to the API request but added no system-prompt directive. Haiku 4.5 wouldn't reach for it. Added a brief informative directive — same default-judgment stance, just no longer secret.

### Changed
- Bubble visual: cream background with navy outline + drop shadow instead of solid filled navy; 12px font; 3px white halo; CSS speech-tail.

---

## V3.19.7 — 2026-05-19

### Added
- **Prompt caching.** System prompt sent as blocks array with `cache_control: { type: 'ephemeral' }`. The largest content block in the last user message also gets cache_control if ≥ 1024 chars. Cached content costs ~10% of normal input rate. Activity row shows live cache stats: `Cache: 47,392 read · 0 wrote`.
- **Attached text files render as cards.** Drag in `index.html` → user message shows `📎 index.html · 12.4 KB · 412 lines · ▸ view` instead of dumping the full body into the chat scroll. Click to expand/collapse. Full file content still goes to the API (cached).

### Fixed
- **Data island corruption.** Saved-archive reader was doing `payload.replace(/\\u003c/g, '<')` *before* `JSON.parse()`, corrupting string values that legitimately contained the text `\u003c` (e.g. source code with unicode escapes). Walter's 16.8 MB archive failed at char 757,674. `JSON.parse()` already decodes `\u003c` natively. Removed the redundant unescape.

---

## V3.19.6 — 2026-05-19

### Fixed
- **claude.ai HTML page-saves work in Convert (Clean) again.** V3.18.9 added a detector for claude.ai page-saves on the (incorrect) assumption they were always empty React shells. Walter dragged a 2.18 MB save that had 250 KB of real conversation in it. Reversed the logic: always try the extractor; only show the "not recoverable" message if extraction yields nothing.

---

## V3.19.5 — 2026-05-19

### Fixed
- **MODEL tile updates instantly on TURBO flip.** Bug: clicking TURBO changed `cfg.model` to Opus 4.7 correctly, but the tile kept displaying whichever model was last API-verified (e.g. Haiku 4.5) until the next message went out. Made TURBO look broken when it wasn't. `refreshModelBadge()` now uses `cfg.model` as display source; `verifiedModel` only controls the ✓/⚠ indicator.

---

## V3.19.4 — 2026-05-19

### Changed
- **Real Taipei 101 silhouette.** Rebuilt `_drawBuilding()` from architectural anatomy:
  - Antenna spire ~4% of height
  - Crown mount ~4-9%
  - **8 pagoda-style trapezoidal tiers** stacking 9-73%, each flaring outward at top by ~6%
  - Truncated-pyramid pedestal base 73-95%
  - Ring bands at every tier boundary
- Color shifted from V3.18's deep navy `#1a3a5e` to pale celadon teal: `#9bb8b5` → `#7fa39e` → `#688a85`. Real glass curtain wall color.

---

## V3.19.3 — 2026-05-18

### Added
- **🎤 Sam Kinison personality archetype.** Desert-prophet stand-up structure: setup, build, ONE all-caps scream-burst per response, land back into quiet wisdom. Constraints prevent the scream on technical/coding/factual responses.

### Changed
- Climber hidden by default. Fresh installs open to a clean full-width chat surface; opt in via Settings → Show Climber.

### Fixed
- Floor label cutoff — `.climber-foot` now uses `flex-shrink:0` + `min-height:32px`.
- Claude Jr. phone bubbles were invisible in light mode (cream-on-cream with thin border). Rebuilt with filled navy background + white text + halo + scale-in animation.

---

## V3.19.2 — 2026-05-18

### Added
- **Character picker on the empty-state screen.** 4×2 grid of clickable archetype tiles. Click to switch personality without opening Settings. Custom expands a textarea pre-filled with the saved prompt.

---

## V3.19.1 — 2026-05-18

### Changed
- TURBO sublabel restored ("SPEED"). Renamed "Transmission" → "Speed" — cleaner, matches the cluster tile rhythm.

---

## V3.19 — 2026-05-18

### Changed
- **TURBO button replaces MANUAL/AUTO.** Renamed AUTO → TURBO, gave it copper glow + pulsing halo + ⚡ icon when engaged. Same snapshot-and-restore mechanics underneath: clicking TURBO snapshots current settings, applies Opus 4.7 + Extended Thinking + Web Search bundle. Click again to restore.

---

## V3.18.9 — 2026-05-18

### Added
- **claude.ai save detector** (later revised in V3.19.6). Matches `data-build-id` on `<html>` + `claude-ai/v2/assets` + `manifest.json` reference. Initially refused to extract; corrected in V3.19.6 to always try extraction first.

---

## V3.18.8 — 2026-05-18

### Added
- **HTML file chooser modal.** Drag-drop an `.html` and a 4-button chooser appears: Convert to Clean / Load as conversation / Attach to message / Cancel. Peeks first 4 KB to detect Static Cling archive markers and adjusts hint text accordingly.

---

## V3.18.7 — 2026-05-18

### Removed
- Per-million-token rate display on MODEL tile (V3.18.5 cosmetic experiment). Walter: *"not pretty really there."* Pulled.

---

## V3.18.6 — 2026-05-18

### Fixed
- Collapsed-default activity row setting was being silently overridden by an earlier auto-expand-on-reasoning behavior.

---

## V3.18.5 — 2026-05-18

### Added
- **Haiku 4.5 compatibility.** Anthropic's API now requires tools to declare `allowed_callers: ['direct']` for models without programmatic tool calling. Haiku 4.5 was rejecting every request with HTTP 400. Added the declaration. Sonnet/Opus support both modes; the explicit declaration is a no-op for them.

---

## V3.18.1 — V3.18.4 — 2026-05-17 / 2026-05-18

### Changed
- Climber calibration across four sub-versions:
  - **V3.18.4** — Continuous slow vertical (instead of jump-then-settle); lateral drift across the building face; three-tier limb cycle scaled to motion.
  - **V3.18.3** — Fixed session-restore catch-up bug — `setClimberFloor()` was called before the climber script loaded.
  - **V3.18.2** — Climber hugs chat edge (not viewport edge). Threshold dropped to 1200px viewport. Claude Jr. phone bubbles introduced.
  - **V3.18.1** — Initial calibration pass.

---

## V3.18 — 2026-05-17

### Added
- **🧗 The Honnold climber.** The namesake feature. Canvas-rendered Alex Honnold climbing a stylized Taipei 101 in the right rail. 60fps state machine ported from the original Static Cling V11. Climbs one floor per user turn, max 30 floors to summit. Theme-aware sprites (cream + navy tower in light; cyberpunk cyan in dark). Power-aware: `requestAnimationFrame` pauses when tab is backgrounded. Opt-out via Settings → Show Climber.

---

## V3.17 — 2026-05-16

### Added
- **🎭 Character Profile foundation.** Settings → "🎭 Character Profile" section with three controls:
  - **Name** — call your assistant whatever you want
  - **Archetype** — dropdown with seven flavors (Default Claude, Helpful Grandmother, Stoic Computer, Patient Teacher, Sharp Detective, Soft Companion, Playful Kid) + Custom
  - **Custom Personality** — textarea revealed when Custom is selected
- Personality directives are light-touch system-prompt injections — character paint, not lobotomy.

---

## V3.16 — 2026-05-16

### Added
- Activity row default — user-controllable: should the streaming activity row (Sending → Thinking → Reasoning → Drafting → Done) be collapsed or expanded by default?

---

## V3.15 — 2026-05-15

### Added
- **Time awareness.** Inject user's local wall-clock time into system prompt every turn. Claude can answer "what time is it" without needing a tool call. ~80 chars per turn.

---

## V3.14 — 2026-05-15

### Added
- **Long text display mode** — three modes for handling text chunks over a threshold: collapsible card, always-expanded, or fully inline.

---

## V3.13 — 2026-05-15

### Added
- **Enter key behavior toggle.** Enter-sends vs Enter-newline (Ctrl-Enter sends) as a Settings option. Default matches claude.ai.

---

## Earlier versions

Pre-V3.13 history exists in the original V11 prototype and intermediate builds. Those versions added the cluster of stats tiles, the save/load/clean/seed export formats, the personality system foundation, web search integration, extended thinking, custom layouts, and dozens of smaller refinements. They are not documented here in detail — the intensive iteration arc that produced the current code starts at V3.13.

---

<p align="center">
  <i>20+ versions in 7 days. Each shipped on its own. None rolled back into "v3.18 patch 4 hotfix 2."</i>
</p>
