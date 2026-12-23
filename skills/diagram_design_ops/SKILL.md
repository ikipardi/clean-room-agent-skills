---
name: diagram_design_ops
description: Design editorial diagrams — architecture, flow, sequence, quadrant, timeline, data-flow — as one self-contained offline HTML file with inline SVG in the client's own brand, including redrawn imports from Mermaid, draw.io, Excalidraw, or PlantUML, PNG/SVG export, and contrast and accessibility checks. Use when known structure or flow must be visualised; not for inventing data or copying another company's visual identity.
---

# Diagram Design Ops

Data first, drawing second: a diagram that visualises structure and flow the client already
knows, in the client's brand, readable at its real display size.

Conceptually inspired by cathrynlavery/diagram-design (MIT). No upstream code, templates,
icons, or fonts are used; this text is an original rewrite.

## Hard rules

1. Every node, number, and arrow comes from the brief or a client source. Anything unknown
   is marked `?` or asked about — never invented so the diagram looks complete.
2. One self-contained HTML file with inline SVG, openable offline by double-click. No CDN,
   no external fonts, no decorative shadows, no generic purple gradients, no emoji icons.
   System fonts, or fonts the client already owns and may use.
3. The client's brand, not a famous one. Colours, type, corner radius, and line style come
   from the client's own site, logo, or brief with permission; never imitate another
   company's visual identity. Supporting icons or illustrations are original or clearly
   licensed, with no third-party logos or IP.
4. Accessible by default: text contrast at least WCAG AA, meaning never carried by colour
   alone (pair it with labels and shape or line style), SVG text legible when enlarged, and
   a short text description (alt text or caption) for screen readers.
5. Zero-cost by default; a paid export tool only with approval naming the cost. A client's
   diagram is not published without the client's permission.

## Workflow

1. **Choose the type from the question, not from taste:** parts and relationships →
   architecture/block; order of events → sequence (between actors) or timeline (over time);
   branching decisions → flowchart with yes/no branch labels; what first → 2x2 quadrant or
   matrix with named axes and units; where data flows → data-flow with trust boundaries
   (public/internal/secret) and storage points marked; organisation or ownership → tree, at
   most 3 levels per image; comparing options → side-by-side visual table with identical
   criteria. More than about 15 main nodes means split: one summary diagram plus detail per
   part. A dense diagram nobody can read has failed.
2. **Brand profile, captured once and reused:** primary, secondary, background, and text
   colours; heading/body font pairing; corner radius; line weight; arrow style; light/dark
   mode. Extract it from client assets, check contrast before use, and replace any pairing
   that fails AA with a darker or lighter variant instead of forcing it. Store profiles per
   client, never mixed.
3. **Brief and written plan:** purpose, audience, data and sources, display size (slide, A4,
   web, phone), brand, final format (HTML/PNG/SVG/PDF). Then a short plan — chosen type and
   why, node list, relationships, unknowns — approved before drawing when the data is
   ambiguous.
4. **Build on a grid:** consistent spacing scale, labels that never collide, arrows that do
   not cross without need, one clear reading direction (left-to-right or top-to-bottom)
   throughout.
5. **Imports are redrawn, not pasted:** for Mermaid, draw.io, Excalidraw, or PlantUML
   sources, state the conversion mapping first — what survives (nodes, edges, grouping,
   styling) and what is rebuilt by hand — then redraw in the brand profile and record the
   import source. Never paste raw render output and call it original design.
6. **Export and hand over:** PNG at 2x scale for slides and print and/or SVG; file names
   carry project, type, and date. Keep the HTML source with the exports so the diagram can
   be revised. Deliver with a one-sentence caption: what the diagram shows and its main
   conclusion.
7. **Revise one knob per round** so the client can judge the change: density
   (concise↔detailed), formality (sketch↔ presentation), colour (monochrome↔full brand),
   motion (static↔step animation). Animate only when it aids sequence, respect
   reduced-motion, and always provide a complete static end state.

## QA gate

- Render and look at it: no clipped or overlapping text, contrast ratios verified, arrow
  directions sane, legible at the actual display size and on a phone, export size checked.
- Checker pass as a written list before delivery: geometry overlaps, label collisions,
  contrast, arrow direction, export legibility, alt text present.
- One failed check means held and fixed — never shipped by force to complete a set. What is
  sold or promised is visual clarity from the client's data, never the data itself.
