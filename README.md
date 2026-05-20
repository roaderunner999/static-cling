# ⚡ Static Cling — Live

**Chat with Claude. One HTML file. No middleman.**

Static Cling is a self-contained chat client for the [Anthropic API](https://console.anthropic.com/). One HTML file. No server, no install, no build step, no third-party service standing between you and the model. Open the file, paste your API key, start a conversation. Your key, your data, your machine — full stop.

[**↓ Download the latest version**](https://github.com/roaderunner999/static-cling/releases/latest) · [**Try the landing page**](https://lyons.software/static/) · [**View source**](https://github.com/roaderunner999/static-cling/blob/main/static_cling.html)

---

## What it is

A real chat client built as one HTML file you can email to yourself, run from your Downloads folder, fork, audit, or change however you want. It talks to `api.anthropic.com` directly using your own API key. Nothing about the conversation passes through any server I run.

Static Cling started as a chat-history conversion utility (drag in a saved transcript, clean it up, save the result) and grew into a full chat client over two weeks of intensive iteration. Built by **Walter Lyons** ([Lyons Software](https://lyons.software/), Merritt Island FL) in collaboration with Claude itself — about 10,000 lines of HTML/CSS/JavaScript, written and reviewed in conversation, version by version.

---

## Why it exists

Every chat client between a human and Claude has been adding friction instead of removing it:

- **Rate limits** cut sessions off mid-thought.
- **Frontends hang on render** — the model finishes generating, the tokens come back, the UI never paints them. Workaround: type the word *"bump"* and hope.
- **Token usage and cost are invisible** until the bill arrives at the end of the month.
- **The frontend is a black box** of minified bundled JavaScript you can't audit.
- **No way to load an old conversation** as continuation context for a new one.
- **Files Claude generates are buried in the chat** as wrapped text. Copying out a 200-line HTML file by hand is exactly as annoying as it sounds.

Static Cling fixes all of those by being one HTML file. The model's response streams directly into the page as it arrives. The cost odometer ticks live. Every line of source is readable. Save and load are dead simple. Files Claude produces show up as one-click downloadable cards. The file lives on *your* machine and answers to *you*.

---

## Features

- 🤖 **Direct Anthropic API access** — Haiku 4.5, Sonnet 4.6, Opus 4.6, Opus 4.7, with extended thinking and web search.
- ⚡ **TURBO mode** — One-tap power preset: Opus 4.7 + extended thinking + web search bundled. Click again to restore prior settings.
- 💾 **Artifact-out file cards** — When Claude returns file content (HTML, code, JSON, SVG, modified documents), it renders as a proper artifact card with a file-type icon, intelligent filename, and three buttons: `↗ Open` (HTML previews live, Markdown renders styled, JSON pretty-prints), `📋 Copy` (to clipboard), `↓ Save` (to Downloads). Works even when the model forgets the code fences — a client-side detector picks up unfenced `<!DOCTYPE html>...</html>`, standalone SVG, and large JSON documents.
- 📝 **WYSIWYG Notepad** — `📝 NOTES` button in the header opens a built-in notepad with four layout modes (fullscreen, vertical-right, horizontal-bottom, float-free). Toolbar: bold/italic/underline, H1/H2/¶, bullet/numbered lists, links, undo/redo. Save to Downloads as `.html`, `.txt`, or `.pdf`. Autosave to localStorage every 2 seconds. Write while Claude is generating.
- 🎭 **Personality archetypes** — Eight built-in voices (Default Claude, Helpful Grandmother, Stoic Computer, Patient Teacher, Sharp Detective, Soft Companion, Playful Kid, Sam Kinison) plus a custom slot. Light-touch system-prompt injections — character paint, not lobotomy. Picking Sam Kinison auto-fills the name field with "Sam."
- 💰 **Prompt caching** — System prompt and large attachments cached server-side via `cache_control: { type: 'ephemeral' }`. Iterating edits against the same file costs ~10× less from turn 2 onward. Live cache hit stats in the activity row.
- 📎 **File attachments as cards** — Drag in an HTML / JS / py / md file and it renders as `📎 filename.html · 12 KB · 412 lines · ▸ view`, not 8,000 lines dumped into the chat scroll.
- 🎤 **Local audio transcription** — Drop an audio or video file, Whisper transcribes locally before sending. No third-party transcription service in the loop.
- 🔍 **Web search with cited sources** — Cautious / Balanced / Eager approaches. Sources appear as clickable pills under the response.
- 💵 **Live token + cost odometer** — Watch input/output tokens tick during streaming. Cost computed per-turn against current model rates.
- 📂 **Four export formats** — Save (full archive), Clean (sharable HTML), Seed (paste into a new chat as context), and load works on any of them.
- 🧗 **Alex on the wall** — A canvas-rendered Alex Honnold free-soloing a stylized Taipei 101 in the right rail. Climbs one floor per turn, max 30 floors to summit. Says things like *"my fingers are numb"* and warns when the prompt cache is about to expire. At the summit: feet planted on the antenna tip, both arms waving, a color-cycling aura behind him, and gold sparkles drifting up from his hands. Optional, off by default.
- 🔑 **First-open API-key banner** — If no key is saved, a friendly cream banner slides down with `Get a key →` and `Paste key` buttons. Auto-dismisses the moment a key is saved.
- 🌓 **Light and dark themes** — Cream-and-navy default, cyberpunk dark mode for the night-owls. HUD/terminal aesthetic throughout — labels in `Share Tech Mono` all-caps with letter-spacing, values in sans-serif for readability.
- 🎨 **Custom layouts** — Bubble layout (claude.ai-style) or full-width card layout, your choice.

---

## Quick start

### 1. Download

Get the latest version from the [Releases page](https://github.com/roaderunner999/static-cling/releases/latest), or clone the repo and grab `static_cling.html` directly:

```
git clone https://github.com/roaderunner999/static-cling.git
cd static-cling
# open static_cling.html in your browser
```

### 2. Get an Anthropic API key

If you don't have one yet, sign up at [console.anthropic.com](https://console.anthropic.com/). API keys start with `sk-ant-`. Pay-as-you-go pricing — a typical Haiku conversation costs **pennies** per turn.

### 3. Open the file and paste your key

Double-click `static_cling.html`. It opens in your browser. The first-open banner walks you through pasting your API key. Pick a model. Start typing. That's the whole loop.

Your API key is stored in **your browser's local storage** on **your computer**. It's never sent anywhere except directly to `api.anthropic.com` when you send a message.

---

## Security model — read this once

**Static Cling is designed to run locally, on your own machine.** When you paste an Anthropic API key into the Settings panel, it's stored in the browser's `localStorage` on the device you're using. It is **never** transmitted to any server I run. There is no Lyons Software backend in the loop. API calls go directly from your browser to `api.anthropic.com`.

This works because Static Cling is one HTML file you control. It's also why the following matters:

> ⚠️ **Don't upload your saved-with-key copy of Static Cling to a public web server.** The same property that makes Static Cling portable — that everything is in one file — means anyone who can read the file can read whatever's saved in your browser's storage when they open it. Keep your working copy local. If you want a hosted version with accounts and shared keys, that's a different product (see *What's next* below).

You can safely:

- ✅ Run the file from your local Downloads folder
- ✅ Email the file to yourself
- ✅ Carry it on a USB stick
- ✅ Open multiple copies in different browsers — they share localStorage per domain
- ✅ Audit the source — it's plain HTML/CSS/JS, no minification
- ✅ Fork it and change anything

You shouldn't:

- ❌ Upload your local copy to a public web server while your API key is saved in it
- ❌ Share a screenshot of the Settings panel with your key visible
- ❌ Commit your local saved version back to this repo with your key inside

These are obvious in hindsight; they're listed because *every* tool that holds a credential needs to spell this out.

---

## Compatible models

Static Cling works with any model accessible via the Anthropic API. Tested against:

| Model               | Status                                                   |
| ------------------- | -------------------------------------------------------- |
| `claude-haiku-4-5`  | ✅ Tested, recommended for casual chat (pennies per turn) |
| `claude-sonnet-4-6` | ✅ Tested, recommended for daily use                      |
| `claude-opus-4-6`   | ✅ Tested                                                 |
| `claude-opus-4-7`   | ✅ Tested, recommended for hard reasoning + thinking      |

Custom model strings can be entered in Settings. The MODEL tile shows a green ✓ when the API verifies the requested model, or an amber ⚠ if it serves a different version.

---

## What's in the file

About 10,000 lines of HTML/CSS/JavaScript in one self-contained document (~516 KB on disk). The structure:

- ~1,700 lines of CSS — themes, layout, component styles, modern select chevrons, polished settings dialog
- ~6,800 lines of main app JavaScript — chat state, API plumbing, attachments, exports, settings, archetypes, notepad, artifact-out card system
- ~700 lines of climber JavaScript — Alex's 60fps canvas animation, the Taipei 101 silhouette, the bubble system, the summit celebration
- ~900 lines of HTML markup — the cluster of stats tiles, the conversation panel, the settings drawer, the notepad surface

External dependencies loaded at runtime:

- Google Fonts (Share Tech Mono, Orbitron) — for the visual identity
- highlight.js (from CDN) — for code-block syntax highlighting
- An on-device Whisper model — loaded on demand only when you drag in an audio file

No build step. No package.json. No node_modules. No transpilation. Just HTML.

---

## Roadmap

### Static Cling V3.21+ — Voice input

Mic button next to the attachment paperclip. Click to record, click to stop, Whisper transcribes to text in the input field. Half the voice loop, fully shipped, no external service.

### Static Cling V3.22+ — Text-to-speech for replies

Browser's built-in `speechSynthesis` for free tier. [ElevenLabs](https://elevenlabs.io/) for premium character voices tied to personality archetypes. The voice loop becomes complete.

### Static Cling V3.23+ — Context pruning

Optional "pop file from context" button on each artifact card — once you've saved a generated file to disk, click to replace its content in the API conversation history with a small placeholder. Trims token usage on long sessions where the same generated file would otherwise be re-sent on every turn.

### Alex — the pro app (separate product)

After Static Cling reaches a finished state, the work shifts to **Alex** — a different product, built on top of what Static Cling learned, but with a real architecture: Tauri/Electron, directories, files, projects, a morning dashboard, task tracking with completion-driven Alex climbing, voice in and out, Claude Code embedded as a subprocess for true file editing, multi-session windows (run 2-3 Claudes side-by-side), persistent memory across sessions, and a user-selectable dialog-box aesthetic (HUD/terminal or modern card style) so the brand voice can flex per preference.

Alex lives at `lyons.software/alex/` when it's ready. Different product on purpose. Static Cling stays single-file forever.

---

## Version history

See [CHANGELOG.md](https://github.com/roaderunner999/static-cling/blob/main/CHANGELOG.md) for the full version-by-version detail.

**Current release: V3.20.10** (May 20, 2026)

Major recent landings:

- **V3.20.10** — Settings dialog refinements: layered drop-shadow on the modal card, subtle hover state on each config-row cell, sans-serif for values inside form controls (labels stay HUD mono), bigger rounder buttons in the modal footer.
- **V3.20.9** — Settings selects no longer look like Windows 95. `appearance:none` strips the native chevron; a custom SVG arrow paints in the accent color (navy in light, cyan in dark); text-overflow ellipsis handles long option labels gracefully.
- **V3.20.8** — "New messages" pill now hidden by default. Opt-in via Settings → Show "New messages" pill. Auto-scroll behavior itself is unchanged; only the visible pill is gated.
- **V3.20.7** — "New messages" pill repositioned. Was right-anchored over the attach button; now centered above the textarea — claude.ai/Discord/Slack pattern. 359 px horizontal clearance from any right-edge button.
- **V3.20.6** — Artifact-out triggers on unfenced HTML too. Client-side detector for `<!DOCTYPE html>...</html>`, standalone SVG, and large JSON. System-prompt directive nudges the model toward fencing.
- **V3.20.5** — Summit celebration. Feet planted, arms waving, color-cycling aura, gold sparkles drifting up from his hands. Bubble suppressed at summit.
- **V3.20.4** — Secret climb-test button hidden in the · between CLING and LIVE. Click to send Alex from current floor to summit at turbo rate (~5 sec full climb). Click again at summit to reset.
- **V3.20.3** — Artifact-out file cards with `↗ Open` / `📋 Copy` / `↓ Save` actions and file-type icons (🌐 HTML, 🐍 Python, ⚡ JS, 📝 Markdown, 📦 JSON, 🎨 CSS, etc.). Antenna bug fix. Column background matches app `--bg`.
- **V3.20.2** — The skyscraper floats. Climber column loses its border/panel chrome; building draws directly against the app background. Foot labels become independent floating chips.
- **V3.20.1** — First-open API-key nag banner. Sam Kinison archetype auto-names "Sam." TAIPEI 101 label and × close handle moved to the foot of the climber column.
- **V3.20.0** — WYSIWYG notepad arrives. Four layout modes, save as HTML/TXT/PDF, autosave to localStorage. Write while Claude is generating.
- **V3.19.9** — Alex talks. Bubble system rebuilt with five categories, template engine, anti-repeat memory, 90-second cooldown.
- **V3.18** — The Honnold climber lands.
- **V3.17** — Personality archetype foundation.

---

## How this was built

Static Cling was built by Walter Lyons in collaboration with Claude itself, over about two weeks of intensive iteration. The pattern: Walter brings the vision and the user's gut reaction; Claude brings the typing and the architecture instincts; we ship something; Walter tells me what's off; we ship something better.

Most versions are one change per ship. No batched releases. The sub-versions cluster iterations on the same theme. There are 35+ versions since V3.13 not because the work was slow, but because the loop between *observe → decide → ship → observe* was measured in minutes instead of weeks.

This means a few real bugs slipped through and were caught by Walter actually using the tool. The V3.19.6 story is one cleanest example, where Claude was wrong about whether claude.ai HTML page-saves contained recoverable conversation data, and Walter pushed back with the actual file in hand. The V3.20.6 story is another, where the artifact-out feature shipped in V3.20.3 looked correct on paper, but Walter's first real test caught a case where Haiku typed out HTML inline without code fences — the detector never fired. He sent the screenshot, the unfenced-content detector and system-prompt directive went in, and the next test produced the proper card. The V3.20.8 story is a third: the "New messages" pill was technically useful but felt cluttering in daily use; Walter asked to make it opt-in, and that was the right call — defaults should serve the actual experienced user, not the theoretical first-timer. The V3.20.10 story shows the same loop with cosmetics: Walter called the Settings dialog "DOS 3.1 from 1990," V3.20.9 shipped a small fix, he didn't see enough change, so V3.20.10 went deeper — four scoped CSS refinements that landed visibly without redesigning the brand.

The history is messy on purpose. Real iteration looks like this.

---

## Contributing

This is a personal project being shared because it's useful. I'm not actively soliciting contributions, but if you find a bug, file an issue. If you fork it and build something interesting, tell me — I'd like to see it.

For the time being, decisions about what goes in are mine. The product has a point of view and I want to keep that intact while it finds its shape.

---

## License

[MIT License](https://github.com/roaderunner999/static-cling/blob/main/LICENSE) — do what you want with the code. Keep the copyright notice in your fork. No warranty.

---

## Credits

- **Built by:** Walter Lyons / Lyons Software · Merritt Island, FL
- **Co-author:** Claude (Anthropic) — wrote the code; corrected by Walter
- **Inspired by:** Alex Honnold's free-solo of Taipei 101, May 6 2025
- **Named because:** *Static* (one HTML file) + *Cling* (a man gripping a tower wall for his life)
- **Built without:** A frontend framework, a build pipeline, a backend, an installer, or a marketing budget

---

## Contact

Lyons Software · <admin@lyons.net> · [lyons.software](https://lyons.software/)

Bug reports → [Issues](https://github.com/roaderunner999/static-cling/issues)

---

*"One HTML file you can read, audit, fork, and ship."*
