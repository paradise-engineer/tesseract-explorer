---
sketch: 007
name: link-preview
question: "How should players preview an individual sound link and any combination of links?"
winner: "A"
tags: [sound, preview, bindings, phase-3]
---

# Link preview

Open [index.html](index.html) directly, or choose **Preview ↗** in [the split inspector](../003-sound-bindings/index.html) or [a stacked editor](../005-multiple-links/index.html). The preview opens in a new tab with a snapshot of the selected settings. The stacked example brings along its other Size links. Edits stay in the preview.

- [A · Focus](index.html#A) ★ Selected default. Opening Preview from an editor starts on the isolated link. Compare stays one click away and retains the time and checked links.
- [B · Compare](index.html#B) shows the unmodified base, the current isolated link and the combined selection at the same time. Solo and Combined change which response the graph and settings readout follow.

## Try it

1. Click **Height** for an isolated vertical stretch. Raise Bounce and lower Release. Choose **Single hit** and scrub across the graph. The dashed line shows the same link without Bounce.
2. Choose **None** and check Height, Colour shift and Rotation. Try **Rhythm loop**. Scrub or pause and switch layouts. Checked links stay selected while you inspect a single link.
3. Add the inverted Size link alongside Bass → Size. Amount, Attack, Release, Bounce and Invert belong to each link. Base belongs to the setting. The shape sums the selected effects and applies the setting limits once. The graph scales contributions by each setting's range. The horizontal center marks zero contribution.
4. Drag a shape to orbit, change Zoom or reset the view. Use the picker under Sound links to add a target, or change the selected link's target at right. Space toggles playback when the page has focus.

## Scope

The preview simulates four seconds of input locally. It uses a projected wireframe shape, a grid and illustrative camera and lighting effects. It supports 22 demo targets including colour, height, rotation, tilt, thickness, glow, core, motion and fourth-axis rotations. Height and Tilt are illustrative controls. The geometry and camera examples approximate the live lattice. The preview has no file access, capture, persistence or automatic write-back to Godot.

The [Bounce comparison](../006-bounce/index.html) supplies the spring response. The longer EQ timeline is a [separate future idea](../../todos/pending/2026-12-20-map-eq-bands-and-linked-effects-over-time.md).
