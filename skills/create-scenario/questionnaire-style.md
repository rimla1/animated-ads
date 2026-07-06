## Questionnaire Instructions

**How to run this questionnaire:**
- Use the `AskUserQuestion` tool for every section — never print a table or list of questions.
- Ask **all questions in a section together** in a single `AskUserQuestion` call (up to 4 questions per call). Wait for the section's answers before moving to the next section.
- For choice fields, pass the predefined options to `AskUserQuestion`. **Never add a "Custom" or "Other" option** — the UI automatically appends a free-text "Type something" input; including it yourself will cause an "Invalid tool parameters" error.
- `AskUserQuestion` accepts **2–4 options maximum per question** and **1–4 questions per call**. If a field has more presets than that, pick the most common ones and let the free-text input cover the rest.
- For required free-text fields (colors, fonts, brand name), always use `AskUserQuestion` — provide 2–3 illustrative example values as selectable options so the user can also type their own value via the free-text input.
- Label each question with its section name, e.g. "Canvas & Output — Resolution".

**Required fields** (marked `[Required]`) — the user MUST provide a value before continuing. Do not proceed or use a placeholder; keep asking until a real answer is given.

**Optional fields** (marked `[Optional]`) — the user may skip these. Always include a `"Skip"` option in the `AskUserQuestion` options list for optional fields so the user can select it instead of submitting an empty free-text value (which causes a tool rejection). If the user selects "Skip", omit that element from the output entirely.

**Choice fields** (marked `[Default: X]`) — present the options via `AskUserQuestion`. If the user selects "Other" or types "skip", silently use the default value and move on.

---

## Canvas & Output

- **Resolution:** 1080×1080  `[Default: 1080×1080]`
  <!-- Choose one — width×height in pixels:
       1080×1080  → Instagram / Facebook square (default)
       1080×1920  → Instagram Stories / TikTok / Reels (vertical 9:16)
       1920×1080  → YouTube / landscape banner (16:9)
       1200×628   → Facebook / LinkedIn link preview banner
       Custom: enter any width×height you need -->

- **Length:** 10s  `[Default: 10s]`
  <!-- Choose one — total duration of one full loop:
       6s   → short & punchy (social stories, fast-scroll feeds)
       10s  → standard social ad (default)
       15s  → rich media / web banner
       30s  → longer narrative / YouTube pre-roll
       Custom: enter any duration in seconds -->

- **Target Platform:** Instagram  `[Default: Instagram]`
  <!-- Choose one:
       Instagram   → square or story formats, mobile-first
       Tiktok    → feed or link preview, mixed device
       YouTube     → landscape, longer pre-roll
       LinkedIn    → professional tone, link banner
       Custom: describe your target platform -->


## Branding

- **Brand / App Name:** *(enter your brand name)*  `[Required]`
  <!-- The name shown in the ad headline — must be provided by the user
       Suggested options:
       next-best-app
       super-app -->

- **Tagline:** *(enter a short phrase, or leave blank)*  `[Optional]`
  <!-- Short phrase shown under the headline. Leave blank to omit from the ad
       Suggested options:
       Built for the bold
       The app that changes everything -->

## Palette

- **Primary Color:** *(enter hex, e.g. #000000)*  `[Required]`
  <!-- Main brand color — used for backgrounds and dominant elements
       Suggested options:
       #1A73E8  → classic blue (trust, tech)
       #6C47FF  → purple (modern SaaS) -->

- **Secondary Color:** *(enter hex, e.g. #FFFFFF)*  `[Required]`
  <!-- Supporting color — used for contrast elements
       Suggested options:
       #FFFFFF  → white
       #F0F4FF  → light blue-tinted white -->

- **Accent / Highlight Color:** *(enter hex, e.g. #FF5500)*  `[Required]`
  <!-- Used for CTA buttons, highlights, and focal points
       Suggested options:
       #FF5500  → orange (high-energy CTA)
       #00C853  → green (success, action) -->

- **Background Color:** *(enter hex, e.g. #F5F5F5)*  `[Required]`
  <!-- Ad canvas background color
       Suggested options:
       #FFFFFF  → white (light mode)
       #0A0A0A  → near-black (dark mode) -->

## Text

- **Text Color:** *(enter hex, e.g. #222222)*  `[Required]`
  <!-- Default body text color
       Suggested options:
       #222222  → near-black (light backgrounds)
       #FFFFFF  → white (dark backgrounds) -->

- **Heading Font:** *(enter Google Font name, e.g. Inter)*  `[Required]`
  <!-- Google Font name for headlines (must be available on fonts.google.com)
       Suggested options:
       Inter
       Poppins -->

- **Body Font:** *(enter Google Font name, e.g. Inter)*  `[Required]`
  <!-- Google Font name for body / supporting text
       Suggested options:
       Inter
       Roboto -->

- **Google Fonts URL:** *(enter full @import URL from fonts.google.com)*  `[Required]`
  <!-- Full URL — update when you change fonts above
       Suggested options:
       https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap
       https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&display=swap -->

## Animation Style

- **Overall Style:**  `[Required]`
  <!-- Choose one:
       Modern & Minimal        → clean lines, lots of white space, subtle motion
       Playful & Energetic     → bright colors, bouncy animations, fun typography
       Professional & Corporate → structured layout, conservative motion, trust-focused
       Luxury & Premium        → dark palette, slow elegant reveals, gold/metallic accents
       Custom: describe your own style -->

- **Mood:**  `[Required]`
  <!-- Choose one:
       Confident   → assertive, decisive, strong
       Calm        → peaceful, measured, reassuring
       Fun         → lighthearted, playful, joyful
       Elegant     → refined, sophisticated, graceful
       Custom: describe your own mood -->

- **Transition Style:** Slide  `[Default: Slide]`
  <!-- Choose one — how scenes change:
       Fade    → elements dissolve in/out
       Slide   → elements enter/exit from a direction
       Zoom    → elements scale up or down into place
       Bounce  → springy overshoot on entry
       Custom: describe your own transition -->

- **Motion Intensity:**  `[Required]`
  <!-- Choose one — how dramatic the movement feels:
       Static   → no animation at all (static ad)
       Subtle   → gentle fades, small position shifts (1–10px)
       Moderate → smooth slides, clear but not distracting (10–40px)
       Bold     → large zooms, sweeping entries, high-energy (40px+)
       Custom: describe your own intensity (e.g. Cinematic — ultra-slow reveals, long eases) -->

---

## Post-Questionnaire

Once all fields have been collected, follow these steps in order:

1. **Show a summary** — print a clean recap of every answered field, grouped by section (Canvas & Output, Branding, Palette, Text, Animation Style). Use a markdown table or bullet list — whichever is more readable. Omit fields the user skipped.

2. **Ask if they want to save as a template** — use `AskUserQuestion` with a single yes/no question:
   - "Yes — save as template"
   - "No — continue without saving"

3. **If yes:** ask for a template name using `AskUserQuestion` (free-text, required). Then save the answers as a `.md` file at `[APP_NAME]-ads/scenario/templates/<name>.md` using YAML frontmatter format. Every answered field becomes a key in the frontmatter. Do not include keys for skipped optional fields. Leave the body empty.

   Example format:
   ```md
   ---
   resolution: 1080x1080
   length: 10s
   platform: Instagram
   brand: MyApp
   primary_color: "#6C47FF"
   secondary_color: "#FFFFFF"
   accent_color: "#FF5500"
   background_color: "#0A0A0A"
   text_color: "#FFFFFF"
   heading_font: Poppins
   body_font: Inter
   fonts_url: "https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&family=Inter:wght@400;600&display=swap"
   style: Modern & Minimal
   mood: Confident
   transition: Slide
   motion_intensity: Moderate
   ---
   ```

4. **If no:** skip the name question entirely and proceed.
