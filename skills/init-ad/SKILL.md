---
name: init-ad
description: Initialize the ads workspace for the current frontend project by creating the folder structure needed to build animated ads.
when_to_use: Use this once per project before any other ad skill. Do not invoke automatically — this is a one-time setup command that creates folders on disk.
allowed-tools: Read, Bash(ls *), Bash(mkdir *), Bash(touch *)
disable-model-invocation: true
---

## Steps

1. **Resolve the application name**
   - Look for `package.json` in the current working directory (root level only)
   - If found, read the `name` field from it
   - If `package.json` does not exist or has no `name` field, use `AskUserQuestion` with a single question:
     - Question: "What's the name of the app you're building ads for?"
     - Header: "App name"
     - Options (2 presets + allow custom):
       - Label: `Future-Best-App` — Description: "Placeholder for an ambitious app not yet named"
       - Label: `Small-Simple-App` — Description: "Placeholder for a lightweight utility or MVP"
     - Allow the user to type their own name via the "Other" option
     - Use the selected or typed value as the app name
   - Sanitize the name: lowercase, replace spaces with hyphens

2. **Check for existing init**
   - Check if a folder named `[APP_NAME]-ads` already exists in the current working directory
   - If it exists, stop and tell the user:
     > `/init-ad` has already been run for this project. The `[APP_NAME]-ads/` folder already exists. Use `/create-scenario-ad` to start creating a new ad scenario.
   - Do not proceed further

3. **Create the folder structure**
   - Create `[APP_NAME]-ads/` in the current working directory
   - Create `[APP_NAME]-ads/scenario/` — this is where ad scenarios will be saved
   - Create `[APP_NAME]-ads/scenario/templates/` — this is where templates will be saved
   - Create `[APP_NAME]-ads/scenario/features/` — this is where features will be saved
   - Create `[APP_NAME]-ads/ads/` — this is where rendered HTML animations will be saved

4. **Confirm success**
   - Tell the user:
     > Initialized `[APP_NAME]-ads/` with `scenario/` and `ads/` folders. You're ready to create your first ad — run `/create-scenario` to get started.
