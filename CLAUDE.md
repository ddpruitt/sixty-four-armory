# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A CAD asset repository, not a software project: parametric designs and 3D-printable accessories for vintage 1964–1969 1/6 scale (12-inch) articulated figures. There is no build, lint, or test tooling.

Designs so far are in `cad/helmet/` and `cad/armor/`. `profiles/` is still empty.

## CAD tool

Designs are modeled in SolidCraft, driven through the `solidcraft` MCP server. The server is set up in the user's own Claude Code config, not in this repo. The README's mentions of FreeCAD, Fusion 360, and SolidWorks predate this choice.

- Save the native design (`.sc`) in `cad/` with `file.save_as`, and export STEP beside it with `file.export_step`.
- Export print meshes to `stl/` with `file.export_3mf` or `file.export_stl`. The `also_export` save option writes next to the design file, so it does not put meshes in `stl/`.
- SolidCraft's agent access is limited to certain folders: its own temp folder and the folder of a design the user has opened. If a save or export is refused as "outside the folders this agent may use", write to the temp folder named in the error and copy the file into the repo. Do not leave the open design saved in the temp folder. The user can lift the limit by adding `--allow-path` with the repo folder to the MCP server's launch options.
- Export only the part to print (`bodies`), not the head form. Mark its flat face with `body.print_face` and export with `lay_on_print_faces: true`. The mark is not saved in the `.sc` file by default, so set it again before each export.
- Exporting several bodies with `lay_on_print_faces` stacks them all at the same spot on the plate. Space them out afterwards (the armor files do this with a `transform` on each build item in the 3MF).
- In `solid.split_body`, avoid `keep_name_at`: it is a fixed point, so the split fails when parameters change the size. Choose the split plane's normal so the right piece keeps the name.
- If a tool reply says the session is headless, the user cannot see the model. To watch it live, they enable Preferences > Assistant > Agents through MCP > Let AI agents connect in SolidCraft.

## Helmet designs

Both files in `cad/helmet/` are driven by named parameters (`head_w`, `head_d`, `head_h`, `clearance`, `wall`, and so on) and include a `HeadForm` body for checking fit. The origin is the head centre, Z is up, and the front faces −Y.

- `helmet_shell.sc`: plain closed shell, a starting shape for enclosed helmets. It cannot go over the head until it is split.
- `m1_combat_helmet.sc`: one-piece, open-bottomed M1-style helmet. Its head form is tilted by `head_tilt` because the helmet is worn tipped back. Not yet test-fitted on a figure.

## Armor baseline

`cad/armor/armor_baseline.sc` holds all the armor in one file, built around a simple stand-in figure (bodies named `Fig...`) so pieces can be checked against the body and each other. The origin is on the floor at the figure's midline, Z is up, and the front faces −Y, so the figure's left (`...L`) is +X. Right-side limb pieces are mirrored from the left, so edit the left.

- Torso, thighs, and shins have front and back pieces. Shoulder caps and arm cuffs are single pieces, open toward the body. All are held on with elastic through strap slots.
- Print files are grouped as `stl/body_armor/`, `stl/leg_armor/`, and `stl/arm_armor/`.
- Many body sizes are estimates, because the guide does not have them. Their parameter comments start with "ESTIMATE, measure"; replace them with real measurements when the user provides them.
- The chest is a rounded rectangle, which reconciles the guide's width, depth, and circumference (64 × 42 mm with 16.3 mm corners is about 184 mm around). This is still unconfirmed on a figure.
- It is sized for a bare figure. Setting uniform clearances (`body_gap` 5 mm, `limb_gap` 3.5 mm) rebuilds, but pieces then collide at the shoulders, arms, and inner legs.
- The arms must angle out about 24° (`arm_splay`) to clear the torso armor. Only that standing pose has been checked, and nothing has been test-fitted.
- After any size change, run `inspect.interference` with the armor bodies against `"*"`. A clean rebuild does not mean the pieces clear each other.

## Workflow across directories

1. `cad/`: SolidCraft source files plus STEP exports. This is the source of truth; make changes here, not in meshes.
2. `stl/`: print-ready `.stl`/`.3mf` meshes exported from `cad/`, grouped by accessory.
3. Test-fit a low-infill draft print before the final detailed print.
4. `profiles/`: slicer profiles, clearance test results, and material notes.

`docs/` holds reference dimensions, patent notes, and CAD workflow guides.

## Dimensions and fit

`docs/gi_joe_accessory_cad_guide.md` holds the full measurement table, clearances, and the helmet and chest armor workflows; read it before modeling anything. `README.md` repeats a summary of the numbers, so update both when one changes. All dimensions are in millimetres.

- Baselines are raw figure measurements. Fit clearance is applied on top of them, so keep the two as separate parameters.
- Armor offset depends on what the figure wears: 2–3 mm over a bare torso, 4–6 mm over a cloth uniform.
- Helmets need adjustable head dimensions, because 1964–1966 soft vinyl heads may have shrunk.
- Do not substitute modern 1/6 scale body proportions; the vintage figures are chunkier in the chest, hands, and feet.

## Known gaps

- The guide's chest width and depth do not match its chest circumference. Get caliper measurements from the user before finalizing torso armor; other values marked "verify" in the guide also need checking.
- `docs/images/patent_sheet_bearded_figure_unverified.jpeg` is not from U.S. Patent 3,277,602 (its part numbers do not match the patent text) and its patent number is unknown. Do not use it for 1964–1969 fit; use `docs/images/patent-3277602-drawings.png` instead. Neither image in `docs/images/` has a scale.
- `LICENSE` is MIT, while the README's License section still says a license has yet to be chosen (suggesting CC BY-NC-SA 4.0 for models).

## Constraints

- Keep the README's trademark disclaimer: the project is independent, non-commercial, and not affiliated with Hasbro.
- `.gitignore` excludes G-code and all `*.lock` files, so a dependency lockfile with that extension would be silently untracked if scripts are ever added.
