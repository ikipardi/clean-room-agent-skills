---
name: blender_3d_ops
description: Produce original 3D work in Blender — scene setup, modeling, materials, lighting, rigging, animation, and rendering — with measured mesh cleanup, licensed assets only, and re-import verification of every export. Use for product renders, simple original logo animation, lightweight game assets, and 3D explainer scenes; not for recreating third-party characters, logos, or designs.
---

# Blender 3D Ops

A general, staged Blender workflow: brief first, block out before
detail, preview cheap before rendering final, and verify exports by
reopening them rather than trusting a success message.

Conceptually inspired by public Blender skill collections
(EL4CTEO/blender-skills, MIT). No upstream code, installers, templates,
or assets are used; this text is an original rewrite.

## Hard rules

1. Zero-cost and local by default. Paid add-ons, asset packs, cloud
   rendering, or model weights only with the operator's or client's
   explicit approval after the cost is stated up front.
2. Every third-party asset — model, texture, HDRI, scan, font — needs
   a clear licence for the intended use, recorded with its source
   before it enters the scene. Unclear licence means do not use it.
3. Work on a copy, keep versions, never overwrite the client's only
   original file. State large file sizes and long render times
   before starting, not after.
4. Do not recreate characters, logos, or designs protected by
   third-party IP for sale or publication.
5. Add-ons are Python code with filesystem access. Install one only
   from its official source, after an audit and explicit approval,
   with cost, GPU needs, and download size stated first.
6. Uploading a sketch or model to a cloud generation service sends
   work to a third party: only with approval after naming the
   service, the cost, and who owns the output. Check any generated
   mesh for anatomy, proportion, and artifacts — raw generated
   output is never a final asset. For any model, the code licence
   and the weights licence are checked separately.

## Workflow

1. **Brief:** subject, camera, space reserved for text, lighting
   mood, duration and frame count, export format, polygon budget.
   Start from an environment and version report; distinguish an
   empty scene from a saved file, and chain steps by saved paths.
2. **Block out, then build:** rough shapes first, then modeling
   (deliberate bevel, boolean, and normal stacks for hard surface;
   sculpt and retopology with UV packing and texel-density checks
   where needed), materials, lighting, and camera. Audit
   transforms, units, collections, and linked libraries early.
3. **Mesh cleanup, measured:** record before/after numbers — vertex
   and face counts, non-manifold edges, holes (watertight or not),
   flipped normals, UV state, unit scale. Fix what the target
   needs (close holes, clean normals, decimate to the polygon
   budget) and keep both versions.
4. **Rig and deformation test:** consistent bone naming; check
   weight painting in extreme poses (arms raised, elbows and knees
   bent, head turned) for stretching or penetration. Judge
   expression shape keys from real deformation, not the rest pose.
5. **Animation:** agree key poses first, then animate between them.
   Feet and hands must contact floor and objects without floating
   or sinking; check anticipation, follow-through, and timing.
   Sample across many frames, note the worst frame, and inspect it.
6. **Look and light:** PBR materials with intentional wear or
   decals, product or HDRI lighting, camera framing tested across
   frames with safe areas for the target aspect ratio. Keep
   compositing grades removable. Preview at low resolution first.
7. **Render:** state the engine choice, render a still or frame
   sequence at native resolution for the purpose — never upscale
   and claim it is native quality. Draw text overlays in code so
   they stay sharp and correctable, not baked in by a generator.
8. **Export and re-import:** export GLB, FBX, or USD as required,
   then reopen the result and verify scale, missing textures,
   normals, triangle count, file size, and — for rigged work —
   skin and motion. For game use, check geometry and texture
   budgets and LODs.

## QA gate

- Contact sheet from several angles and key frames, reviewed
  before final delivery; check the first, middle, and last frames
  and every scene join for jitter, penetration, and clipping.
- 100% zoom check for render artifacts, anatomy and proportion,
  gibberish text, and stray logos or watermarks.
- Licence ledger complete: every asset, texture, HDRI, and font
  with source and licence; add-on and model versions recorded.
- One failed check means held and fixed at the source, then
  re-rendered and re-checked — never shipped by force to fill a
  batch. Report duration, resolution, file size, cost, and
  anything not yet verified; never promise views or sales.
