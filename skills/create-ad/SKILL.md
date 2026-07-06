---
name: create-ad
description: Generate a production-ready, self-contained animated HTML ad from a scenario file. Reads all canvas dimensions, timing, motion, colors, and typography from the scenario and writes the final .html file to the project's ads/ folder.
args:
  - name: SCENARIO_PATH
    description: Path to the scenario file to animate (e.g. "myapp-ads/scenario/smart-search-scenario.md").
    required: true
---

Generate a production-ready animated HTML ad from the scenario file at **$SCENARIO_PATH**.

## Step 1 — Read the scenario file

Read the file at `$SCENARIO_PATH`. Extract everything:
- Feature name and slug
- **Canvas dimensions** (width × height in pixels — use exactly as specified, never assume 1080×1080)
- CSS scale factor (from Technical Notes)
- All scene breakdowns with exact timing
- Color palette and typography (hex values, font families, Google Fonts URL)
- Motion choreography details (animation names, durations, delays, easings, keyframes)
- Special effects
- Technical notes

## Step 2 — Derive output paths

The scenario is at `[PROJECT]/scenario/[filename].md`. The result goes to `[PROJECT]/ads/[feature-slug].html`.

Derive `[PROJECT]` from the path of `$SCENARIO_PATH` — it is the directory two levels up from the scenario file (e.g. if scenario is `myapp-ads/scenario/foo.md`, the project root is `myapp-ads/`).

## Step 3 — Build the HTML animation

Write a single, self-contained `.html` file. Requirements:

**Structure:**
- One `<html>` file with `<style>` and `<script>` tags inline — no external files except the Google Fonts `<link>` tag
- Canvas size: use the exact pixel dimensions from the scenario (e.g. `width: 1080px; height: 1920px` for a vertical Stories format)
- Scale the canvas down with CSS `transform: scale()` so it fits typical viewport sizes without scrolling. Calculate the scale factor as `min(viewport_width / canvas_width, viewport_height / canvas_height)` — use the value from the scenario's Technical Notes, or compute it yourself if not stated
- A wrapping `#ad-container` div centers the scaled canvas on the page

**Styling:**
- Use the exact hex colors from the scenario — never substitute your own
- Import the specified fonts from Google Fonts using the URL in the scenario
- Declare all colors, fonts, canvas dimensions, and the scale factor as CSS custom properties at the top of `<style>`:
  ```css
  :root {
    --canvas-w: [WIDTH]px;
    --canvas-h: [HEIGHT]px;
    --scale: [SCALE_FACTOR];
    --color-primary: [HEX];
    /* … all other palette colors … */
    --font-heading: '[FONT]', sans-serif;
    --font-body: '[FONT]', sans-serif;
  }
  ```
- All elements must be `position: absolute` within the canvas container for precise layout control

**Animation engine:**
- Use CSS `@keyframes` for all animations
- Use `animation-delay` to sequence scenes
- Use a JavaScript `setTimeout` / `setInterval` loop to:
  - Add/remove CSS classes that trigger scene transitions
  - Reset and replay the full animation after it ends (loop indefinitely)
- Each scene transition must be clean — no visual glitches between scenes

**Scene implementation:**
- Implement every scene from the scenario exactly as described
- Honor all timing: if a scene says `2s – 5s`, that element animates in at 2s and animates out at 5s
- Implement all specified easing functions (`ease-in-out`, `cubic-bezier`, etc.)
- Implement staggered animations where the scenario specifies them
- If Special Effects are specified (particles, gradient shift, glow, etc.), implement them

**Quality checklist before writing the file:**
- [ ] Canvas dimensions match the scenario exactly (not hardcoded to 1080×1080 unless the scenario says so)
- [ ] Scale factor is applied so the ad fits the browser window without scrolling
- [ ] All colors match the palette exactly
- [ ] All fonts are imported and applied correctly
- [ ] Total animation duration matches the specified length
- [ ] Animation loops cleanly (end state resets to start state)
- [ ] No elements overflow the canvas container
- [ ] The HTML is valid and renders without JavaScript errors
- [ ] The file is entirely self-contained (no broken asset paths)

## Step 4 — Save the file

List the files already in `[PROJECT]/ads/` to avoid overwriting. Pick the filename:
- `[feature-slug].html` if it does not exist
- `[feature-slug]-2.html`, `-3.html`, etc. for subsequent saves

Write the complete HTML to the resolved path.

## Step 5 — Confirm to the user

Tell the user:
- The full path to the generated `.html` file
- The canvas resolution used (e.g. `1080×1920 — Instagram Stories`)
- How to preview it: open the file in any browser
- A brief description of what the animation does scene by scene (2–4 sentences)
