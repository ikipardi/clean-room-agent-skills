---
name: react_ui_performance_ops
description: React/Next UI performance and interface audit — request waterfalls, bundle size, re-renders, component composition, view transitions, and accessibility/form/theme checks, measured before and after. Use on code or sites the operator owns or is authorized in writing to audit; no platform lock-in.
---

# React UI Performance Ops

Audit first, agree the direction, then fix in impact order — with numbers before and after, not impressions.

Copy-cleanup patterns adapted from unslop by Damir Sokolovsky, licensed CC BY 4.0.

## Hard rules

1. Measure first, optimize second. Record the before evidence: load time, bundle size, count of sequential requests, visible re-renders. Without a baseline, "faster" claims are forbidden.
2. Biggest impact first; no micro-polish while a waterfall or a giant bundle sits untouched. Plain-JS micro-optimizations stay last priority.
3. Do not add a library for a problem the platform or CSS solves. A new library is bundle plus maintenance cost — state the cost, and ask permission if it is paid.
4. Accessibility is not optional: keyboard access, visible focus, form labels, AA contrast, reduced-motion support. Fast but unusable for some people means not done.
5. Only sites and code the operator or client owns, or that are authorized in writing.

## Workflow

1. **Brief and access:** authorized code or site, stack, and limits recorded before touching anything.
2. **Audit:** findings per category below plus baseline performance numbers, prioritized by impact.
3. **Agree the direction** before large edits; work in groups — waterfall, then bundle, then re-renders, then interface audit.
4. **Re-measure the same way** and report before/after as it is, including what did not change.
5. **Handover:** the change list plus remaining unworked findings. Never promise a specific score; promise before/after evidence.

## Performance, in impact order

1. **Waterfalls:** sequential requests that could run in parallel are parallelized; data is fetched as close to its user as possible; avoid client fetching what the server can prepare. Independent server loads run in parallel instead of awaiting in sequence, slow sections stream behind boundaries where the framework supports it, and only the fields the client renders are serialized. Client fetching dedupes identical in-flight requests, caches with an explicit staleness policy, and cancels stale requests on navigation.
2. **Bundle:** import only what is used (not a whole library for one function), split code per route or heavy feature, defer components not yet visible. Check what actually ships.
3. **Re-renders:** state lives as low as possible, frequently changing components are split from static ones, and memoization is used only where it provably helps — blanket memo is a cost too.
4. **Rendering:** long lists are paginated or virtualized when needed, images and fonts do not block first paint, and layout thrashing (alternating DOM reads and writes in a loop) is avoided. Add preconnect only for origins actually used early, and a theme-color meta matching the page background so mobile browser chrome does not clash.
5. **Server:** caching and revalidation are deliberate, not accidental; static pages for content that rarely changes.

## Component composition that does not explode

Piling boolean props (`isX`, `showY`, `variantZ`…) means the component wants splitting: use compound components with named parts, lift state to the shared owner, and compose through children/slots instead of giant configuration objects. Small interfaces, clear behavior.

## View transitions, sparingly

Page or shared-element transitions only when they aid orientation (list → detail, tab change): name the moving elements, keep duration short, provide a no-animation path, and respect `prefers-reduced-motion`. A transition that makes users wait or lose their place is a regression, not a feature.

## QA gate — interface audit checklist

- **Accessibility:** semantic HTML, ARIA only where needed, sane tab order, touch targets large enough, meaningful alt text.
- **Focus and keyboard:** clear `focus-visible`, dialogs return focus, Esc closes, no keyboard traps.
- **Forms:** connected labels, correct autocomplete, errors beside the field and readable by screen readers, input never cleared on error.
- **Typography:** tabular numbers for tables and prices, tidy punctuation, readable line length, no clipped text on phones.
- **Images:** declared dimensions (no layout shift), lazy-loading below the fold, format and size matched to display size.
- **Navigation and state:** the URL reflects important state (filters, tabs, page) so links are shareable and Back works.
- **Dark theme:** `color-scheme` and theme tokens checked, not mere inversion; contrast tested in both modes.
- **Touch:** no sticky hover, no delayed or flashing taps, safe areas respected.
- **Locale:** dates, numbers, and currency via `Intl` in the user's language; never hardcode one country's format for another audience.

## Attribution

Original clean-room playbook informed by general concepts from vercel-labs/agent-skills (MIT), without any platform lock-in; deployment-cost optimization, writing guidelines, and React Native were deliberately left out. No upstream text was copied or installed.
