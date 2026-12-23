---
name: planning_with_files_ops
description: Keep multi-step agent work resumable with one folder per task — plan, verified state, and append-only log as plain Markdown — so a reset context, a new session, or a parallel worker continues without repeating finished steps or mixing tasks.
---

# Planning With Files Ops

Original playbook. Long work fails when its state lives only in chat
context. Three small files per task carry it instead.

## One folder per task

1. `plan.md` — goal, numbered steps, the done-criterion for each step,
   and the hard rules (pacing, budget, platform limits).
2. `state.md` — last verified status: finished steps with evidence
   (URL, ID, timestamp), the step in progress, the exact blocker, and
   the next step. Update it as each step lands, not at the end.
3. `log.md` — append-only run notes: time, what was tried, result,
   exact error text, decision. Old entries are never edited.

## Rules

1. **Read state before acting.** A scheduled or resumed run reads
   `state.md` first and never repeats a step already proven done. This
   is the duplicate-upload, duplicate-post, duplicate-bid guard.
2. **Parallel tasks never share state files.** Cross-task summaries are
   written separately; mixing state is how batches corrupt each other.
3. **Evidence, not claims.** "Done" requires something checkable: a URL,
   an ID, a screenshot, a timestamp. Without evidence the status is
   "unverified", written as such.
4. **Record blockers exactly.** Verbatim error text, time, and what was
   already tried, so the next run does not repeat a dead end.
5. **No secrets in plan files.** Passwords, one-time codes, API keys,
   identity or tax numbers, and bank details never enter these files.
6. **Close cleanly.** When the task ends, mark the plan complete,
   archive the final state, and report the outcome once.

## Handoff checkpoint

When a session ends, an agent changes, or context is about to reset,
write one short checkpoint block into `state.md` — not a transcript:
confirmed requirements, decisions made, verified progress with evidence,
open blockers, and the single next action. The next agent resumes from
the checkpoint instead of re-asking the operator.
