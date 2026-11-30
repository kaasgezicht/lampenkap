# Sine Lamp Studio

A single-page web app for designing sine-wave lamp shades for E27 fittings, printed on a **Prusa XL** (360 × 360 × 360 mm) with a 0.6 mm nozzle.

Open `index.html` in a modern browser. An internet connection is needed: Three.js, Clipper and earcut are loaded from a CDN.

## Features

- **Vase shape**: profile (bottom / belly / neck / top radius), height and conicness.
- **Stackable sine patterns**: flutes, twist, interference, rose / petals, beat / moiré, terraces, superformula.
- **Print styles**: normal (thick wall with a true 2D horizontal offset) or spiral vase (closed solid body for PrusaSlicer's spiral vase mode).
- **Bottoms**: open sleeve over a standing E27 fitting, ring foot (both with an optional cable notch) or an E27 mount plate with separately printed legs (arched, curved sine or tapered spike) that plug into square sockets.
- **Print checks**: overhang map and optional auto-limit, minimum wall, finest detail, bulb clearance (A60), fitting clearance, tip-over angle, build-volume fit.
- **Live preview** and a **high-resolution render** in a Web Worker.
- **Exports**: binary STL (shade, leg laid flat), 3MF (print layout with all parts plus embedded parameters), parametric OpenSCAD (.scad) and parameters (.json). JSON and 3MF files can be loaded back in.

All meshes are watertight by construction.

## Printing notes

- Spiral vase: enable *Spiral vase* and set *Bottom solid layers = 0* for an open sleeve.
- Use LED bulbs only. PETG is the safer material for closed shades.
- Measure your E27 holder and set the fitting hole Ø before printing a legged lamp. Print one leg and a short test ring first to check the socket fit tolerance.
