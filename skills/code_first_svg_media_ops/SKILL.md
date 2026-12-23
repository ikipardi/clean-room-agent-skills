---
name: code_first_svg_media_ops
description: Create editable code-first vector media — posters, banners, icons, line art, infographics — as clean layered SVG with text, layers, and colours that stay editable, render-checked and exported to PNG or PDF. Use when an asset will be revised or re-exported in variants; not for photorealistic images, video production, or SVG containing scripts or external references.
---

# Code-First SVG Media Ops

Media as structured, editable code rather than dead pixels: one
SVG source that can be retexted, recoloured, and re-exported
repeatedly without redrawing.

Conceptually inspired by public research on structured SVG
generation (Qwen-SVG technical report, arXiv:2612.15631, CC BY 4.0;
its repository carried no licence and no runnable code or weights,
and none are used) and by public WebGL effect patterns
(fand/vfx-js, MIT; library and presets not installed). This text
is an original rewrite.

## Hard rules

1. **Cost in the first line.** Zero-cost by default: SVG written
   and rendered locally. A paid model or API only with the
   operator's approval of a stated ceiling.
2. **Clean SVG.** No `<script>`, no `on*` event handlers, no
   `foreignObject` carrying foreign HTML, no external URLs —
   embedded scripts and references are a security and privacy
   risk in files other people open. Anything that must appear is
   embedded or converted to paths, at a reasonable file size.
3. **Text stays text while it may be edited.** Convert to
   outlines or paths only for a final file whose fonts cannot be
   guaranteed, and keep the text version as the source. Fonts and
   images are never left as external references that break on the
   recipient's device.
4. **Source and exports stay separate.** The source `.svg` is
   never overwritten by an export; PNG and PDF outputs are
   versioned derivatives (size, date).
5. **Clear rights.** External icons or illustrations only with a
   verified licence, recorded with the asset. Brand logos and
   characters are not redrawn for sale. Never pass off an
   upscaled raster as native vector work.

## Workflow

1. **Choose code-first or raster honestly.** Code-first wins for
   text posters, diagrams, icons, colouring line art, banners,
   infographics, and anything edited repeatedly. Photorealistic
   imagery stays raster — do not force SVG to imitate a photo.
2. **Layered structure:** `<g>` groups per role (background,
   subject, text, watermark) with meaningful ids, a fixed
   viewBox, and a limited palette consistent with the operator's
   or client's brand.
3. **Write or edit, then render.** Inspect the render at the
   actual target size and one size smaller; fix text overflow,
   strokes too thin for print, and unsafe edge margins.
4. **Variants from one source:** change text, colour, or size in
   the same file for a series instead of redrawing each variant,
   and log variants in a duplicate-check ledger so near-identical
   pieces are not shipped as new work.
5. **Export for the destination:** PNG at the exact platform size,
   PDF for print with safe margins, SVG only to recipients who
   can actually open it. Check the exported file, not only the
   source.
6. **Animation only when verified.** SMIL or CSS animation inside
   SVG is tested on the target platform first; if it does not
   run there, export video or GIF instead of sending a promise.
   The same discipline covers optional WebGL shader effects:
   written small and in-house, a no-WebGL fallback, reduced-motion
   cutting straight to the final state, an explicit performance
   and resolution budget, and checks for fonts, pseudo-elements,
   and canvas content that vanish during DOM capture. Never
   capture sensitive DOM (dashboards, documents, logged-in pages)
   into an effect, and always include a static version of the
   deliverable.

## QA gate

- QA the render, not the code: every SVG is opened or rendered
  and looked at — no text overflow, no missing elements,
  sufficient contrast, safe at the smallest target size
  (thumbnail, printed page).
- Security and portability check: no scripts, handlers, or
  external references; fonts embedded, outlined, or guaranteed;
  file size reasonable for the recipient.
- Licence check: every external icon, illustration, and font has
  a verified licence on record; no third-party logos, characters,
  or watermarks.
- One failed check means held and fixed at the source, then
  re-exported and re-checked — never shipped by force.
