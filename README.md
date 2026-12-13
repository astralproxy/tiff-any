# Tiff-Any

A mobile-friendly stained-glass design editor that lets you experiment with colors and textures on seven built-in templates or your own artwork.

## Features

- **Color:** Tap individual panes using four preset colors, a custom color picker, up to ten newest-first custom swatches (colors in use are protected), or an eraser.
- **Materials:** Upload texture images and reuse them from a thumbnail gallery. Apply them to multiple panes, resize, rotate, and reposition individual panes with touch or mouse dragging, or move selected panes together with directional controls. Textures stay clipped inside pane boundaries.
- **Custom artwork:** Upload or reopen saved images, preview raw or automatically vectorized artwork, adjust frame detection, and keep original colors or convert to black-and-white line art.
- **Editing tools:** Undo, redo, reset, shuffle colors, flip artwork, and restore the original template.
- **Saving:** Export PNGs, receive a save prompt before replacing artwork, and automatically save editable progress locally every 30 seconds. Uploaded images and materials have separate, removable galleries.
- **Mobile layout:** Four compact bottom tabs keep the artwork visible while editing.

## Getting started

Open `index.html` in a modern web browser. Pattern 1 opens on a fresh start; returning users resume the last saved design. No installation, server, or external dependencies are required. Local browser storage enables progress restoration and saved galleries.

For best results, use artwork with dark, closed outlines when importing a template.

## How vectorization works

Images are sampled at up to 500 pixels on their longest side. An adjustable darkness threshold detects frame lines; flood-fill identifies connected non-frame regions, and contour tracing converts their boundaries into closed SVG paths. Each region becomes a selectable pane, including shapes with holes. Original colors are approximated by each region’s average color, or replaced with white panes and black frames. Raw mode retains the original raster image while using the same region detection for editing.
