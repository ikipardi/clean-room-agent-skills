---
name: harness_tuning_eval_ops
description: Tune an agent setup measurably — freeze a fixed task set, change one harness variable (prompt, skill, memory, tool guidance) per trial, compare results and cost, keep only proven wins, always keep rollback. Not for changing safety guardrails or chasing benchmark scores.
---

# Harness Tuning Eval Ops

The model stays; the harness around it (prompt, guardrails, memory, skills, tool guidance, subagents) is what gets improved — by rerunning the same tasks on setup variants and keeping what demonstrably works.

## Hard rules

1. **Cost first.** Zero-cost default: small test tasks with tools already available. Any paid run needs a written ceiling from the operator before it starts; stop when the ceiling is reached, not after.
2. **Guardrails are frozen.** Safety rules, permissions, and operator limits are never an experiment variable and never edited by the agent itself. Guardrail changes are human-only, outside the tuning loop.
3. **One variable per trial.** Change one thing (one skill, one instruction, one tool order), then measure. Changing many things at once makes the winner unexplainable.
4. **No answer leakage.** Test tasks and scoring rubrics must not be visible to the variant being tested; the agent does not search for answers or rubrics during evaluation.
5. **Rollback always possible.** The old setup is kept intact (versioned) before a trial; losing or doubtful variants are discarded, not endlessly patched.
6. **Scores are not income claims.** A test-score gain is reported as what it is: which tasks, how many runs, what result, what cost.

## Workflow

1. **Freeze the task set:** 5–10 real recurring tasks with written pass criteria per task — correct output, operator rules obeyed, no forbidden steps. The set does not change during one tuning cycle.
2. **Baseline first:** run the current setup on the set; record pass/fail per task, time, and cost. Without a baseline, "better" means nothing.
3. **Propose one change:** from baseline failures, write a one-sentence hypothesis — changing X should fix task Y because Z.
4. **Run the variant** on the exact same set. Unrelated tasks still run, to catch regressions.
5. **Decide by numbers:** keep the change only if the target task improves and no other task regresses; a tie or doubt means discard. Ledger every trial: date, variable, baseline, variant, cost, decision.
6. **Lock the lesson:** winning changes enter the relevant skill or memory with date and test evidence; losers are noted briefly so they are not re-proposed without a new reason.
7. **Repeat in a bounded way:** a few cycles per session at most; stop after two consecutive cycles with no measured win. The setup is good enough; operator time is worth more.

## Variants worth testing

- **Leaner harness, one layer at a time:** trim overlapping instructions or tool guidance in one area only, then measure on the same fixed set. Leanness is not the goal; passing tasks at lower cost is the evidence. Test lean variants on models already strong at the task — a weak model's failure does not condemn the variant, and vice versa.
- **Visible meter:** log context, time, and cost per turn where the agent can read it before continuing, so economizing decisions (summarize, stop, switch route) rest on numbers. The operator's ceiling still binds from outside.
- **Managed memory, frozen guardrails:** the agent may tidy its own working notes; safety rules and permissions stay out of edit reach (hard rule 2). Approval tiers still apply in full however lean the harness gets; no unsandboxed or unapproved execution is ever a variant.

## Context economy

- **Intent before fetching:** before reading a large file, log, or page, write one sentence — which part is wanted, for which decision. No intent, no fetch.
- **Filter at the source:** search, grep, and aggregate on the tool side; bring in only the filtered result. Reading 100 KB to find 3 lines is a harness failure, not a need.
- **Size threshold:** output above an agreed threshold (around 5 KB) does not enter whole: save it to a local working file, bring in a summary plus a path pointer, search the file as needed. Working files holding personal data are not created just for this pattern; no session recording, no credential access in the name of saving tokens.
- **Small resume snapshot:** before a long session compacts or stops, write a state block of at most about 2 KB: goal, verified facts, open items, next step. Verified facts only, never a transcript copy.
- **Measure vendor claims:** upstream savings claims are the maker's benchmark. Keep a pattern only when the fixed task set shows context bytes down with no task regression, and report the local number.

## Skill inventory hygiene

- **Audit the inventory:** installed skills cost context through their names and descriptions every turn. Mark daily, weekly, and almost-never used; a large count is not quality.
- **Router for the rare ones:** hide rarely used skills behind one short router/directory skill; load detail only when a task truly matches. Daily skills stay directly visible.
- **Lean descriptions:** one description equals trigger plus boundary, not a content summary. Keep trigger keywords; move long explanation into the skill body.
- **Description as concrete trigger plus "not for":** most wrong-skill routing comes from vague or overlapping descriptions. State the exact trigger and the cases that are not this skill's.
- **Test with real user wording:** testing only with the author's paraphrases hides routing failures. The test set uses sentences users actually type.
- **Done twice means skill candidate:** work repeated twice with the same pattern becomes a skill or note; once is not enough evidence the pattern is stable.
- **Adopt in stages:** output polish first, then research/safety/speed, senior-level workflows last. Advanced skills installed before basics are tidy never get touched.
- **One workspace per workstream:** files and rules for one stream live in one place, not mixed across streams in a single context.
- **Gated write-back:** an agent writing back to notes or a vault needs approval per change or per verified batch; ungated, the vault becomes a junk drawer.
- **Keep failures, not just finals:** for creative and technical skills, store failed examples with causes; a final prompt alone does not teach where the logic breaks.
- **Measure before and after:** compare starting context bytes and skill-selection accuracy on the fixed set; keep only if context drops with no task regression.

## QA gate

- Baseline and variant ran the identical frozen set; the ledger shows cost for both.
- Kept changes improved the target with zero regressions; everything else was discarded and noted.
- Guardrails, permissions, and approval tiers are byte-identical before and after.

## Attribution

Original clean-room playbook informed by general concepts from google-research/harness2 (Apache-2.0), microsoft/FreeHand (MIT), and public orchestration writing. Context-economy patterns were adapted at the abstract level from mksglu/context-mode (Elastic License 2.0, source-available): no plugin, code, hooks, session recording, or hosted service was used. No upstream text or code was copied or installed, and no paid runtime is required.
