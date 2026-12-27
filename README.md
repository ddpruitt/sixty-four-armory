# sixty-four-armory

Parametric 3D CAD designs, reference measurements, and 3D-printable accessories for vintage 1964–1969 1/6 scale (12-inch) articulated action figures (_U.S. Patent 3,277,602_).

> **Disclaimer:** _G.I. Joe_ is a trademark of Hasbro, Inc. This repository is an independent, non-commercial hobby project for designing custom-fit 1/6 scale accessories and is not affiliated with or endorsed by Hasbro.

---

## Repository Structure

```text
sixty-four-armory/
├── cad/         # Parametric source files (FreeCAD, Fusion 360, SolidWorks, etc.) & STEP exports
├── stl/         # Print-ready meshes (.stl / .3mf) grouped by accessory
├── docs/        # Reference dimensions, patent notes, and CAD workflow guides
└── profiles/    # Slicer profiles, clearance test results, and material notes
```

## Baseline Reference Proportions (1964–1969 1/6 Scale)

Vintage 12-inch figures are noticeably chunkier in the chest, hands, and feet than modern 1/6 scale bodies. All designs in this repo use these general baselines before applying fit clearances:

- **Height:** ~292 mm barefoot / ~305 mm with boots
- **Head (W × D × H):** 30–32 mm × 36–38 mm × 42–44 mm
- **Chest Circumference:** 171–184 mm
- **Waist Circumference:** 127–133 mm
- **Hand Grip Width ("C-grip"):** 5–7 mm
- **Foot (L × W):** 34–38 mm × 15–16.5 mm

See [`docs/gi_joe_accessory_cad_guide.md`](docs/gi_joe_accessory_cad_guide.md) for the full measurement table, CAD offsets, and clamshell blocking workflow.

---

## Print & Tolerance Guidelines

- **Helmet Radial Clearance:** 1.5–2.0 mm offset from the raw head dimensions.
- **Armor Offset (Bare Torso):** 2–3 mm.
- **Armor Offset (Over Cloth Uniform):** 4–6 mm.
- **Strap / Webbing Slots:** 3–4 mm wide × 1.5–2 mm tall.
- **Rigid Peg / Snap-Fit Tolerance:** +0.2 mm on 3.0 mm nominal pegs.

## Getting Started

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/sixty-four-armory.git
   ```
2. Open source files from `/cad` to customize tolerances for your specific figure (especially if fitting shrunken 1964–1966 soft vinyl heads).
3. Export finished meshes to `/stl` (or `.3mf`) and test-fit a low-infill draft before printing final detailed parts.

## License

Design files and documentation in this repository are personal hobby work. Choose a license (e.g., **CC BY-NC-SA 4.0** for 3D models or **MIT** for docs/scripts) before sharing publicly.
