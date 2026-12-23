---
name: repo_agent_readiness_ops
description: Audit a coding repo for AI-agent readiness — read-only first pass over manifests, CI, existing agent instructions, and sensitive paths; a gap report; lean instruction scaffolding only after owner approval; plus selective, safe-to-share context packages and a local code-impact map. Not a full security audit.
---

# Repo Agent Readiness Ops

Make a codebase safe and navigable for a coding agent — any agent, not one vendor — without installing scripts, hooks, or tooling into it.

## Hard rules

1. The first pass is always read-only. Nothing is written, changed, or deleted before the owner approves the gap report and the scaffold plan.
2. Never run repo scripts (install, postinstall, hooks, Makefile targets) during the audit. Reading is allowed; executing is not.
3. Sensitive paths (`.env`, credentials, keys, customer data) are recorded by name only. Their contents are never opened, copied, or summarized.
4. Hooks and auto-permissions are never installed silently: a hook runs with the user's full rights, so each one is proposed in writing and approved individually, or not installed at all.
5. Zero-cost by default: the audit and plain markdown. Paid tools only when the owner approves the cost up front.

## Workflow

1. **Read-only inventory:** git status (branch, changed files), project manifests (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Makefile`), CI workflows, existing agent instruction files (`AGENTS.md` and similar), `.gitignore`, and the top-level folder structure.
2. **Gap report:** agent instructions missing, bloated, or contradictory; build/test/lint commands detected from manifests and CI (never guessed); sensitive paths not yet ignored; rules that should be per-folder but are mixed into the root. Every finding points at its evidence file.
3. **Ask sparingly:** at most 3–5 questions that change the outcome (the official test command, folders that must not be touched, instruction language). Everything else uses stated defaults.
4. **Scaffold after approval:** a lean root instruction file (what the project is, official commands, hard limits, folder map), per-folder rules only for folders whose rules genuinely differ, and `.gitignore` additions for sensitive paths. Merge with existing files, never overwrite; show the diff before commit.
5. **Orientation test:** an agent or person with no prior context must be able to answer from the scaffold alone: what is this project, how is it tested, what must not be touched. Failure means fix the scaffold, not enlarge it.
6. **Handover:** the gap report, the approved diff, and a list of what was deliberately not installed (hooks/permissions) with reasons.

## Selective context packages (never pack the whole repo)

When repo context must be shared with another agent or model, build the smallest package that serves the task:

1. **Write the question first.** One sentence: what decision or fix must this package answer? Files that do not serve it stay out, however interesting.
2. **Map before contents.** Folder structure, manifests, and agent instructions first; file contents only for modules the question actually touches. A module summary or interface beats full contents when it suffices.
3. **Exclusions always win.** Honor `.gitignore`, then add: `.env` and variants, keys/certificates, credentials, customer data, binaries, build output, and giant lockfiles (the manifest carries the versions). Sensitive paths are named only, never opened.
4. **Scan for secrets before the package leaves.** Search selected files for token/key/password patterns; a hit means the file is removed and the owner told — never silently redacted and sent anyway. An automated scan reduces risk; it does not eliminate it.
5. **State the size budget.** Set a limit (file count and total KB) before selecting; if it is exceeded, narrow the question or split by module — never raise the limit silently. Record the estimated package size in its manifest.
6. **Package manifest is mandatory.** Files included, files deliberately excluded with reasons, source commit/branch, and creation date — so the recipient knows exactly what they did NOT see and does not conclude from holed context.
7. **Single-use packages.** Built for one task, not kept as a second copy of the repo, never uploaded to a third-party packing service, and deleted or git-ignored after the task. Proprietary code and personal data go to no service without the owner's explicit approval.

## Code-impact map (answer without opening every file)

1. **Map once, per commit.** From the read-only inventory, write one map file (for example `CODEMAP.md` in the working folder, not in a client repo without permission): module → main files → public functions/classes → who calls them → tests that cover them. Record the commit/branch and date; a map without its source commit is stale.
2. **Build from search, not guesses.** Fill the map from exact-name searches for definitions and callers, manifests, and test lists. Sensitive paths are not indexed by content — names only. No index server, no code uploaded to third parties.
3. **Answer impact from the map first.** For "what breaks if X changes": read X's map row (direct callers, one layer of indirect callers, related tests), then open only files on the impact list — not everything that might be related.
4. **Pick tests by impact, not all tests.** Run the affected module's tests plus its callers' tests; record which tests were deliberately not run and why. Measure any claimed time saving yourself before reporting it.
5. **Update the map as code changes.** Any change that adds or removes a public function or caller updates its map row in the same task; a stale map is more dangerous than none, because agents trust it.
6. **The map is not proof.** Before changing code, verify the most important impact points in the original files. The map saves reading; it does not replace the reading that decides.

## QA gate

Scope stays narrow: this is repo readiness for agents, not a full security audit, not skill authoring, and not general folder tidying. The work is done when the first pass changed nothing, the gap report cites evidence files, the scaffold passes the orientation test, sensitive paths were named but never opened, and anything not installed is listed with its reason.

## Attribution

Original clean-room playbook informed by general concepts from shifulegend/claude-ready (MIT), yamadashy/repomix (MIT), and DeusData/codebase-memory-mcp. No upstream text, scripts, templates, or hooks were copied, installed, or run; the context-package pattern is deliberately inverted to selective and minimal.
