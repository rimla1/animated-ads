## Questionnaire Instructions

**How to run this questionnaire:**
- Use the `AskUserQuestion` tool for every section — never print a table or list of questions.
- Ask **all questions in a section together** in a single `AskUserQuestion` call (up to 4 questions per call). Wait for the section's answers before moving to the next section.
- For choice fields, pass the predefined options to `AskUserQuestion`. **Never add a "Custom" or "Other" option** — the UI automatically appends a free-text "Type something" input; including it yourself will cause an "Invalid tool parameters" error.
- `AskUserQuestion` accepts **2–4 options maximum per question** and **1–4 questions per call**. If a field has more presets than that, pick the most common ones and let the free-text input cover the rest.
- For required free-text fields, always use `AskUserQuestion` — provide 2–3 illustrative example values as selectable options so the user can also type their own value via the free-text input.
- Label each question with its section name, e.g. "Feature Being Advertised — Feature Name".

**Required fields** (marked `[Required]`) — the user MUST provide a value before continuing. Do not proceed or use a placeholder; keep asking until a real answer is given.

**Optional fields** (marked `[Optional]`) — the user may skip these. Always include a `"Skip"` option in the `AskUserQuestion` options list for optional fields so the user can select it instead of submitting an empty free-text value (which causes a tool rejection). If the user selects "Skip", omit that element from the output entirely.

**Choice fields** (marked `[Default: X]`) — present the options via `AskUserQuestion`. If the user selects "Other" or types "skip", silently use the default value and move on.

---

## Feature Being Advertised

Ask all four questions below in a single `AskUserQuestion` call.

- **Feature Name:** *(enter a 2–4 word name)*  `[Required]`
  <!-- Short punchy name shown in headlines
       Suggested options:
       Smart Search
       Quick Find -->

- **Feature Description:** *(enter one sentence)*  `[Required]`
  <!-- One sentence describing what the feature does — used for narration and scene copy
       Suggested options:
       Instantly find anything with AI-powered search that understands natural language.
       Search smarter with AI that gets exactly what you mean. -->

- **CTA Text:** Try It Free  `[Default: Try It Free]`
  <!-- Text shown on the end-card button
       Options:
       Try It Free
       Get Started
       Download Now
       Learn More -->

- **CTA URL:** *(enter your app URL)*  `[Required]`
  <!-- Displayed as a label in the ad (not a clickable link in HTML output)
       Suggested options:
       https://yourapp.com
       https://app.example.com -->

## Key Benefits

Ask all three questions below in a single `AskUserQuestion` call.

- **Key Benefit 1:** *(enter a short phrase, or leave blank)*  `[Optional]`
  <!-- Short benefit phrase — becomes a text callout in the animation
       Suggested options:
       Results in under 1 second
       10× faster than manual search -->

- **Key Benefit 2:** *(enter a short phrase, or leave blank)*  `[Optional]`
  <!-- Second benefit phrase
       Suggested options:
       Works with natural language
       Zero learning curve -->

- **Key Benefit 3:** *(enter a short phrase, or leave blank)*  `[Optional]`
  <!-- Third benefit phrase
       Suggested options:
       No setup required
       Works right out of the box -->

---

## Post-Questionnaire

Once all fields have been collected, follow these steps in order:

1. **Show a summary** — print a clean recap of every answered field, grouped by section (Feature Being Advertised, Key Benefits). Use a markdown table or bullet list — whichever is more readable. Omit fields the user skipped.

2. **Ask if they want to save as a template** — use `AskUserQuestion` with a single yes/no question:
   - "Yes — save as template"
   - "No — continue without saving"

3. **If yes:** ask for a feature name using `AskUserQuestion` (free-text, required). Then save the answers as a `.md` file at `[APP_NAME]-ads/scenario/features/<name>.md` using YAML frontmatter format. Every answered field becomes a key in the frontmatter. Do not include keys for skipped optional fields. Leave the body empty.

   Example format:
   ```md
   ---
   feature_name: Smart Search
   feature_description: Instantly find anything with AI-powered search that understands natural language.
   cta_text: Try It Free
   cta_url: "https://yourapp.com"
   benefit_1: Results in under 1 second
   benefit_2: Works with natural language
   ---
   ```

4. **If no:** skip the name question entirely and proceed.