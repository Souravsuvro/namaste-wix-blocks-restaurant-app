# AGENTS.md — namaste-wix-blocks-restaurant-app

This file used to be a generic app-builder sandbox contract (or did not exist). That contract is not the product.

Before any edit, read:

1. [`docs/engineering/REQUIREMENTS.md`](docs/engineering/REQUIREMENTS.md) — what this repository is, requirement by requirement, with status and stop rules.
2. [`docs/engineering/AGENT-GUARDRAILS.md`](docs/engineering/AGENT-GUARDRAILS.md) — toolchain and merge rules.
3. `README.md` if it exists.

## Rules

- Do not add features that have no requirement ID.
- Do not treat this checkout as a fresh sandbox demo.
- Do not merge to the default branch, force-push, or commit secrets.
- `python-pep8-reviewer` applies only to Python repositories.
- `github-ops` applies: bot branches (`dependabot/*`, `imgbot`, `gh-pages`) are not yours to commit on.

Default branch: `main`.
