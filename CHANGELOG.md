# Changelog

All notable changes to Static Cling will be documented here. Versions follow
the order they shipped, with the most recent at the top.

Static Cling does not strictly follow [semver](https://semver.org/) — the
version number is a build counter that increments with each shipped change,
not a contract about API stability. There is no public API; this is one HTML
file you run locally.

---

## V3.20.10 — 2026-05-20

### Changed

- **Settings dialog refinements (cosmetic pass, part 2).** V3.20.9 modernized the select chevrons but the rest of the dialog still felt flat. Walter requested four scoped refinements; all four delivered as pure CSS additions — zero markup change, zero JavaScript change, zero functional risk:
  * **Layered drop-shadow on `.modal-card`** — replaced the single hard `var(--shadow-lg)` with a stacked pair (`0 24px 48px -8px rgba(0,0,0,.18)` for the large diffuse glow + `0 4px 16px rgba(0,0,0,.10)` for the closer edge). Dark theme uses higher-opacity variants. The card now reads as floating, not painted on the page.
  * **Subtle hover state on each `.config-row > div` cell** — padding 6px/8px + negative margin -6px/-8px keeps the visible box aligned with the natural grid cell (no layout shift on hover). On hover: `rgba(26,74,122,0.04)` navy tint in light, `rgba(0,229,255,0.05)` cyan tint in dark.
  * **Sans-serif inside form controls** — labels above each control keep their mono HUD font (that's the brand — letter-spaced uppercase Share Tech Mono). The text inside inputs, selects, and textareas now uses the document sans-serif. Long option labels like *"Off — Claude has no clock (default)"* read at a glance instead of being parsed character-by-character; many that used to truncate now fit.
  * **Bigger, rounder modal-footer buttons** — scoped `.modal-body button.btn.btn-sm` rule overrides the compact `.btn-sm` form just inside the Settings drawer: padding bumped to `12px 24px` (was 9/14), border-radius `10px` (was 6), font-size 11px, letter-spacing 2.5px. Save Config / Pick Save File / Recover Last Transcript now have real presence at the bottom.

### Notes

- Other `.btn-sm` buttons elsewhere in the app (conversation panel header, in-message actions) are untouched.
- All changes verified in computed styles + light, hover, and dark theme screenshots. Layout unchanged; every form control still works identically.

---

## V3.20.9 — 2026-05-20

### Changed

- **Settings selects no longer look like Windows 95.** Walter: *"is there anyway to make the config box more beautiful it looks like its from dos 3.1 back in 1990 ,,, i am teassing u claude, the function is beautiful, its just that and the model drop down selectioin look like they are old school."* Pure-CSS cosmetic pass — zero JavaScript change, zero markup change, zero functional risk. The dated look came from the native browser `<select>` rendering: every browser still paints native selects with a chunky 3D chevron in a gray well that's looked the same since the Win95 era. Three CSS rules:
  * `appearance:none; -webkit-appearance:none; -moz-appearance:none` strips the native arrow and well
  * A custom inline-SVG chevron painted in via `background-image`, in the accent color (navy in light, cyan in dark)
  * `:focus` variant rotates the chevron 180° as a subtle affordance for keyboard navigators
- Plus `text-overflow:ellipsis; white-space:nowrap; overflow:hidden` so long option labels truncate gracefully with "…" instead of being chopped mid-letter. Walter was seeing "(defau" cut off in 8+ places before this fix.
- Excluded the invisible `.model-select-overlay` (click-capture layer for the custom model picker tile) so its zero-opacity behavior stays intact.

### Notes

- Verified: 18 selects styled in the Settings modal, value changes still work, change events still fire, theme switching swaps the arrow color cleanly.

---

## V3.20.8 — 2026-05-20

### Added

- **`cfg.showJumpPill: false`** — new Settings option to control the "New messages" pill that appears when scrolled up during a stream. Default OFF.
- Settings dropdown right under "Show Climber": *Off — no pill, just scroll down yourself (default)* vs *On — show pill when scrolled up during streaming*.

### Changed

- Walter: *"i think the pill is annoying but you might like it so, i must trust brother claude, so can we make the default hide that pill and option show if user turns it on in options, thanks."* Walter's the user, his call. The pill (which was helpful for first-timers but felt cluttering in daily use) is now hidden by default.
- Two visibility setters in the auto-scroll path now check `cfg.showJumpPill` before painting the pill: the streaming flash in `autoScrollIfFollowing`, and the scroll-listener show in `attachScrollLockListener`.
- Hide-on-save: if the user turns the pill off while it's currently visible, both `loadCfg` and `saveCfg` hide it immediately instead of waiting for the next scroll event.

### Notes

- Auto-scroll mechanics themselves are unchanged. Follow-mode tracking still toggles based on whether you're near the bottom; content still streams in; `snapToBottom()` still works if anything calls it programmatically. Only the visible pill is gated.
- Existing users get the new default (pill hidden) automatically on first load with V3.20.8 — the cfg spread-merge fills in `false` for any key not present in saved cfg.

---

## V3.20.7 — 2026-05-20

### Changed

- **"New messages" pill repositioned.** Walter: *"if user scrolls up the chat it produces a new message bubble in blue right over the attach button, maybe get the new message alert out of there or? most users know to scroll back down, what do u think?"* The pill was useful but in the wrong place. Was `position:absolute; right:18px; bottom:88px` — pinned to the right corner, directly on top of the 📎 attach button.
- Now `left:50%; bottom:155px; transform:translateX(-50%)` — centered horizontally above the textarea, with 13 px of clean clearance above the textarea's top edge. The claude.ai / Discord / Slack pattern: pill floats centered, every control on either side stays reachable.
- Hover/active/animation transforms compose the X-centering with the Y movement so the pill stays anchored through every state.

### Notes

- Verified at desktop width: pill at x=685-815, attach at x=1174-1220, send at x=1174-1259 — 359 px of horizontal clearance from the right-edge buttons.

---

## V3.20.6 — 2026-05-20

### Added

- **Unfenced-file detection for artifact-out cards.** Smaller models (Haiku 4.5 in particular) often type out file content inline without wrapping it in ```` ``` ```` fences. Extended `splitCodeBlocks()` with three unfenced detectors that run after the fence parser:
  * **HTML** — looks for `<!DOCTYPE html>...</html>` (case-insensitive). `<!DOCTYPE` is essentially impossible to produce by accident in non-HTML.
  * **SVG** — `<svg xmlns="...">...</svg>` standalone, minimum 120 bytes so small inline icons aren't yanked out of prose.
  * **JSON** — top-level `{...}` or `[...]` with balanced-bracket scan, minimum 200 chars, must be >70% of surrounding text and parse cleanly.
- **System-prompt directive** instructing the model to wrap file outputs in fenced code blocks with the language tag. ~80 tokens; cached with the rest of the system prompt.

### Fixed

- Walter's first real test of the V3.20.3 artifact-out cards: dragged in an HTML file, asked Haiku to make a minor edit and return it. Haiku replied with the modified HTML *typed inline as plain text, no code fences* — preamble, then raw `<!DOCTYPE html>...</html>`, then postamble. The fence-only detector never fired; Walter got the fallback long-text card. With V3.20.6, the same conversation produces the proper artifact card with the 🌐 icon, filename inferred from the `<title>` slug, and `↗ Open / 📋 Copy / ↓ Save` buttons.

---

## V3.20.5 — 2026-05-20

### Added

- **Summit celebration.** When Alex reaches the top of the building (`_floorProgress ≥ MAX − 0.2 && _floorTarget ≥ MAX`), five effects engage together and disengage cleanly when he leaves the summit:
  * **Lateral lock** — `_xTarget` clamps to `baseHalfWidth + 2` so his feet line up with the antenna tip exactly; random-repick timer parked at infinity until descent.
  * **Victory wave** — both arms reach straight up from the shoulders, hands waving back and forth slightly out of phase, driven by `_breathP`.
  * **Color-cycling aura** — pulsing radial-gradient halo behind his torso, smoothly interpolating through three palette-aware colors over ~3 seconds (light: brick-red → amber → navy; dark: cyan → orange → gold).
  * **Sparkles** — five staggered gold/amber particles drift up from near his hands, fading in then out over a 2.3-second cycle.
  * **Bubble suppression** — `_showPhoneBubble` early-returns at summit; any bubble already showing gets hidden in the next frame.

---

## V3.20.4 — 2026-05-20

### Added

- **Secret climb-test button hidden in the · between CLING and LIVE.** Looks identical to the rest of the title at rest. Hover: `cursor:pointer` plus a subtle accent-color shift and 1.4× scale so Walter can find it by mousing across the title. Click sends Alex from his current floor up to the summit at turbo rate (`0.15 floors/frame` ≈ ~5 seconds for a full 30-floor climb, vs. the normal organic `0.003 floors/frame` rate). Toggle behavior — if Alex is at the summit, the next click resets him to the ground. Lets Walter run the full climb over and over without sending 30 test messages. Turbo flag self-clears at arrival so the next regular climb returns to the organic rate.

---

## V3.20.3 — 2026-05-20

### Added

- **Artifact-out file cards.** Every code block in a Claude response now renders as a proper artifact card with three actions and a file-type-aware icon: `↗ Open` opens the file in a new tab (HTML previews live, Markdown renders styled, JSON pretty-prints, everything else shows raw); `📋 Copy` puts the full content on the clipboard with a brief "✓ Copied" confirm; `↓ Save` writes to Downloads. Icons by extension — 🌐 HTML, 🐍 Python, ⚡ JS/TS, 🎨 CSS, 📝 Markdown, 📦 JSON/YAML, 🗄️ SQL, 💻 shell, 📊 CSV, fallback ⟨/⟩.
- Filename detection now covers four patterns: comment hints (`// foo.js`, `# foo.py`, `<!-- foo.html -->`), explicit `filename:`/`file =` markers, HTML `<title>` slug, Python first class/def.

### Fixed

- **Antenna bug from V3.20.2.** Walter caught the antenna spike still extending to the page top despite the building shift. Root cause was four-part: (a) `halfAt(yFrac)` for any y above the antenna tip returned `baseHalfWidth × 0.04` instead of 0 — the clamp protected against negative `t` but not the irreducible 0.04 base width, invisible when `yAntennaTop=0` (V3.20.1), very visible after V3.20.2 shifted it to 0.10. (b) The outline fill-path loop iterated from `yFrac=0` (canvas top) down. (c) The outline stroke loop did too. (d) A leftover top sky-fade `fillRect(0,0,W,40)` painted cream-over-cream that fooled pixel probes. Fixed all four.
- **Column background.** Was `background:transparent` in V3.20.2 (composites identically over the body's `--bg` in spec but rendered with subtle differences in some browsers). Now `background:var(--bg)` explicitly — the same `#f8f5ee` the rest of the app uses.

---

## V3.20.2 — 2026-05-20

### Changed

- **The skyscraper floats.** The climber column loses its visible chrome: removed border, background fill, box-shadow, border-radius from `.climber-panel`. Removed the canvas's sky-gradient fill. The whole column becomes transparent over the app background — only the building outline, Alex, and the foot labels render anything visible. `pointer-events:none` on the panel so the transparent regions pass clicks through to content behind.
- **Foot labels become independent floating chips.** The two-row connected band (border-top + status row + ×) became three independent chips: a small `▲ TAIPEI 101` pill with its own outline + background, a `FLOOR n · STATE` pill stacked below, and a tiny × icon button at the top-right corner. Each chip carries its own subtle box-shadow.
- **Building shrunk so Alex fits at the top.** All silhouette anchors compressed by 0.9 and shifted down by 0.10 of canvas height. The antenna tip now sits at 10% from the top of the canvas instead of 0%; the podium base stays pinned to canvas bottom. `_floorToY` summit moved from `0.91 × H` to `0.90 × H` so Alex's feet land exactly on the antenna tip. Panel moved from `top: 90px` to `top: 24px` so his head reaches the version-badge level at the summit.

---

## V3.20.1 — 2026-05-20

### Added

- **First-open API-key nag banner.** With no API key saved, a warm cream banner slides down at the top of the conversation surface: *"First step — connect to Claude. Static Cling runs in your browser. It needs an Anthropic API key…"* Two buttons: `Get a key →` (opens `console.anthropic.com/settings/keys`) and `Paste key` (opens Settings and focuses the API-key field). A small × dismisses it for the current tab. Vanishes the moment a key is saved.
- **Sam Kinison auto-naming.** The `sam_kinison` archetype now carries a `defaultName: 'Sam'` field. Picking it from the empty-state tile grid OR the Settings dropdown auto-fills the Character Name field with "Sam" — but ONLY when the field is empty or still holds the previous archetype's default. Custom user names are never overwritten. Existing users get a one-shot migration on boot.

### Changed

- **TAIPEI 101 label moved to the climber foot.** Walter's ask: *"bring the taipei 101 tower label from the top of the screen to just above the floor name — status below alex... that leaves nothing but a point at the top."* Done. The column opens with just a quiet ▲ at the top; the foot hosts the full `▲ TAIPEI 101` label, the `FLOOR n · STATE` readout, and the × close button.

---

## V3.20.0 — 2026-05-19

### Added

- **WYSIWYG notepad.** New `📝 NOTES` button in the top header opens a built-in notepad with four layout modes:
  * **Fullscreen** (default) — notepad becomes the entire writing surface, 880px content column centered on wide monitors.
  * **Vertical-right** — 360px column on the right for jotting next to a chat.
  * **Horizontal-bottom** — 340px-tall strip across the bottom — both panes still see the chat behind them.
  * **Float-free** — a 480×540 floating window.
- Editor built on `contenteditable` + `execCommand` — zero library dependencies, ~250 lines of code. Toolbar: bold/italic/underline, H1/H2/¶, bullet/numbered lists, link, clear format, undo/redo. Enter inserts a new paragraph; Shift+Enter inserts a soft line break; Tab inserts 4 spaces; Ctrl+S saves.
- **Filename field** at the top with a sensible default (`notes_2026-05-19.html`). **Save button** writes a real file to Downloads. Default format `.html` (preserves all formatting). Dropdown offers `.txt` (paragraph breaks preserved) and `.pdf` (browser's "Save as PDF" via print dialog with a proper print stylesheet).
- **Load button** opens any previously-saved `.html` or `.txt` note. **New button** clears the editor (asks to save first if there's content). **Autosave to localStorage every 2 seconds** in the background — silent, so you never lose work to a refresh or a closed tab. Word + char count in the footer.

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
  * Antenna spire ~4% of height
  * Crown mount ~4-9%
  * **8 pagoda-style trapezoidal tiers** stacking 9-73%, each flaring outward at top by ~6%
  * Truncated-pyramid pedestal base 73-95%
  * Ring bands at every tier boundary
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
  * **V3.18.4** — Continuous slow vertical (instead of jump-then-settle); lateral drift across the building face; three-tier limb cycle scaled to motion.
  * **V3.18.3** — Fixed session-restore catch-up bug — `setClimberFloor()` was called before the climber script loaded.
  * **V3.18.2** — Climber hugs chat edge (not viewport edge). Threshold dropped to 1200px viewport. Claude Jr. phone bubbles introduced.
  * **V3.18.1** — Initial calibration pass.

---

## V3.18 — 2026-05-17

### Added

- **🧗 The Honnold climber.** The namesake feature. Canvas-rendered Alex Honnold climbing a stylized Taipei 101 in the right rail. 60fps state machine ported from the original Static Cling V11. Climbs one floor per user turn, max 30 floors to summit. Theme-aware sprites (cream + navy tower in light; cyberpunk cyan in dark). Power-aware: `requestAnimationFrame` pauses when tab is backgrounded. Opt-out via Settings → Show Climber.

---

## V3.17 — 2026-05-16

### Added

- **🎭 Character Profile foundation.** Settings → "🎭 Character Profile" section with three controls:
  * **Name** — call your assistant whatever you want
  * **Archetype** — dropdown with seven flavors (Default Claude, Helpful Grandmother, Stoic Computer, Patient Teacher, Sharp Detective, Soft Companion, Playful Kid) + Custom
  * **Custom Personality** — textarea revealed when Custom is selected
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

*35+ versions across two weeks. Each shipped on its own. None rolled back into "v3.18 patch 4 hotfix 2."*
