---
name: agent_memory_learning_loop
description: Turn repeated agent work into durable memory and reusable skills — save decisions and quality rules, search before asking again, promote proven workflows into skills, delegate separable work, and run scheduled batches against a verified ledger.
---

# Agent Memory Learning Loop

Original playbook for an agent that improves from its own verified
results instead of restarting from zero each session.

## The loop

1. **Remember what lasts.** Save preferences, decisions, quality rules,
   and platform status to memory or topic files. Never store secrets:
   passwords, one-time codes, API keys, tax or identity numbers, bank
   details, or identity documents.
2. **Search before asking again.** Before answering about earlier work,
   search memory and read the original file. A summary never replaces
   the source when the detail matters.
3. **Promote proven workflows into skills.** After a workflow succeeds
   and will repeat, write it down as a skill: trigger, hard rules,
   workflow, QA gate, and lessons from real failures. One skill, one
   clear job.
4. **Improve skills from outcomes.** Approvals, rejections, platform
   errors, and operator corrections update the relevant skill, with the
   date and evidence recorded — not just reported and forgotten.
5. **Delegate separable work.** Long, independent pieces go to parallel
   workers with self-contained briefs; results are synthesized, not
   forwarded raw. Shared resources that run one at a time (a single
   browser profile) are never promised as parallel.
6. **Schedule with a ledger.** Recurring batches run on a schedule with
   a status ledger (live, scheduled, draft, held, not uploaded) and a
   duplicate cross-check before each run. Login walls, captchas, spam
   warnings, and repeated errors stop the batch and get reported once,
   exactly.
7. **Review for staleness.** Platform rules change and decisions get
   reversed. Periodically re-check skills and schedules; update or
   retire what no longer matches reality instead of leaving half-alive
   plans running.

## Standing rules that travel with the loop

- State cost up front; default to zero-cost routes and never start a
  paid signup, trial, or upgrade without explicit approval.
- Report what is verified, what is not, the exact blocker, and the next
  step. Accepted, queued, or scheduled is progress, not completion.
- A stopped stream stays stopped until the operator revives it by name;
  the latest instruction overrides earlier broad authorization.

## Periodic agent health protocol

A long-lived agent degrades in measurable ways: skills bloat and
overlap, core memory grows into every session's context, and "done"
reports drift away from evidence. The fix is not a third-party tool
that deletes automatically; it is a periodic read-only inventory plus
human decisions.

1. **Read-only inventory first, always.** Count skill folders,
   SKILL.md sizes, missing or broken frontmatter, duplicate or
   near-duplicate names/descriptions, and core-memory size and
   duplicate headings. The checker must not write or delete anything
   in the workspace it inspects; secret-like patterns are reported
   as counts per file only, values never displayed. Tools that read
   secrets or auto-delete memory/skills are the highest risk: never
   run them against the real workspace; take only the abstract
   pattern, clean-room.
2. **Written capacity limits.** More than 60 skill folders, a
   SKILL.md over 20 KB, or core memory over 15 KB is a warning, not
   a deletion verdict. Act in impact/risk order: fix frontmatter,
   merge near-duplicate skills, split giant skills into skill plus
   on-demand reference files, move memory detail into topic files
   leaving summary plus pointer. Archive before deleting.
3. **Mechanical evidence before claiming done.** Every "done" claim
   points at machine-checkable evidence: the file exists at its
   path, tests pass with their output, the commit or link is
   verified by readback. A claim with no evidence, or missing
   evidence, is reported as not done, not wrapped in confident
   language.
4. **Human review before delete/change.** Diagnosis and cleanup
   proposals stay separate: the checker emits proposals ordered by
   impact/risk, the operator decides. Before any cleanup: back up
   workspace/skills/memory, write down the rollback, do one small
   batch, verify, then continue.
5. **Three roles only for high-risk decisions.** Proposer,
   challenger, and evidence checker cost time and tokens; reserve
   them for hard-to-reverse decisions (mass deletion, guardrail
   changes, public publishing), not routine work. Routine work needs
   only the mechanical evidence in point 3.
6. **Measure, do not vibe.** Record before/after numbers for every
   cleanup (skill count, memory bytes, near-duplicate pairs) in a
   ledger; promote the lesson only when numbers improve without
   regression.

## No-bluff evidence gate before reporting done

Never report "done" with adjectives alone. Every completion claim
must pass a mechanical evidence gate (a small stdlib checker that
verifies records and never executes commands from its input):

1. **Atomic claims.** One claim = one checkable result; split
   "everything is done" into per-deliverable claims.
2. **Evidence attached.** Each claim carries at least one of: an
   existing non-empty evidence file (hash recorded), a commit, or
   a live link that was opened and read back. No evidence means
   rejected, not reported as done.
3. **Code work needs exit code + diff.** Record the command, its
   exit code (must be 0), and an output tail; a claim that files
   changed needs a non-empty diff stat. A nonzero exit, or a test
   that never ran, means not done — say so plainly.
4. **Real logs and tests, not summaries.** Every number in a
   report must point at its source (tool output, remote readback,
   probe result). An independent judge worker is reserved for
   high-risk, hard-to-reverse claims; routine work uses the
   mechanical gate.
5. **Undo recorded before destructive actions.** Backup plus
   rollback steps written first; no rollback, no run.
6. **No auto-approve.** Approval is the operator's gate.
   Keep-alive, probe, or hook machinery that approves its own
   approval cards, self-installs, or edits its own guardrails is
   rejected regardless of claimed time savings.
7. **Stuck means report the blocker.** Login walls, 403s, rate
   limits, missing permission: report the exact blocker, what is
   verified, and what is not. Learning new methods from public
   sources requires operator confirmation and clean-room
   adaptation; quota monitoring via account cookies/tokens is
   rejected.
