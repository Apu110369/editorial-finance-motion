---
name: editorial-finance-motion
description: Create polished, high-retention USA Finance YouTube motion-graphics videos (16:9 long-form and 9:16 Shorts/Reels/TikTok) in a cohesive Vox-Style Editorial Cream & Ink documentary collage aesthetic inspired by Vox, Johnny Harris, The Economist, PolyMatter, and The Plain Bagel. Features tactile paper grain, taped archival photo collage cards (real editorial B-roll photography), hand-drawn red marker circles/arrows, self-drawing architectural/data SVGs, tabular odometer counters, yellow highlighter-sweep kinetic typography, deep navy contrast finales, subtle camera drift, raised lower-third caption pills, mandatory spelling QA, and HyperFrames + GSAP + FFmpeg rendering. Use when the user asks for a finance video, money explainer, housing/economics story, or finance YouTube Short/Long-form animation.
---

# Editorial Finance Motion Studio — Vox Collage Edition (`editorial-finance-motion`)

A flagship 2D motion-graphics director skill built specifically for **USA-based Personal Finance, Economics, Real Estate, and Investing** YouTube channels.

## Core Philosophy

High-retention finance videos win through **clarity, authority, tactile Vox craft, and kinetic pacing** — never through mismatched clip-art, stiff cutout PNG stickers, or cluttered slides. Every frame blends crisp editorial data graphics with warm, tangible documentary texture.

1. **Unified Editorial + Vox Collage System:** Pair crisp geometric line-art (`2px–4px` ink strokes) and live charts with **tactile paper grain**, **tilted archival photo cards taped with yellow masking tape**, and **hand-drawn red editorial marker accents** (circles, curved arrows, dashed underlines).
2. **Real Editorial Photography for Human/Memory Beats:** Whenever a beat evokes real life (e.g., *Breakfast*, *Homework*, *Birthdays*, *Open House*, *Family*), generate or place cohesive **16:9 warm golden-hour editorial documentary photographs** (zero text/watermarks, subtle archival film grain) inside taped cream photo frames with subtle Ken Burns zoom (`scale: 1.08 → 1.0`). Never use tiny wireframe icons where a warm photo sells the story 10x better.
3. **Data + Story Sync:** Numbers roll live on the beat (`tabular-nums`). Blueprints and diagrams draw themselves (`stroke-dashoffset`). Key phrases sweep in under bright brass-yellow highlighter blocks (`#FFD43B`) and red marker circles draw around hero numbers exactly as spoken.
4. **Always Alive (Micro-Camera Motion):** Every scene uses a gentle continuous push-in (`scale: 1.0 → 1.032`), ambient floating details (sunbeam drift, steam, dust motes, gentle pulse rings), and smooth editorial transitions (`power3.out` / `power4.out`).
5. **Demo-First Workflow:** When starting a new script or visual direction, always render a **15–20 second demo** with synced audio and inspect a contact sheet before rendering a full long-form video.

---

## Visual Design System: "Vox-Style Editorial Cream & Ink"

### Palette (Strict Color Discipline)
| Role | Hex | Usage |
| :--- | :--- | :--- |
| **Editorial Cream** | `#F5F1E8` | Primary canvas with subtle dot/grid rules and tactile grain overlay (never sterile `#FFFFFF`). |
| **Card Ivory** | `#FFFDF8` / `#FBF8F1` | Elevated data cards, taped photo collage frames, and receipt surfaces with `#DDD5C5` hairlines. |
| **Deep Ink Navy** | `#0E2233` | Primary typography, line-art strokes, verdict bands, and high-contrast finale scenes (never dead `#000000`). |
| **Editorial Slate** | `#52606D` | Eyebrow labels, metadata, axis labels, and secondary italic copy. |
| **Signal Emerald** | `#0F8A5F` | Affordability, savings, growth, positive returns. |
| **Signal Vermilion** | `#D64032` | Hand-drawn marker circles & arrows, priced-out bars, debt, hidden costs, risk deltas. |
| **Brass Gold / Highlighter** | `#E6A817` / `#FFD43B` | Kinetic highlighter sweeps, masking tape strips, active caption keywords, timeline nodes. |

### Typography
- **Hero Display & Numbers:** Heavy geometric sans (`"Segoe UI", "Helvetica Neue", Arial, sans-serif`, weight `800–900`, tight tracking `-0.03em` to `-0.04em`, `font-variant-numeric: tabular-nums`).
- **Editorial Eyebrows & Pull Quotes:** Classic serif (`Georgia, "Times New Roman", serif`), tracked wide (`0.16em–0.22em`) uppercase for eyebrows, italic for emotional pull quotes and card captions.
- **Captions (Raised Lower-Third Editorial Pill):** Positioned cleanly at **`bottom: 92px`** in 16:9 (`bottom: 180px` in 9:16) so it **always clears browser and YouTube/TikTok player controls**. Deep ink pill (`rgba(14, 34, 51, 0.94)`), subtle ivory border, bold white text (`#F8F6F1`), with the punch keyword colored in `#FFD43B`. Keep **3–5 words per cue**.

### Format Adaptation
- **16:9 Long-Form (`1920×1080`, 30 fps):** Asymmetric 2-column editorial grid (visual/blueprint left, math/narrative right) or 3-column taped photo collage with `110px–150px` safe horizontal margins.
- **9:16 Shorts / Reels / TikTok (`1080×1920`, 30 fps):** Stacked vertical editorial flow (eyebrow + metric top, taped visual/chart center, caption pill at `bottom: 180px`).

---

## Signature Vox Techniques & Scene Grammar

1. **Tactile Paper Grain Layer (`.grain`):** Ultra-subtle dot/grain overlay (`opacity: 0.045`) across every scene so graphics feel printed, not flat digital.
2. **Hand-Drawn Red Editorial Markup:**
   - Self-drawing **red oval circle** (`stroke: #D64032`, `stroke-width: 6px`, `stroke-dashoffset` tween) around hero numbers like `$500,000`.
   - Self-drawing **curved red callout arrow** pointing from headline emphasis straight toward the focal visual detail.
3. **Taped Archival Photo Collage Cards (`.mem-card`):**
   - Cream photo frame (`padding: 14px 14px 18px 14px`), organic slight tilt (`-2.4deg` to `+1.8deg`), translucent **yellow masking tape strip** angled across the top edge, dark corner badge (`MOMENT 01`), bold sans title, and clear italic serif subtitle.
4. **Hook / Price Shock Scene:** Cream drafting canvas + self-drawing architectural/object blueprint + rolling odometer `$0 → $X` + red marker circle + horizontal comparison bar (e.g., `34% YES` vs `66% PRICED OUT`).
5. **Narrative / Atmospheric Scene:** Warm sunlit geometric illustration (animated diagonal light rays, steam, dust motes) paired with crisp step pill (`OPEN HOUSE · STEP 01`), highlighter-sweep headline, and curved red arrow.
6. **Emotional Contrast / Split Panel Scene:** Side-by-side ivory cards + sweeping deep-navy verdict band (`AND YOU KNOW.`).
7. **Verdict / Collage Finale (Deep Ink Navy `#0E2233`):** Dramatic navy contrast background with subtle grid and brass glow, **3 taped real-photo memory cards** revealing on the beat, connecting gold timeline nodes underneath, and a centered headline with a sweeping yellow highlighter block (`IS THIS [THE ONE?]`).
8. **Data Deep-Dive (Long-Form):** Animated SVG line/bar chart with crisp gridlines, labeled inflection dots, shaded delta area, red circle callouts, and live-updating stat counters.

---

## Motion & Timing Standards

- **Transitions:** `0.28s–0.42s` smooth cross-slides or subtle scale-fades. Never jarring hard cuts without an audio hit; never cheesy spins.
- **Text & Card Reveals:** `y: 26 → 0, opacity: 0 → 1`, duration `0.42s–0.55s`, ease `power3.out`.
- **Self-Drawing SVGs:** Animate `stroke-dashoffset` from full length to `0` (`0.6s–1.1s`, `power2.inOut`).
- **Highlighter Sweeps:** Pseudo/underlying bar with `transform-origin: left center`, `scaleX: 0 → 1` (`0.42s`, `power3.out`).
- **Odometer Numbers:** Tween numeric object with `power3.out` and format via `toLocaleString("en-US")`.
- **Audio Normalization:** Normalize final voiceover + subtle ducked bed + soft UI/whoosh SFX to `-15 LUFS` stereo `48 kHz`.

---

## Technical Pipeline (HyperFrames + GSAP + FFmpeg)

1. **Dependency Check:** Ensure `node`, `npx hyperframes`, `ffmpeg`/`ffprobe`, and local `gsap.min.js` are available. Always inform the user before installing missing packages from official sources.
2. **Single-Worker Safety (Low-RAM Windows):** Pass `--workers 1` to `npx hyperframes render` to prevent OOM crashes.
3. **HTML/GSAP Rules:**
   - Wrap composition root with `data-composition-id`, `data-start`, `data-duration`, `data-width`, `data-height`.
   - Use `tl.fromTo(...)` for every animated property to avoid CSS transform conflicts.
   - Use `isolation: isolate` on any container using `z-index: -1` highlight bars.
   - Register `gsap.timeline({ paused: true })` cleanly with `window.__TIMELINE__` / HyperFrames' standard registration pattern.
4. **Verification Gate:**
   - Run `npx hyperframes lint` (must show `0 errors`).
   - Render `raw.mp4` then mux audio with FFmpeg (`-c:v copy -c:a aac -b:a 192k -shortest`).
   - Extract a 2×2 or 3×2 contact sheet PNG of key timestamps via FFmpeg and **visually inspect it with `read_file`** for overlaps, clipping, contrast, and alignment before delivering to the user.

---

## Quality Checklist (Before Delivering Any Video)
- [ ] **Mandatory Spelling, Grammar & Copy Audit:** Proofread EVERY on-screen headline, card label, chart axis, figure tag, pull quote, and subtitle cue word-by-word before rendering. Zero typos, zero ambiguous phrasing, zero broken text. Keep everyday clear USA English.
- [ ] Every visual element shares the unified Vox-Style Editorial Cream & Ink palette, grain texture, and line weight.
- [ ] Real editorial photographs (zero text/watermarks) are framed cleanly in taped archival cards for memory/story beats.
- [ ] Hand-drawn red marker accents (circles/arrows) and yellow highlighter sweeps sync cleanly with narration.
- [ ] Numbers roll smoothly and align with `tabular-nums`.
- [ ] Captions sit at `bottom: 92px` (16:9) / `bottom: 180px` (9:16), legible on both cream and deep-navy scenes, completely clear of player controls.
- [ ] Zero text/dot/icon overlaps on the inspected contact sheet.
- [ ] Audio is synced to scene beats and normalized cleanly.
