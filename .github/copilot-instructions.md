## Repo snapshot

- Single-page static project. The repository currently contains a single root file: `index.html` (empty at the time of inspection).
- No build, package manifest, CI, or tests were found.

## Purpose for an AI coding agent

This file gives immediate, actionable context so an AI agent can be productive with minimal human guidance. Focus on making safe, smallest-surface changes (edit `index.html`, add assets under the repo root, and add minimal project metadata when introducing a build).

## Contract (inputs / outputs / success criteria)

- Inputs: edits to files under the repo root (commonly `index.html`, `assets/`, `css/`, `js/`, or new manifest files such as `package.json`).
- Outputs: a working static page viewable by opening `index.html` in a browser; or a minimal build setup (if you add tooling) with reproducible `npm install` / `npm run build` steps recorded in README.
- Success: changes are small, build-free (unless you intentionally add a build), and include a short README describing how to run locally.

## What to look for (key files / places)

- `index.html` — primary entry. If making UI changes, edit this file. Keep things self-contained unless adding a clear `assets/` or `src/` folder.
- `.github/` — where this file lives. If you add CI or conventions, update this file.

## Project-specific patterns and conventions (observed)

- No package manager detected: prefer to avoid introducing heavyweight toolchains without adding a `package.json` and README that documents why.
- Prefer editing `index.html` in-place for UI changes. If you add JS/CSS, place them under `/assets` or `/static` and reference with relative paths.

## Developer workflows (discovered & recommended)

- Run / preview: open `index.html` in a browser (double-click or use a local static server). Example quick server (agent note): `npx http-server .` only if you add a `package.json` and document it in README.
- Add a minimal README whenever you introduce a build or test step. Document exact commands and required Node/Python versions.

## Examples (concrete edits an agent can make)

- To add a script bundle: create `assets/app.js` and add <script src="assets/app.js"></script> near the end of `index.html`.
- To add styling: create `assets/styles.css` and add <link rel="stylesheet" href="assets/styles.css"> to the document head.

## Safety and scope rules for agents

- Do not add global toolchains or large dependency manifests without creating a short README that documents why and how to use them.
- Keep pull requests small and focused (single feature or fix). Include a 1–2 line description and a local verification step (e.g., "Open index.html and confirm button X appears").

## When to ask for clarification

- If a change requires a new build system, test framework, or infra (CI), ask the human owner before proceeding.

## Follow-ups and housekeeping

- If you add new top-level patterns (e.g., `src/`, `dist/`, `package.json`, CI workflows), update this file with brief instructions and examples.

---
If anything in this file is unclear or you'd like more specific agent behaviors (commit messages, branching, or PR templates), tell me what to include and I will iterate.
