# Requirements completion register — namaste-wix-blocks-restaurant-app

| Field | Value |
|---|---|
| Repository | [Souravsuvro/namaste-wix-blocks-restaurant-app](https://github.com/Souravsuvro/namaste-wix-blocks-restaurant-app) |
| Default branch | `main` |
| Visibility | public |
| Primary language | JavaScript |
| Last push seen | 2026-12-10 |
| Audit date | 2026-12-27 |
| Auditor | Requirements pass under the github-ops rules. Tree, README, and open PRs. Not a runtime test. |
| Source of truth | This file for scope. Existing non-boilerplate `AGENTS.md` / `CLAUDE.md` / `PLANNING.md` still win on contributor mechanics. |

## Purpose

Wix Blocks app for restaurant ordering, table reservations, and delivery, aimed at the Wix App Market.

- **Live:** Wix app, not a standalone Vercel site.
- **Host:** Wix Blocks (`wix.config.json`, `wix-blocks/`).
- **Stack evidence:** JavaScript, `business-data.json`, `backend/`, `tests/`, `CLAUDE.md`.
- **GitHub description:** Wix Blocks Restaurant App — Food ordering, table reservations, and delivery management for Wix App Market (258M+ users). Built with Wix Bloc

## How a human or an agent must use this file

1. Do not start work that has no requirement ID below.
2. If the task is missing, add a requirement with status `NOT_STARTED` in the same PR, before the code.
3. Do not move a requirement to `DONE` without evidence (path, test command, or URL).
4. Status values: `DONE`, `PARTIAL`, `NOT_STARTED`, `FROZEN`, `OUT_OF_SCOPE`, `OPEN`, `UNVERIFIED`.
5. `OPEN` means an existing branch or pull request already tracks it. Do not start a second solution.
6. Do not merge to the default branch unless the owner explicitly says to merge.
7. Bot branches are not product branches: `dependabot/*`, `imgbot`, `gh-pages`. Never commit product work onto them.

## Branches at audit time

Human or long-lived branches (this register is committed here):

- `fix/phase-1-business-data-sync`
- `main` **(default)**

Bot or publish branches (left untouched on purpose):

- `dependabot/npm_and_yarn/npm_and_yarn-16d367a126`

## Open pull requests (do not merge from a docs pass)

- #2 build(deps): Bump the npm_and_yarn group across 1 directory with 6 updates (`dependabot/npm_and_yarn/npm_and_yarn-16d367a126` → `main`)

## Register

### REQ-WB-001 — Ship as a Wix Blocks app

- **Status:** `DONE`
- **Priority:** P0
- **Statement:** The distributable shall remain a Wix Blocks app. Headless Next.js work belongs in `namaste-wix-headless-nextjs`, not here.
- **Rationale:** Two repos already split those shapes.
- **Acceptance:**
  - [x] `wix.config.json` and `wix-blocks/` exist
- **Evidence:** Root tree.
- **Stop rule:** Do not add a Next.js app to this repo.

### REQ-WB-002 — Business data sync

- **Status:** `OPEN`
- **Priority:** P0
- **Statement:** Branch `fix/phase-1-business-data-sync` shall be the place where Gien business facts are corrected. `main` shall not grow a third copy of hours and phone numbers.
- **Rationale:** The open fix branch is the signal.
- **Acceptance:**
  - [x] Branch exists
  - [x] `business-data.json` exists
- **Evidence:** Branch list.
- **Stop rule:** Do not hard-code a different restaurant to 'make the demo pop'.

## Toolchain — what is allowed to touch this repository

These tools are connected to the owner. They are not all in scope here.

| Tool | Rule for this repo |
|---|---|
| GitHub (`github-ops`) | Source of truth. Read this register before editing. Do not merge to the default branch, force-push, delete branches, or close issues without an explicit instruction. |
| Python PEP 8 reviewer | Does not apply. Do not reformat this repo with PEP 8 or Black. |
| Vercel | Not evidenced at the repo root. Do not add Vercel as a drive-by. |
| Netlify | Not evidenced. Do not add Netlify beside an existing host. |
| Figma | Design reference only if a file URL is already in the repo. Do not redesign the UI from a blank file. |
| HyperFrames by HeyGen | Video only if a requirement ID in this register asks for video. |
| Metricool, Canva, Gamma | Marketing side-tools. Do not import their exports as application source, and do not put client tokens in git. |
| Whop | Not a payment rail unless a requirement names Whop. |
| ClickUp, Excalidraw, Google Drive | Notes, diagrams, and assets. They do not override this register. Do not dump Drive folders into the repo. |
| Wix | Only if this register or `wix.config.json` / `wix-blocks/` says this is a Wix app. |

If a tool is not named by a requirement, leave it alone.

## Verification note

This audit did not install dependencies, run test suites, or click through production. `DONE` means the repository already documents or contains the artifact. `PARTIAL` means the contract is written and the behavior was not re-executed. Re-check before telling a client the feature is finished.
