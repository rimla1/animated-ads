---
name: create-scenario
description: Create a detailed ad scenario by combining a brand/style template with a feature definition. The output is a rich creative brief that /create-ad follows to generate the animation.
when_to_use: Use after /init-ad. Accepts 0, 1, or 2 arguments — template name and/or feature name from already-saved files.
allowed-tools: Read, Bash(ls *), Bash(find *), Write, AskUserQuestion
---

## Overview

A **scenario** = a **template** (brand + style config) + a **feature** (what's being advertised).

This skill resolves both slots — from an existing file or a fresh questionnaire — then produces a detailed scenario `.md` file at `[APP_NAME]-ads/scenario/<name>.md`. That file is the single source of truth that `/create-ad` reads to build the animation — it contains all config, all copy, and a full animation brief.

**Invocation forms:**

| Command | Template slot | Feature slot |
|---|---|---|
| `/create-scenario` | interactive | interactive |
| `/create-scenario my-brand` | load `templates/my-brand.md` | interactive |
| `/create-scenario my-brand smart-search` | load `templates/my-brand.md` | load `features/smart-search.md` |

For the reverse case (questionnaire for template, pick existing feature), use no arguments — the interactive flow will let you pick existing for either slot.

---

## Interaction rules

- **One question at a time, strictly sequential.** Never batch template and feature decisions into a single `AskUserQuestion` call. Resolve the template slot completely, then resolve the feature slot.
- **No silent defaults.** If existing files are present and the user does not provide a clear selection — including skipping, typing nothing, or selecting "Other" without a valid name — do NOT fall back to any existing file. Stop and tell the user they must either provide a valid name from the list or choose "Create new". Do not proceed until a clear decision is made.

---

## Steps

### 1. Detect APP_NAME

- Run `ls -d *-ads/ 2>/dev/null` in the current working directory
- If exactly one match: derive `APP_NAME` by stripping the `-ads/` suffix
- If no match: stop and tell the user:
  > `/init-ad` has not been run yet for this project. Please run `/init-ad` first to set up the folder structure.
- If multiple matches: use `AskUserQuestion` to ask which project to use (show the names, strip `-ads/`)

### 2. Parse arguments

- Split `$ARGUMENTS` by whitespace
- `arg1` = first token (template name), `arg2` = second token (feature name)
- Either or both may be absent

### 3. Resolve the template slot

**If `arg1` was provided:**
- Check if `[APP_NAME]-ads/scenario/templates/<arg1>.md` exists
- If found: load its YAML frontmatter as `templateData` and note source as `"<arg1>"`
- If not found: tell the user the template was not found, list available files in `[APP_NAME]-ads/scenario/templates/`, then stop

**If `arg1` was NOT provided:**
- List `.md` files in `[APP_NAME]-ads/scenario/templates/` (strip `.md` from names)
- **If template files exist:** ask via `AskUserQuestion`:
  - Question: "Template — Use an existing template or create a new one?"
  - Options: `"Pick existing"`, `"Create new"`
  - If "Pick existing": show up to 4 template names via a second `AskUserQuestion`. If the user does not select a valid name (skips, provides no input, or types an unrecognized name), stop and say: "Please select a template from the list or choose 'Create new' — no default will be used." Do not proceed until a valid name is chosen. Load the chosen file's YAML frontmatter as `templateData`, note source as the chosen name.
  - If "Create new": follow the instructions in `questionnaire-style.md` to collect brand/style answers. Use those answers as `templateData`, note source as `"new"`.
- **If no template files exist:** follow `questionnaire-style.md` directly. Use answers as `templateData`, note source as `"new"`.

### 4. Resolve the feature slot

**If `arg2` was provided:**
- Check if `[APP_NAME]-ads/scenario/features/<arg2>.md` exists
- If found: load its YAML frontmatter as `featureData` and note source as `"<arg2>"`
- If not found: tell the user the feature was not found, list available files in `[APP_NAME]-ads/scenario/features/`, then stop

**If `arg2` was NOT provided:**
- List `.md` files in `[APP_NAME]-ads/scenario/features/` (strip `.md` from names)
- **If feature files exist:** ask via `AskUserQuestion`:
  - Question: "Feature — Use an existing feature or define a new one?"
  - Options: `"Pick existing"`, `"Create new"`
  - If "Pick existing": show up to 4 feature names via a second `AskUserQuestion`. If the user does not select a valid name (skips, provides no input, or types an unrecognized name), stop and say: "Please select a feature from the list or choose 'Create new' — no default will be used." Do not proceed until a valid name is chosen. Load the chosen file's YAML frontmatter as `featureData`, note source as the chosen name.
  - If "Create new": follow the instructions in `questionnaire-features.md` to collect feature answers. Use those answers as `featureData`, note source as `"new"`.
- **If no feature files exist:** follow `questionnaire-features.md` directly. Use answers as `featureData`, note source as `"new"`.

### 5. Name the scenario

Use `AskUserQuestion` to ask for a scenario name:
- Question: "Scenario — What should this scenario be called?"
- Options: `"main"`, `"v1"`, `"launch"`

Sanitize the name: lowercase, replace spaces with hyphens.

### 6. Synthesize and save the scenario

Combine `templateData` and `featureData` into a detailed scenario `.md` file. This file is a **creative brief** — not a raw data dump. `/create-ad` reads it as its sole instruction set.

The file goes to `[APP_NAME]-ads/scenario/<scenario-name>.md` and has two parts:

**Part 1 — YAML frontmatter:** all structured config fields from both `templateData` and `featureData` merged into a single flat block. Feature keys overwrite template keys on collision. This is the machine-readable config `/create-ad` uses to set up the canvas, fonts, colors, and timing.

**Part 2 — Markdown body:** a synthesized creative brief written in clear prose and structured sections. You must author this — do not just list raw answers. Use the collected data to write a coherent brief that tells `/create-ad` exactly what to build. Include:

- **Ad Narrative** — 2–3 sentences describing the overall story arc and tone of the ad
- **Features to Highlight** — numbered list; each item names the feature and describes how it should be shown visually (what the user sees on screen, what interaction or result is depicted)
- **Animation Sequence** — a timestamped breakdown of every scene, tied to the total length from frontmatter (e.g. for a 10s ad: `0–2s`, `2–5s`, `5–8s`, `8–10s`). Each entry describes what enters, how it enters (transition style + motion intensity from frontmatter), and what the viewer's eye should land on.
- **Copy** — exact text for every visible element: headline, subheadline, feature labels, CTA button label, tagline (if provided)

Example structure:

```md
---
resolution: 1080x1080
length: 10s
platform: Instagram
brand: MyApp
tagline: Built for the bold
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
feature_name: Smart Search
---

## Ad Narrative
A 10-second Instagram square ad for MyApp. Opens with the brand logo cutting in confidently, transitions into a clean demo of Smart Search, and closes with a bold CTA. Tone is modern and decisive — every frame earns its time.

## Features to Highlight
1. **Smart Search** — show the search bar with a query being typed; results appear instantly below with subtle stagger animation, conveying speed and intelligence.

## Animation Sequence
- **0–2s** — Logo reveal: MyApp wordmark slides in from the top (Slide transition, Moderate intensity). Background is deep purple (#6C47FF). Tagline "Built for the bold" fades in beneath.
- **2–7s** — Feature demo: phone mockup slides in from the right. User types "flights" into Smart Search; results stagger in one by one. Accent highlight (#FF5500) pulses on the first result.
- **7–10s** — CTA close: phone slides out left, CTA button "Try MyApp Free" scales up from center with accent color fill. Brand name reappears top-right. Loop holds on CTA for 1s before restarting.

## Copy
- **Headline:** MyApp
- **Tagline:** Built for the bold
- **Feature label:** Smart Search — instant results
- **CTA button:** Try MyApp Free
```

### 7. Confirm

Print:
> Scenario saved to `[APP_NAME]-ads/scenario/<scenario-name>.md`
> Template: `<template-source>` | Feature: `<feature-source>`
> Run `/create-ad <scenario-name>` to generate the animation.
