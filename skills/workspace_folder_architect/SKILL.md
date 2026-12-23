---
name: workspace_folder_architect
description: Design or tidy a working folder into a workspace both agents and humans can follow — numbered folders as sequence, a markdown contract per stage, end-of-stage checks. Use for repeated, checkable work; approval before any file moves, and not when one saved prompt is enough.
---

# Workspace Folder Architect

Folder structure as workflow: the tree itself tells the next agent or human what happens first, what each stage reads and writes, and how to know a stage passed.

## Hard rules

1. Propose first, move later: the migration map needs owner approval before a single file moves. Back up or commit to git first.
2. Stale files are archived to an archive folder, never deleted. Deletion only on the owner's explicit instruction.
3. Secret files (credentials, identity documents, finances) are not opened, read, or summarized without need; at most they move intact exactly as the approved map says.
4. If the work fits one saved prompt, say so and do not build a workspace. Three real stages beat seven imaginary ones.
5. Zero-cost: plain folders and markdown, no paid tools.

## Primitives

- **Sequence:** numbered folders (01-, 02-, ...) for ordered stages; one stage's output is the next stage's input.
- **Shelf:** a folder of same-shaped items from one template (clients, episodes, batches, monthly reports).
- **Catalog:** one small file at the root pointing downward — what this is, where things are, where to start for each task. Short, directional only, holds no content itself.

## Workflow

1. **Build mode:** draw the process out of the owner's account — stages, checks, what stays fixed versus what changes each run — then scaffold the smallest structure that holds it.
2. **Tidy mode:** inventory the folder, label every file (catalog, contract, template, product, stale), find who points at whom, propose the target tree plus a move map, and wait for approval.
3. **Stage contracts:** each stage gets a short markdown contract — goal, inputs read, outputs written, and the pass/fail check at the end of the stage.
4. **Stage-local context:** one stage loads only the context it needs; never force an agent to read the whole workspace for one step.
5. **Walk test:** an agent or human with no memory must be able to orient, act, and report status from the files alone.
6. **Name collisions:** watch case-insensitive filesystem collisions (Windows/macOS) when renaming contract files; check before overwriting.
7. **Handover:** final tree, executed move map, archive contents, and how to add a new shelf item from the template.

## Limits

Fits sequential, checkable, repeated work. Real-time multi-user collaboration, public services, and automatic mid-pipeline branching still need framework code; say so plainly instead of stretching folders to cover them.

## QA gate

- No file moved before the map was approved; nothing deleted, stale items archived and listed.
- Walk test passes with a cold reader.
- Every stage contract states inputs, outputs, and its end check.

## Attribution

Original clean-room playbook informed by general folder-workflow concepts (RinDig/icm-architect, MIT; the ICM method from the public Van Clief & McDermott paper). No upstream text, templates, or scripts were copied and nothing was installed.
