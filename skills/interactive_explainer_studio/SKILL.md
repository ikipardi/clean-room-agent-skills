---
name: interactive_explainer_studio
description: Build a step-by-step interactive explainer — an explorable diagram or model, narration, and prediction exercises — as one self-contained offline HTML file, with every on-screen number computed by a real model rather than written by hand. Use for teaching a mechanism, algorithm, or process the reader controls; not for copying a brand's visual identity or using assets without clear rights.
---

# Interactive Explainer Studio

One offline HTML file the reader drives: a working model, 5–7 guided steps, and
prediction exercises scored by the model itself. Where a rendered explainer video
fixes the pace, this format hands control to the reader — pause, rewind, push the
parameters to their extremes, and see the numbers move because they are computed,
not typed.

## Hard rules

1. **Numbers come from the model.** Every value on screen is produced by a model
   that is actually computed at runtime, never hand-written into the scene. If the
   model is simplified, its assumptions are stated on the page; never claim
   scientific verification beyond what the sources support.
2. **One self-contained offline file.** No CDN, no API key, no account. Any library
   used is clearly licensed and embedded locally; the file must work with the
   network off.
3. **Own or clearly licensed assets and IP only.** Images, icons, fonts, sounds,
   and data are the operator's own work or carry a clear licence recorded with the
   deliverable. No third-party characters, mascots, logos, or brand identities
   without the rights to use them, and no imitating a well-known brand's visual
   identity — borrow readability principles only.
4. **Voice is optional and honest.** Narration, if any, comes only from tools
   already available to the operator; never clone another person's voice, and
   never promise studio quality. AI-generated or AI-assisted visuals and voice
   carry the AI/synthetic-content label wherever the publishing platform's rules
   require one.
5. **Zero-cost by default.** Heavy rendering or checking (WebGL, headless-browser
   passes) is declared up front when the reader's or client's device may be
   limited, with a lighter fallback offered.

## Workflow

1. **Intake:** topic, audience, the one question the explainer must answer, and the
   fact sources (manual, client data, public references). Client data is real data
   supplied for the job, never invented example figures presented as real.
2. **Choose the form by subject:**
   - Machines, physics, physical objects: a labelled 2D/3D cutaway the reader can
     rotate or slide, with parameter controls.
   - Algorithms and systems: a tactile 2D instrument — buttons, sliders, live
     numeric readouts, steps that move forward and back.
   - Business or operational processes: a flow map with the status of each stage
     and a worked example from real supplied data.
3. **Write the model first:** variables, formulas or rules, control ranges, and
   "what if" variants. Test the model against known values before building any
   scene on top of it.
4. **Build the scene from model state:** drawing, readouts, and exercise challenges
   all read the same state — never a copied set of numbers that can drift from
   the model.
5. **Sequence 5–7 steps:** one idea per step, the visual highlight follows the
   narration, and the reader can pause and repeat any step.
6. **Add prediction exercises:** the reader guesses the outcome before running
   the model, and the answer is judged by the model, with the reasoning shown.
7. **Verify, then deliver:** open the file and check console errors, extreme
   control values, light and dark themes, and small screens. A second reviewer —
   one pass for concept, one for visuals — reads it without the maker's context.
   Deliver the single file plus a note of model assumptions and accuracy limits.

## QA gate

- Every displayed number traced back to a model computation; spot-check extremes
  and boundary values against hand calculation or the source.
- File opens offline with no console errors, no external requests, and no missing
  embedded assets; controls remain usable at small-screen sizes in both themes.
- Asset and licence ledger complete: everything embedded is operator-owned or
  clearly licensed, no third-party characters or marks, AI labelling applied
  where the destination platform requires it.
- Assumptions and accuracy limits written on or with the page; no claim stronger
  than the sources. One failed check means held and fixed, not shipped around.

## Attribution

Original playbook, conceptually inspired by the general idea of
Aaryan1524/Visualize (MIT). No upstream text, code, engine, assets, or lessons
were copied, and the upstream project was not installed; no cloud text-to-speech
is used.
