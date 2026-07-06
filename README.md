# animated-ads

Generate production-ready animated HTML5 ads from your app's branding and features.

## Install

```shell
/plugin marketplace add rimla1/animated-ads
/plugin install animated-ads@animated-ads
```

---

## How it works

Three skills, run in order:

```
Step 1  /animated-ads:init-ad           → scaffold the project folder
Step 2  /animated-ads:create-scenario   → collect branding + feature via questionnaire, produce a creative brief
Step 3  /animated-ads:create-ad         → build the self-contained HTML ad from the brief
```

---

## Step-by-step walkthrough

### Step 1 — Scaffold the project

```shell
/animated-ads:init-ad
```

Reads your `package.json` for the app name (or asks you if there isn't one), then creates:

```
myapp-ads/
├── scenario/
│   ├── templates/   ← saved brand/style configs (reusable)
│   └── features/    ← saved feature definitions (reusable)
└── ads/             ← final HTML output goes here
```

Run this once per project.

---

### Step 2 — Generate the scenario

```shell
/animated-ads:create-scenario
```

A scenario is a **template** (your brand + animation style) combined with a **feature** (what you're advertising). This skill resolves both slots interactively and writes a `.md` creative brief to `myapp-ads/scenario/<name>.md`.

**Template** covers: canvas size, platform, animation length, colors, fonts, overall style, mood, transitions, and motion intensity.

**Feature** covers: feature name, one-sentence description, CTA text and URL, and up to three key benefit phrases.

You can pass arguments to skip the interactive prompts and load saved files directly:

| Command | Template slot | Feature slot |
|---|---|---|
| `/animated-ads:create-scenario` | interactive | interactive |
| `/animated-ads:create-scenario my-brand` | load `templates/my-brand.md` | interactive |
| `/animated-ads:create-scenario my-brand smart-search` | load `templates/my-brand.md` | load `features/smart-search.md` |

At the end of each questionnaire you are asked whether to save the answers as a reusable file. Saved templates and features can be loaded by name in future runs — so you only fill in the full questionnaire once per brand or feature.

The output scenario file has two parts:
- **YAML frontmatter** — all structured config (dimensions, colors, fonts, timing)
- **Markdown body** — a written creative brief with a time-coded animation sequence (e.g. `0–2s: logo reveal`, `2–7s: feature demo`, `7–10s: CTA close`)

---

### Step 3 — Build the ad

```shell
/animated-ads:create-ad <scenario-name>
```

Reads `myapp-ads/scenario/<scenario-name>.md` and writes a self-contained `.html` file to `myapp-ads/ads/`. Open it in any browser — no build step, no dependencies.

The generated file:
- Uses exact pixel dimensions from the scenario (not assumed 1080×1080)
- CSS-scales the canvas to fit the viewport without scrolling
- Declares all colors, fonts, and dimensions as CSS custom properties
- Implements every scene with `@keyframes` + `animation-delay`
- Loops the animation indefinitely via JavaScript
- Embeds everything inline — one file you can hand off immediately

---

## Creating more ads without starting over

Once your brand template is saved, making a second ad for a different feature takes two commands:

```shell
/animated-ads:create-scenario my-brand                    # pick or create the feature only
/animated-ads:create-ad new-feature-scenario
```

Every ad shares the same branding automatically. Scenario and HTML files are named after the feature slug, so nothing gets overwritten.

---

## What gets created

After a full run your project folder looks like this:

```
myapp-ads/
├── scenario/
│   ├── templates/
│   │   └── my-brand.md              ← saved brand/style config
│   ├── features/
│   │   ├── smart-search.md          ← saved feature definition
│   │   └── onboarding.md
│   ├── smart-search-scenario.md     ← creative brief (template + feature merged)
│   └── onboarding-scenario.md
└── ads/
    ├── smart-search.html            ← open in browser to preview
    └── onboarding.html
```

---

## Skill reference

| Skill | Arguments | What it does |
|---|---|---|
| `init-ad` | _(none)_ | Scaffolds the `[app]-ads/` folder structure |
| `create-scenario` | `[TEMPLATE_NAME] [FEATURE_NAME]` | Runs questionnaires (or loads saved files) to produce a time-coded creative brief |
| `create-ad` | `SCENARIO_NAME` | Builds the final self-contained HTML ad from the brief |

---

## Supported output formats

Set **Resolution** during the `create-scenario` questionnaire:

| Resolution | Format |
|---|---|
| `1080×1080` | Instagram / Facebook square (default) |
| `1080×1920` | Instagram Stories / TikTok / Reels |
| `1920×1080` | YouTube / landscape banner |
| `1200×628` | Facebook / LinkedIn link preview |
| `320×480` | Mobile interstitial |
| Any `W×H` | Custom size |
