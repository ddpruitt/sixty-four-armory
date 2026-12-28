# Custom Accessory Modeling Guide: Original 1964–1969 G.I. Joe (1/6 Scale)

This guide consolidates baseline dimensions, 3D printing clearances, and a step-by-step CAD workflow for designing custom helmets, chest armor, and gear for the classic 12-inch (1/6 scale) Hasbro G.I. Joe body (**U.S. Patent 3,277,602**).

> **Note on Proportions:** Vintage 1964–1969 G.I. Joe figures have chunkier chests, hands, and feet than modern 1/6 scale figures (such as Hot Toys or TBLeague). Always verify with calipers if you are fitting a specific physical figure.

> **Note on Sources:** The dimensions below are approximate, and this guide does not record which were measured and which are estimates. Values marked **verify** need a caliper or tape check before use.

## Reference Images & Sources

Neither image has a scale, so do not take dimensions from them.

* **U.S. Patent 3,277,602 Drawings (`patent-3277602-drawings.png`)**  
  *Title:* "Toy Figure Having Movable Joints"  
  *Inventors:* Samuel F. Speers and Hubert P. O'Connor (assigned to Hassenfeld Bros., Inc. / Hasbro)  
  *Filed:* June 15, 1964 | *Granted:* October 11, 1966  
  *Status:* Public domain (U.S. government patent document)  
  *Source:* [Google Patents – US3277602A](https://patents.google.com/patent/US3277602A/en)  
  *Part numbers:* 14 chest, 16 hips, 20 arms, 40 head, 62 thighs, 92 lower leg, 118 foot.

  ![Patent drawing of the articulated figure with numbered parts](images/patent-3277602-drawings.png)

* **Unidentified Patent Sheet (`patent_sheet_bearded_figure_unverified.jpeg`)**  
  *Description:* Cutaways of the neck, limbs, and hips of a bearded figure.  
  *Note:* Not from U.S. Patent 3,277,602; its part numbers do not match that patent's text (for example, 14 is the head here but the chest there). The actual patent number is unknown. Do not use it for 1964–1969 fit.

  ![Patent sheet with cutaway views of a bearded figure](images/patent_sheet_bearded_figure_unverified.jpeg)

---

## 1. Baseline Body Dimensions (Approximate)

### Overall & Torso
| Measurement | Imperial (in) | Metric (mm) |
| :--- | :--- | :--- |
| **Total Height (barefoot)** | ~11.5 in | **292 mm** |
| **Total Height (with boots)** | ~12.0 in | **305 mm** |
| **Inseam (crotch to floor)** | ~5.5 in | **140 mm** |
| **Shoulder Width (edge to edge)** | 3.0–3.25 in | **76–83 mm** |
| **Chest Circumference** | 6.75–7.25 in | **171–184 mm** |
| **Waist Circumference (at joint line)** | 5.0–5.25 in | **127–133 mm** |
| **Hip Circumference** | 6.0–6.25 in | **152–159 mm** |

### Head & Neck
| Measurement | Imperial (in) | Metric (mm) |
| :--- | :--- | :--- |
| **Head Width (ear to ear)** | 1.18–1.26 in | **30–32 mm** |
| **Head Depth (nose to back of skull)** | 1.42–1.50 in | **36–38 mm** |
| **Head Height (chin to crown)** | 1.65–1.75 in | **42–44 mm** |
| **Head Circumference (brow line)** | 4.25–4.50 in | **108–114 mm** |
| **Neck Outside Diameter (verify)** | ~0.79–0.87 in | **20–22 mm** |

* **Shrinkage Warning:** Early 1964–1966 "gummy" soft vinyl heads often shrink over time, while 1967–1969 heads retain their size. Design universal helmets for the full **32 × 38 mm** head and use thin foam pads inside for smaller heads.

### Limbs, Hands & Feet
| Measurement | Imperial (in) | Metric (mm) |
| :--- | :--- | :--- |
| **Upper Arm Length** | 1.8–2.0 in | **46–51 mm** |
| **Forearm Length** | 1.6–1.75 in | **41–44 mm** |
| **Wrist Diameter** | 0.55–0.65 in | **14–16.5 mm** |
| **Hand Grip Width (inside "C-grip")** | 0.20–0.28 in | **5–7 mm** |
| **Foot Length (heel to toe)** | 1.35–1.50 in | **34–38 mm** |
| **Foot Width (ball of foot)** | 0.60–0.65 in | **15–16.5 mm** |
| **Calf Circumference** | 2.25–2.50 in | **57–64 mm** |

---

## 2. Recommended CAD & 3D Printing Clearances

* **Helmet Radial Clearance:** Offset the inner shell **1.5–2.0 mm** from the raw head dimensions (3–4 mm wider overall) to clear sculpted hair and ears without scratching paint.
* **Bare-Chest Armor Offset:** Offset inner chest/back plates **2–3 mm** from the torso surface.
* **Clothed Armor Offset:** Offset inner chest/back plates **4–6 mm** if worn over a cloth fatigue shirt or undersuit.
* **Webbing / Strap Slots:** Model slots at **3–4 mm wide × 1.5–2 mm tall** for elastic or nylon webbing.
* **Peg / Snap-Fit Holes:** Keep pegs at **3.0 mm** nominal and add **0.2 mm** total to the hole diameter (**3.2 mm** hole, 0.1 mm per side). Adjust after a test print.
* **Articulation Cutouts:** Trim shoulder pauldrons, bicep armor, and thigh plates **3–4 mm** short of the elbow, shoulder, and knee hinges.

---

## 3. Step-by-Step CAD Workflow

### Part A: Blocking Out a Clamshell Helmet

1. **Create the Reference Proxy ("Head Buck"):**
   * Start with a primitive oval/ellipsoid sized to the maximum head dimensions: **32 mm wide (X) × 38 mm deep (Y) × 44 mm tall (Z)**.
   * Add a **22 mm diameter** cylinder at the bottom to represent the neck and ensure the helmet base clears the neck/jaw when rotating.
   * An ellipsoid tapers faster than a real head. Check clearance at the jaw, crown, and sculpted hair, and fill out the buck there if needed.
2. **Apply Clearances & Shell Thickness:**
   * Duplicate or offset the head buck outward by **1.5–2.0 mm** to define your **inner cavity**.
   * Offset that inner cavity outward by another **1.5–2.5 mm** (depending on whether you are resin or FDM printing) to create the **outer wall**.
3. **Sculpt & Cut Openings:**
   * Use boolean cuts to carve out the neck opening at the base and the face/visor opening at the front. Keep the brow line low enough to frame the eyes naturally without blocking articulation.
4. **Split into a Clamshell:**
   * Create a cutting plane down the center (left/right) or side-to-side (front/back) and split the shell into two halves.
   * For a seamless look, add a small **stepped lip (rabbet joint)** or **1.5–2.0 mm alignment pins** along the split seam.
     * These do not fit inside a plain 1.5–2.5 mm wall. Thicken the seam locally with bosses, aiming for about 1 mm of material around each pin hole as a starting point. A stepped lip in a 1.5 mm wall leaves only about 0.75 mm per side, so thicken the wall there too.
   * Alternatively, embed pockets for **2 mm × 1 mm neodymium magnets** or add **3–4 mm strap slots** for elastic chin/back straps. Magnet pockets need the same local bosses.
5. **Test Fit Before Detailing:**
   * Print a low-infill, smooth draft of the clamshell first. Verify it closes over the figure's head and allows full head rotation before spending time sculpting fine surface details, rivets, or vents.

### Part B: Blocking Out a Chest & Back Armor Plate

1. **Create the Torso Proxy ("Torso Buck"):**
   * Loft or sculpt a tapered oval cylinder matching the figure's upper torso:
     * **Chest Level:** ~171–184 mm circumference (roughly **60–64 mm wide × 38–42 mm deep**; **verify**).
       * These figures disagree for a true oval: 60–64 × 38–42 mm gives only about 156–168 mm around, roughly 2.5 mm short in radius, which would use up the bare-torso clearance. The real chest may be boxier than an oval. Measure width, depth, and circumference, then shape the buck to match all three.
     * **Waist Joint Line:** ~127–133 mm circumference (roughly **46–48 mm wide × 32–34 mm deep**; **verify**, as a true oval this size is about 3.5 mm short in circumference).
   * Add **2–3 mm** of radial padding for a bare torso, or **4–6 mm** if fitting over a fabric shirt.
2. **Extrude the Armor Shell:**
   * Use the padded torso buck to generate a curved shell that is **2.0–3.0 mm thick**.
   * Trim the top edge straight across the collarbones and cut generous **U-shaped cutouts** around the shoulders/armpits so the figure can raise its arms forward without hitting the armor.
3. **Verify Joint Clearance:**
   * Cut the bottom edge at least **3–4 mm above** the waist swivel line (unless designing a separate abdominal plate) so the torso retains its twist and bend range.
4. **Split & Add Fasteners:**
   * Split the torso armor into **Front (Chest)** and **Back** plates along the midline under the arms.
   * Add **3–4 mm wide × 1.5–2 mm tall** rectangular strap loops at the shoulders and lower ribs for elastic webbing, or design interlocking tabs/magnets at the flanks.
5. **Add Greeblies & Print Test:**
   * Print a quick draft test slice of the chest and shoulder openings to confirm the fit over the uniform and verify arm articulation. Once validated, add bevels, panel lines, pouches, and mounting pegs.