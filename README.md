# Sine Lamp Studio

A single-page web app for designing sine-wave and harmonograph lamp shades for E27 fittings, printed on a **Prusa XL** (360 × 360 × 360 mm) with a 0.6 mm nozzle.

Open `index.html` in a modern browser. An internet connection is needed: Three.js, Clipper and earcut are loaded from a CDN.

## Vase mode

- **Vase shape**: profile (bottom / belly / neck / top radius), height and conicness.
- **Stackable sine patterns**: flutes, twist, interference, rose / petals, beat / moiré, terraces, superformula.

## Harmonograph mode

1. **Oscillators**: X and Y are each the sum of up to three damped sines `A·sin(2π·f·t + φ)·e^(−d·t)`. Z is time by default, or its own damped sine.
2. **Modulation matrix**: LFOs modulate the amplitude, frequency, phase or damping of any oscillator. Frequency modulation is integrated, so it stays smooth.
3. **Section**: a time range and a cut box (in % of the curve's extent). The kept part is drawn bright in the 3D view, and the box as a wireframe.
4. **Processing**: scale X, Y and Z independently, rotate, flip, outline reach and smoothing.
5. **Solid**:
   - *Outline* (default): the outermost point of the curve at every angle becomes the shade wall. It uses the same wall, print styles, bottoms, legs, checks and exports as vase mode.
   - *Outline + inner lattice*: the curve itself is kept as round strands, merged with the wall.
   - *Lattice only*: strands only.

   Lattice modes build a signed distance field and extract the surface with marching tetrahedra, so the result is always one watertight solid. Strands can keep a channel free for the bulb and fitting, and pieces that would float in mid-air are removed.

## Shared features

- **Print styles**: normal (thick wall with a true 2D horizontal offset) or spiral vase (closed solid body for PrusaSlicer's spiral vase mode).
- **Bottoms**:
  - open sleeve over a standing E27 fitting, or a ring foot (both with an optional cable notch)
  - an E27 mount plate with separately printed legs (arched, curved sine or tapered spike) that plug into square sockets
- **Print checks**: overhang map with optional auto-limit, minimum wall, finest detail, bulb clearance (A60), fitting clearance, tip-over angle, build-volume fit, separate lattice parts.
- **Live preview**, plus a **high-resolution render** in a Web Worker.
- **Exports**:
  - binary STL (the shade, and one leg laid flat)
  - 3MF with the print layout of all parts and the parameters embedded
  - OpenSCAD (.scad), and parameters (.json)

  JSON and 3MF files can be loaded back in. In harmonograph mode the OpenSCAD file contains the outline as a radius table and the strands as point lists.

All meshes are watertight by construction.

## Printing notes

- Spiral vase: enable *Spiral vase* and set *Bottom solid layers = 0* for an open sleeve.
- Inner lattice strands are nearly horizontal. Print them with (organic) supports.
- Use LED bulbs only. PETG is the safer material for closed shades.
- Measure your E27 holder and set the fitting hole Ø before printing a legged lamp. Print one leg and a short test ring first to check the socket fit tolerance.
