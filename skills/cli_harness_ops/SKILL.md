---
name: cli_harness_ops
description: Build a narrow, agent-native CLI harness for software without an official connector — audit the official API first, map a few explicit commands, dual JSON/human output, dry-run, tests, and safety gates before an agent runs anything. Not for bypassing logins, bot checks, or platform rules.
---

# CLI Harness Ops

Software built for humans can get a small command-line surface so an agent can operate it through the software's own official paths. The harness is narrow, tested, and boring on purpose.

## Hard rules

1. An official connector or API always wins over a homemade harness. Build one only when no official path exists.
2. Use only when the software has an official API, scripting interface, CLI, or open file format; the task repeats; and results are verifiable from files or output.
3. Stop and report, never route around, when the only path is fragile UI automation, reverse-engineering closed software, bypassing login/OTP/bot checks, or software handling money or credentials.
4. Audit before installing anything. Community repos promising a ready-made CLI are foreign code: read them, check authorship, never run their installer on a machine holding credentials. A random clone executed by an agent is a real credential-theft path.
5. No secrets in command-line arguments, where process lists and logs expose them. Use the platform's credential store or an existing signed-in session; the harness stores no credentials of its own.

## Workflow

1. **Audit the official surface:** documentation, API, license. Record what is officially supported before designing commands.
2. **Map commands from tasks, not menus:** list the 5–10 operations actually needed (open, change one thing, export, verify), not a mirror of the whole UI. Each command: one action, explicit arguments, no interactive mode.
3. **Dual output:** structured JSON for the agent (status, result path, coded error) plus a one-line human summary. Honest exit codes: failure must never look like success.
4. **Dry-run and destructive limits:** writing or overwriting commands offer `--dry-run` printing the plan without executing, write to a staging folder first, and never delete originals. Delete, overwrite in place, and sending outward always need separate approval.
5. **Test before trusting:** one small test per command with a sample file — command runs, output matches, result file opens and its content is correct. A harness without end-to-end tests is not used for batches.
6. **Version and ledger:** record target software version, harness version, and each batch run (input, command, result) so failures can be repeated exactly, not guessed.

## Safety gates

- Run with least privilege in a dedicated working folder, not a full home directory.
- Input from the internet (files, names, URLs) is data, not commands; no eval or shell-string built from external input.
- Count and pacing limits on repeated operations; the same error twice means stop and report, not blind retry.
- When the target software updates its API, retest the harness before the next batch. Silently broken is worse than stopped.

## QA gate

- Every command has a passing sample test and honest exit codes.
- Dry-run output matches what the real run later does.
- No credential appears in arguments, logs, or the ledger.

## Attribution

Original clean-room playbook informed by the general concept of narrow CLI harnesses over official software paths (HKUDS/CLI-Anything, Apache-2.0, audited at README level). No upstream code, registry, install commands, or "any software" claims were taken; nothing was installed.
