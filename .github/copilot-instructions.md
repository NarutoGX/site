<!-- Short, focused instructions for AI coding agents working on this repository -->
# Copilot instructions for this repository

This repository is extremely small and currently contains a single static HTML file: `index.httml`. The file appears to have a typo in the extension and malformed HTML structure (the `<head>` and `<body>` tags are out of order). Use the concrete details below to be immediately productive.

1. Repository snapshot
   - Single file: `index.httml` (note the extra `t` in the extension). Expect this to be a static site or placeholder. There is no package.json, build scripts, or tests in the repo.

2. Primary goals for edits
   - Fix obvious syntax issues first (e.g., `.httml` -> `.html` if appropriate, correct tag ordering in `index.httml`). Keep changes minimal and clearly documented in the commit message.
   - If creating new files, follow simple static-site layout patterns: put HTML files at repo root or in a `public/` folder, assets in `assets/` or `static/`.

3. Style and conventions
   - Keep HTML minimal and accessible. Use valid HTML5 structure: `<!DOCTYPE html>`, `<html>`, `<head>`, `<meta charset="utf-8">`, `<title>`, then `<body>`.
   - Avoid adding frameworks or build tools unless requested. This repo currently has no dependency management; introduce `package.json` or other manifests only after confirming the user's intent.

4. Examples from the codebase
   - `index.httml` currently contains:
     - DOCTYPE and `<html>` wrapper
     - Misordered `<head>` and `<body>` tags
   - When editing, prefer a minimal diff that corrects the order and file extension. Example fix: rename `index.httml` -> `index.html` and reorder tags so `<head>` wraps metadata and `<body>` wraps visible content.

5. Commits and PRs
   - Use small, self-contained commits. Title commits with the intent, e.g., "fix(html): correct index.httml -> index.html and fix tag order".
   - In PR description, explain why changes were made (fixing malformed HTML and probable typo). Include before/after snippets when helpful.

6. When to ask the human
   - If you plan to introduce a build system (npm, bundler, static site generator), ask before proceeding.
   - If you need to remove or rename files that might be intentionally named (e.g., `index.httml`), ask to confirm it's not deliberate.

7. Limitations and safeguards
   - Do not assume missing infrastructure (CI, tests). Avoid creating heavy infra changes without user consent.
   - Preserve any existing content unless the change clearly fixes an error or follows the user's explicit request.

8. Next steps a human might want
   - If the goal is to make a real static site, suggest adding a small README, a valid `index.html`, and optionally a `package.json` with a simple dev server script.

If anything here is incorrect or you want a different scope (e.g., initialize a static site generator, set up CI, or migrate to a full site), tell me and I'll update these instructions and make the changes.
