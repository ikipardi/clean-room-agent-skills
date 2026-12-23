---
name: ui_motion_design
description: Web UI and motion design — motion that feels premium but stays light, animation audits, gestures and sheets, mobile-native feel, layout-shift fixes, design decision sheets before code, and variant prototypes. Use for interface feel and visual detail; pair with a general site-QA pass for landing pages.
---

# UI Motion Design

Motion serves the interface: it explains change, gives feedback, and preserves context. Anything that only shows off gets removed.

## Hard rules

1. Cost up front: zero-cost by default, native CSS/JS first. Paid libraries or tools only with the operator's or client's explicit approval naming the cost.
2. Respect `prefers-reduced-motion`, keyboard focus, and contrast. Motion must never block clicking, reading, or filling a form.
3. "Faster" or "sells better" claims need measured evidence, not feel. Never imitate a famous brand's visual identity for a client; take principles only.
4. Judge only artifacts actually seen — screenshots, rendered pages, interaction states, copy. What is outside the evidence is "unknown", never guessed; do not guess whether AI made a design and do not assign numeric slop scores.

## Motion principles

- Elements enter fast then settle (ease-out), about 150–300ms for small UI; exits are shorter still and never hold the user up.
- Animate `transform` and `opacity` where possible; avoid animating width, height, or layout position that triggers reflow.
- One moment, one leader: the main element moves first, supporters follow with a small stagger, everything else stays still. Keep a choreography table per scene — who leads, who follows, who moves in parallel, who stays still — and a short motion vocabulary so movement can be briefed in exact words.
- Interruption must be smooth: an animation cancelled mid-way (hover released, sheet closed, tab switched) never jumps.
- Keyboard shortcuts and repeated actions are not animated; frequently opened tooltips and menus appear near-instantly.
- Subtle shadows, borders, and consistent spacing beat busy effects: neat small details feel more premium than big animation.
- Motion tokens and springs live in one source, with no inline magic numbers; reduced-motion, accessibility, and SSR safety are defaults, not add-ons.

## Design research before code

- **Decision sheet first:** for each page or app, write one sheet before coding — product type and audience, chosen visual style and styles deliberately rejected, palette by color role (not just hex values), font pairing (headings/body plus fallbacks), layout pattern per section, chart types if there is data, and the domain's anti-patterns (a finance dashboard should not be playful; a clinic should not be dark and frightening). Coding starts from this sheet, not from a generic template recolored.
- **References, not invented taste:** style, palette, and font decisions come from pointable references — the client's design system, brand kit, or approved examples — with a one-line reason recorded per decision. With no reference, say plainly that it is a starting choice to be tested, not an industry standard.
- **Tokens before components:** color, font, spacing, and radius from the decision sheet become role-named tokens (primary, surface, danger…) before components are built; components carry no stray hex values or fonts outside the tokens. Changing visual direction means changing tokens, not rebuilding every component.
- **One deliberate differentiator:** research per product type tends to make similar products look alike, so require one intentional distinguisher from the client's identity (signature color, typography, own photography/assets, copy) and record what makes the page not a template — without sacrificing contrast or accessibility. A director checklist before coding motion helps: style brief, three concept candidates, an anti-template fingerprint with a cap on canonical components, opening/transition/ending choices, a duration and easing table, emotion-to-movement mapping, and a smell list for review. Rendering the same storyboard in several generic styles is a fair way to choose a style; imported style packs and assets are not.

## Interaction patterns

- **Removal-first anti-slop audit:** every finding carries concrete evidence (location, component, behavior), grouped by root cause, at most 5–8 highest-impact findings. Test removal first: what information, action, or meaning is lost if the element goes? If nothing, recommend removing or merging; if something, apply the smallest fix within the existing design system, not a new visual direction. Fake proof (invented metrics, testimonials, logos) is always the top priority. Write improvement plans per finding — impact, effort, file, steps — so another agent or developer can execute them.
- **Registered two-layer reveal:** prepare two versions of the same image with identical artboard, transparent padding, and silhouette (for example color plus line/sketch); check alpha on two contrasting backgrounds so no fringe or checkerboard sneaks in. Stack them in one frame with the same fit rule and transform origin, then reveal the second layer through a soft mask that follows the pointer with easing in a single animation loop. Coordinates come from the visible image box and are recomputed on scroll and resize. A non-hover path is mandatory: tap on touch screens without stealing the scroll gesture, a named button for keyboard, and the final state shown immediately under reduced-motion. Captions, links, and controls stay outside the decorative mask.
- **Endless-journey parallax:** one cumulative distance value is the single source of truth for road, wheel/foot contact, edge objects, and odometer; changing speed is integrated over time, not added per frame. Reuse a bounded set of near road/object instances, returning each to the far end only after it leaves the visible area; send the periodic remainder to the GPU and keep whole cycles on the CPU so placement seeds stay stable. Shift the far background as one shared transform for shadow and culling, so screen speed comes purely from depth. Write your own numeric checks: near markers must move far faster on screen than far ones at the same focal length, and cycle seams must not jump in position or velocity. Scroll-driven fisheye or dolly zoom only when it does not hinder reading, with a still version provided.
- **Gestures and sheets:** drag, swipe, and bottom sheets follow the finger and can be caught mid-motion; mobile-native details count too — safe areas, tap highlight, inputs that do not zoom, correct phone viewport height.
- **Variant prototypes:** 2–3 versions of one component or page behind a switcher, so the client chooses before anything is built in full.

## Learning motion from a reference, not copying the work

- References must be usable: the operator's or client's own animation, or public examples explicitly open to motion study. Take only the motion pattern (direction, distance, speed, bounce, pauses, element order) — never the work, logo, packaging, illustration, or visual identity; products and assets shown stay the operator's or client's. Never record or download from sites that forbid it, and never bypass login, paywall, or bot checks.
- Break the reference into a motion table before coding: per element, trigger, start and end position, duration, easing curve, overshoot/bounce, inter-element pauses, final state. Numbers come from frame or sequential-screenshot observation, not one viewing and a guess; unobserved values are written as unknown.
- Build with the project's existing stack (CSS first, JS only when needed), capture your own result at the same time points, and compare side by side: speed, distance, timing, order. Fix the largest difference first, re-capture, and stop at a round limit agreed up front (for example 2–5 rounds) instead of chasing endless perfection.
- Report remaining differences honestly: parts that cannot or must not be imitated (a paid library, copyrighted assets, a phone that cannot hold the frame rate) are stated as limits, never claimed identical. Ship the reduced-motion version and a still final state; imitated motion must not cost accessibility or cause layout shift.

## Workflow

1. **Intake:** target page or component, visitors' main devices, examples of feel liked and avoided, library limits.
2. **Map existing motion:** what helps, what hinders, what feedback is missing. Run two deliberate passes — a find-opportunities pass that also names what must not animate, and a remove pass that deletes motion without a job, including on keyboard shortcuts and repeated tooltips.
3. **Motion vocabulary before coding:** trigger, property, curve, duration, interruption behavior, reduced-motion version.
4. **Lightest version first** (CSS transitions/keyframes); JS only for gestures or complex sequences. Choose maintained libraries with clear licenses; do not hand-roll complex components (toast, dialog) when a mature free library exists, and never install an abandoned package.
5. **Stress the UI:** very long names, empty labels, huge numbers, odd emails, empty lists, slow connections, a 360px screen. Record layout shift and frame drops before and after fixes. Performance audit order: forbidden patterns, mechanism choice, measure-then-write batching, scroll timelines instead of JS polling, blur/filter limits, layer-promotion discipline, view transitions, FLIP.
6. **Record corrections as written rules** in the project's design notes, so the next session does not repeat the same mistake.
7. **Handover:** what changed, measured or screenshot evidence, and remaining findings.

## QA gate — pre-delivery check

Readable text and button contrast, touch targets large enough, visible keyboard focus, icons from one consistent set (not mixed emoji), images with fixed aspect ratios so nothing shifts, and the page tested at small-phone width. Findings that do not pass are written as they are — never claimed production-grade.

## Attribution

Original clean-room playbook informed by general concepts from emilkowalski/skills (MIT), MengTo/Skills (MIT), nextlevelbuilder/ui-ux-pro-max-skill (MIT), LottieFiles/motion-design-skill (MIT), affaan-m/ECC (MIT), ibelick/ui-skills (MIT), bangtutorial/bang-motion (MIT), and satyaxbt/reel-skills (MIT). No upstream text, scripts, style packs, assets, installers, or paid upsells were copied, installed, or run.
