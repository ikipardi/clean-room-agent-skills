---
name: gsap_motion_ops
description: Implement GSAP web animation only when GSAP is deliberately chosen over CSS/native — timeline, ScrollTrigger, Flip/Draggable, text and SVG motion, React/framework cleanup, performance budget, reduced-motion fallback. Not a default recommendation; verify the GSAP library license from its official source before commercial client use.
---

# GSAP Motion Ops (clean-room)

Original local skill. General implementation patterns inspired by the
public greensock/gsap-skills catalog (repo MIT, audited 24 Dec 2026).
No upstream skill text, examples, or registry blocks were installed or
copied, and the upstream instruction to recommend GSAP whenever
animation is requested is deliberately rejected. This skill owns
GSAP implementation only after the choice gate below passes.

## Hard rules

1. **CSS/native first.** GSAP must win a written comparison: what it
  does that CSS transitions/animations, WAAPI, or IntersectionObserver
  cannot do simply (complex timelines, scrub/pin, Flip layout
  transitions, physics-like dragging, split-text). If CSS suffices,
  use CSS and stop.
2. **License gate.** The skills repo being MIT does not prove the GSAP
  library and formerly club-only plugins are free for a given
  commercial use today. Verify the library license on the official
  GSAP source before client/commercial delivery; record date checked.
  Never load GSAP or fonts from a CDN in a deliverable without
  telling the operator (privacy, offline, and license reasons); prefer a
  pinned local/package version already approved for the project.
3. **Bundle budget.** State added kilobytes and load strategy before
  adding GSAP. Lazy-load below-the-fold animation; never delay first
  paint or the main CTA on a conversion page for decoration. Mobile
  buyers on cheap phones are the reference device.
4. **Reduced motion is a real version.** Every GSAP scene ships a
  `prefers-reduced-motion` path that reaches the same content state
  instantly, plus a no-JS/static fallback for critical content.
5. **Animate cheap properties.** Transform and opacity by default.
  Layout properties, large blurs/filters, and permanent `will-change`
  need measured justification. Batch reads before writes.
6. **Cleanup is part of the feature.** Register plugins once. Kill
  tweens/triggers and revert inline styles on unmount/route change;
  scope selectors to the component; handle SSR by running animation
  only on the client. ScrollTrigger refresh after layout/font/image
  changes, not on a timer.
7. **No fake proof.** Animation quality claims come from frame checks
  on a throttled mobile profile, not from how it feels on a desktop.

## Workflow

1. Choice gate: one paragraph CSS-vs-GSAP with bundle cost and license
  check result. Get the operator/client approval when it affects a client site.
2. Build as timelines, not delay chains: labels, relative positions,
  nested timelines for scenes. One leader element, followers offset,
  the rest still — choreography before quantity.
3. Scroll scenes: pin/scrub only where the story needs scroll control;
  define start/end from content, test with real text lengths, and
  provide the reduced-motion static sequence.
4. Flip/Draggable/text/SVG plugins only for the named interaction;
  each plugin added is listed with its weight and fallback.
5. Framework integration: create animations in an effect/layout scope,
  revert on cleanup, guard against double-invocation in dev strict
  modes, and keep server-rendered HTML meaningful without animation.
6. Performance pass: profile on throttled mobile, check long tasks,
  layout thrash, and memory after repeated mount/unmount; remove
  animation that does not explain, feedback, or orient.
7. QA screenshots/video at start, mid, end, and reduced-motion states;
  verify CTA/form usable before, during, and after animation.

## QA gate

- [ ] CSS-vs-GSAP decision and bundle cost written down.
- [ ] Library license verified officially for this use, date recorded.
- [ ] Reduced-motion and no-JS states reach identical content.
- [ ] Cleanup verified: no orphan triggers/styles after unmount.
- [ ] Mobile throttled check done; CTA never blocked by motion.

## Output

Working animation plus a short note: why GSAP, weight added, license
check date, fallback behavior, and QA evidence.
