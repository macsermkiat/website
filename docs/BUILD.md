# Build contract

This file is how the specialists building the market fit their work together. The market owner (the orchestrating session) keeps it current. If your work needs a change here, say so in your report instead of changing it yourself.

## Decisions already made

- The site is hosted on GitHub Pages from this repo, built with Vite and the current `three` npm package.
- Desktop gets the full market. Phones and weak GPUs get the **lite market**, which has the same content with fewer lights, no shadows and `*.lite.glb` models.
- The look is a **realistic miniature**: real materials, warm light, believable wear. It is not near-photoreal and not cartoon.
- The band plays a **pre-mixed recorded ballad**, shipped as separate stems so the page can place instruments in space and feature one player. Stall sounds stay live.
- A plain HTML version of all content ships next to the 3D market.
- Content is drafted by the writer, and every factual claim about Mac is marked for Mac to check.
- Theme rule: no lab, pathology or clinical imagery in the scene. Research tools appear only as content.

## Repo layout and ownership

Only write inside the paths your role owns. You may read anything.

| Path | Owner |
|---|---|
| `site/` (Vite app, except the rows below) | engineer |
| `site/src/layout.json` | architect |
| `site/src/crowd.json` | organizer |
| `site/src/lighting/` | lighting designer |
| `site/public/models/` | whoever built the model (file-name prefix below) |
| `site/public/audio/` | music writer |
| `blender/lib/` (shared Blender helpers: materials, baking, export) | carpenter; others may add their own files `blender/lib/<role>_*.py` |
| `blender/square/`, `blender/town/` | architect |
| `blender/stalls/` | carpenter |
| `blender/props/` | vendor (brewer, cook, bookseller) |
| `blender/rides/` | ride builder (Ferris wheel, carousel, bandstand, instruments) |
| `blender/people/` | organizer |
| `music/` | music writer |
| `content/` | writer |
| `review/round-N/<role>/` | everyone: your preview images (JPEG, 1280 px wide at most) |
| `docs/BUILD.md`, `docs/adr/`, `CONTEXT.md` | market owner |

Don't commit; the market owner commits and pushes.

## Where things run

- Blender scripts run via Python with `bpy==4.2.*`. Every render honours `NM_DEVICE` (default `CPU`) and `NM_THREADS` (0 = all cores, default 2), as `blender/lib/nmlib/render.py` does. Iterate at 960×540 / 32 samples; final review renders are 1280×720 / 48 samples. `bpy` may segfault at interpreter exit after writing outputs; treat that as success if the files exist.

## Tools

- glTF optimisation: `node blender/lib/optimize.mjs in.glb out.glb [--texture-size 1024]` (meshopt + WebP while preserving named empties; do not run plain `gltf-transform optimize`, which strips named empties). Draco is not used; the loader uses `MeshoptDecoder`.
- GPU-compressed textures: after exporting or re-optimising models, rerun `node site/scripts/ktx2.mjs --min-ratio 75 --lite-min-ratio 150 --basisu <path-to-basisu>` so `<name>.ktx2.glb` twins and `.ktx2` sidecars stay in sync with `site/public/models/ktx2.json` (enforced by `npm run test:unit`).
- Verification & gates (enforced in `.github/workflows/pages.yml` from `site/`): `npm run build` (with `STRICT_CONTENT=1`), `npm run test:unit`, and `npm run budget -- --strict`.
- Third-party assets must use a licence allowing public website use (CC0, CC-BY, MIT, OFL, etc.) and be recorded with source URL and licence in `CREDITS.md`.

## Scene conventions

- Units are metres. three.js is Y-up; Blender is Z-up (the glTF exporter converts).
- Each asset's origin is on the ground at the centre of its footprint; its **front** faces Blender **-Y** (three.js **+Z**).
- Named nodes inside a glb tell the engine where things are (`site/src/engine/conventions.js` and `site/tests/unit.mjs` verify these):
  - `light_<n>`: empty for a real-time warm light (at most 1 per deco stall, 2 per section stall). Extra small glows use emissive `bulb_warm`, not another `light_`.
  - `bulbs_<n>`: mesh of fairy bulbs with emissive material `bulb_warm` or `bulb_cold`.
  - `slot_<name>`: prop attachment empties (`slot_counter`, `slot_shelf_1`, `slot_shelf_2`, `slot_vendor`, `slot_sign`, `slot_front`).
  - `cam_view` / `cam_target`: stop camera and look target; `cam_cat_<key>` / `cam_cat_<key>_target` for Bücherstand cabinets.
  - `act_<name>`: animated/interactive node (e.g. `act_tap_0`, `act_book_12`, `act_cab_<key>`).
  - `rot_<name>`: spinning node (`rot_wheel`, `rot_platform`, `rot_pyramid`); `gondola_<n>`, `horse_<n>`.
  - `snow_<n>`: snow caps shown only when snow is on.
  - `write_<name>` + `cam_read_<name>` / `_target`: flat writing surface (0–1 UVs, +V up, no baked text) and its reading camera.
  - `path_<n>`: ordered empties along the guided-stroll lanes in `square.glb` (`docs/adr/0003-guided-stroll-navigation.md`).
- Standard counter top height is `1.05 m`; stall front opening sits between `1.05 m` and `2.2 m`.
- 2048 px atlases are fine in desktop glbs within budget; lite files use 512 px except `prop_tex_books` (1024×768 lite, 4096×3072 full) so covers stay legible on phones.

## Interactive stall contracts

- **Bücherstand (`stall_buecher.glb`):** holds Mac's 55 books from `content/books/categories.json` (single source of truth for titles, authors, slugs, English `label_en` groupings) across six glazed cabinets (`act_cab_<key>`, `slot_cat_<key>`, `cam_cat_<key>`/`_target`, shelf dimensions in `blender/stalls/buecher_sections.json`). Books are `act_book_<nn>` nodes with in-house designed covers (no publisher cover art) and `items.json` metadata (`name`, `author`, `slug`, `category`). Clicking a book opens `content/books/<slug>.md`.
- **Ornament shop (`stall_schmuck.glb`):** three interactive moments only:
  1. `act_orn_harmonica_<n>` (`n = 0..11`, left to right on `slot_rail_1` / `slot_harmonica_rail`), tuned to the ballad's melody.
  2. `act_orn_mirrorball` (~18 cm mercury-glass bauble) with `cam_dive` / `cam_dive_target` for the reflection dive.
  3. `act_orn_schwibbogen` with `act_orn_candle_<n>` flames.
  Everything else (nutcracker, smoker with ambient `fx_smoke_1`, Herrnhut stars, display tree, `rot_pyramid`, `tinsel_<n>`, `mirror_<n>` with `mirror_foxed`) is non-clickable scenery with no `act_` prefix or `items.json` entry.
- **Bratwurst plate (`stall_bratwurst.glb`):** clickable items only: `act_wurst_thueringer`, `act_wurst_nuernberger`, `act_wurst_krakauer`, `act_wurst_curry`, `act_roll`, `act_sauce_senf`, `act_sauce_ketchup`, `act_sauce_curry` (each with `fx_sauce_<name>` nozzle empty), `act_shaker_curry`, and `act_plate` (`plate_spot_0..3`). All other sausages/rolls are merged scenery.
- **Deco stalls:** scenery only (`<= 4k` tris of goods full, `1.5k` lite, merged on shared atlas, no `act_` nodes or `items.json` entries).
- **People (`site/src/crowd.json`):** ~80 people full, first 40 for lite; vendors at every stall plus walkers and groups across all lanes.

## Lighting & Budgets

- Bake base colour, roughness, normal, and ambient occlusion (`occlusionTexture` on `uv1`) from Blender; never bake direct lighting into base colour. Real-time night lighting, sky, shadows, bloom, and AgX grade live in `site/src/lighting/`.
- All per-asset triangle/byte budgets, first-load caps, and audio budgets are enforced mechanically by `site/scripts/budget.mjs --strict` and `site/tests/unit.mjs`.
- World coordinates, rotations, and home camera live in `site/src/layout.json` (single source of truth).

## Review

At the end of a round, place preview images (`<= 1280 px` wide JPEG) and a brief `NOTES.md` in `review/round-N/<role>/`.
