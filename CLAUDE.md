# MyTrophy

Web app that turns a `.gpx` route into a 3D-printable terrain piece, used like a trophy. The system generates the terrain piece and, as a separate uncolored part, the base tray it sits in. The two are held together by magnets.

## Repositories

| Folder | Role | Stack | Git |
|---|---|---|---|
| `MyTrophy/` | Frontend | Next.js (App Router, TypeScript), Tailwind | own repo |
| `MyTrophyService/` | Backend | NestJS monorepo, microservices over TCP | own repo |

Each folder has its own `CLAUDE.md`. Each backend service has one too, under `MyTrophyService/apps/<service>/`.

- Package manager: npm.
- Root `POC_GPX/` is its own git repo (remote `Pakdeepum/POC_GPX`). Its `.gitignore` excludes `MyTrophy/` and `MyTrophyService/`, so app code changes are committed only inside those two repos.
- `Exam/` holds sample GPX files from the user for manual tests.

## Plans

| File | Status | Scope |
|---|---|---|
| `MyTrophy/docs/plan-shop-admin.md` | Draft, not started | Frontend: shop and admin apps (monorepo), login, CMS, banners, orders and payment, packages, points, admin workshop, print queue. Written in Thai. |
| `MyTrophyService/docs/scaling-plan.md` | Draft. The data move to Neon and R2 (part of 4.5 and 4.6) is done (2026-12-01, `MyTrophyService/docs/database-spec.md`); the rest is not started. | Backend: scaling, and the pre-go-live plan in section 4 (hosting, generation queue, Neon, R2, Traefik, CI/CD). Section 4.18 maps the shop and admin plan; 4.19 is the proposed combined order of work. |
| `MyTrophyService/docs/plan-nameplate.md` | Done (N1–N7); the font test print and the checks in Blender and a slicer are pending | Both repos: a separate two-color nameplate with the user's text, glued onto the base rim; wider rim; new downloads (body and base 3MF, body STL, plate files, GLB for Blender). Phases N1–N7, all questions answered. |

- Read the shop and scaling files before implementing any phase of them.
- The shop and scaling files cite each other's numbers (features, problems, phases, questions, sections). Never renumber; add new items at the end. The nameplate plan follows the same rule.

## Requirements

1. Upload a `.gpx` file and show the route on a map.
2. Use real map location and real terrain elevation.
3. Frame shape is selectable: pentagon, square, hexagon, circle, ellipse.
4. Each terrain type has a configurable color. Route color and base color are configured separately.
5. A print has at most 4 or 7 colors (a per-project setting). Terrain types, route, buildings and roads all count. The base color does not.
6. Generate the terrain piece, with magnet holes to assemble onto the base. The base is generated as a separate part.
7. Frontend: Next.js. Backend: NestJS microservices.
8. Database: Neon PostgreSQL, files in Cloudflare R2 (JSON files in a `db` folder until 2026-12-01). Schema, naming rules and R2 folders: `MyTrophyService/docs/database-spec.md`.
9. Build screens so the core functions work end to end first. UI polish comes later.
10. Show real buildings on the map and add them to the 3D file.
11. A separate nameplate with the user's text (plate in one color, raised letters in another), glued onto the base rim.

## Product decisions

- **Base:** a tray with a rim, one per frame shape and size (15 in all). The terrain piece sits down in its pocket, and the rim acts as the frame.
  - Pocket: the cut outline grown by 0.3 mm per side, 4 mm deep, with a 0.6 mm × 45° lead-in at the top. The terrain edge stands at least 3.2 mm above the rim.
  - Rim width: 8 / 14.5 / 14.5 mm at 100 / 150 / 200 mm (was 6 / 8 / 10). Wide enough for the nameplate on its flat top: 1 line of text at 100 mm, 2 lines at 150 and 200 mm (see `MyTrophyService/docs/plan-nameplate.md`). A square tray is 116.6 / 179.6 / 229.6 mm wide; the widest is the pentagon at 200 mm (234.8 mm), still within a 256 mm plate.
  - Floor 6.4 mm, total height 10.4 mm.
  - "My Trophy" is engraved 1 mm deep in the pocket floor (hidden under the terrain piece). Cap height 6 % of the size; hand-made single-stroke letters, no font package.
  - No color. Every model has the base for its shape and size: its own 3MF (from the nameplate work on; before, a second object in the model 3MF) and an STL in the ZIP. `npm run build:bases` also writes all 15 as standalone STLs to `MyTrophyService/storage/bases/` (not committed; the same bytes as a model's `base.stl`).
- **Nameplate:** a separate plate with the user's text, printed apart and glued by hand onto the flat top of the base rim. Bases stay generic, so they can be printed in stock.
  - Plate 1.6 mm thick in one filament, letters raised 0.6 mm in another (slots `plate` and `plateText`; default Black plate with White letters, PLA Jade White). The two slots never count toward the color limit or the "outdated" check: the plate is built apart from the model, so editing it never makes a model outdated.
  - Lines: 1 at 100 mm, 2 at 150 and 200 mm (line 1 is the inner one, next to the terrain). English letters (mixed case), digits, space and `. , : - / & ' ! ( ) #` only.
  - Font: hand-made single-stroke monospace, no font package. Stroke 0.8 mm at every size, at least 0.5 mm between strokes, 4 mm per character, caps 3.9 mm. Sans-serif: double-story a; I a plain bar, l with a tail, 1 with a flag.
  - Place: on polygons, the front (south) edge of the rim, a band ending on the corner bisectors. On circle and ellipse, a full ring: letter tops toward the center, the text centered at 6 o'clock and read left to right from the front. The plate keeps 0.2 mm from both edges of the rim's flat top.
  - Fixed character limits per line (one empty cell where a ring's ends meet, 0.5 mm from the polygon corners):

    | Size | Pentagon | Square | Hexagon | Circle | Ellipse |
    |---|---|---|---|---|---|
    | 100 | 15 | 25 | 12 | 80 | 70 |
    | 150 (line 1 / 2) | 23 / 25 | 37 / 41 | 18 / 20 | 119 / 129 | 105 / 115 |
    | 200 (line 1 / 2) | 31 / 33 | 50 / 53 | 25 / 27 | 158 / 168 | 139 / 149 |

  - Text over the limit or with another character is rejected (`INVALID_PLATE_TEXT`, 400). A shape or size change keeps the text even when it no longer fits; the UI marks it and hides the plate buttons until it is edited. New projects start with no text; no text means no plate.
  - A glyph test print (`npm run build:glyph-sheet`) checks that the letters read well. Pending.
- **Sizes:** user picks 100, 150 or 200 mm (widest dimension). 50 mm was dropped: too small for the terrain detail. 200 mm uses 0.67 mm grid cells (the 300 cells per side cap).
- **Frame:** cut outline only, no raised rim. The base acts as the frame.
- **Shape defaults:** pentagon point-up, hexagon flat-top, ellipse 4:3.
- **Connectors:** magnets, no pins. One Ø5 × 5 mm disc magnet on each side: 3 holes in the terrain underside and 3 in the base pocket floor, at the same places. Each hole is the magnet + 0.2 mm: Ø5.2 mm, 5.2 mm deep.
  - Hole layout (shared by terrain and base): rays at 90°, 210° and 330° from the outline's vertex centroid; each hole sits at 65 % of the way to the outline.
  - Glue the terrain magnets all the same way up and the base magnets the opposite way, so they attract.
- **Terrain thickness:** at least 7.4 mm under the lowest point: a 5.2 mm hole, a 1 mm roof over it, and the deepest cut from the top: a 1 mm water cap recessed 0.2 mm. Projects stored with a smaller value read as 7.4.
- **Colors are filaments:** no free RGB. Every color slot picks a filament from a catalog of market filaments (Bambu Lab PLA Basic and PETG HF for now).
  - Slots: the 6 terrain types, route, buildings, roads, base, plate, plate text.
  - One material per project (`pla` or `petg`), because PLA and PETG bond poorly. A material change moves every slot to the same color name in the new material, else the nearest color.
  - Catalog: committed seed `MyTrophyService/seed/filaments.json`, merged into the `mst_filament` table on start (a seed entry replaces the stored filament with the same id, kept as its `code`; the picker follows the seed order). A filament that is no longer sold stays usable by the projects that already have it.
  - Defaults (PLA): Beige land, Blue water, Red route, Light Gray buildings and roads, Black base. PETG: Cream land, Blue water, Red route, Gray buildings and roads, Black base. A new project prints 3 filaments; buildings and roads share a 4th, so turning both on stays within 4.
- **Color limit:** 4 or 7 distinct filaments over the whole print, a per-project setting (default 4). Most printers take 4 filaments; 7 is for testing.
  - Counted: all 6 terrain slots (even when a type is not in the area), the route, and buildings and roads while they are on. The base and the nameplate are printed separately and never count.
  - Slots that share a filament print as one part. In the 3MF the part is named after all its members, for example `Green + Urban - Bambu Lab PLA Basic Beige (10201)`.
  - A change that puts the project further over its limit is rejected with `TOO_MANY_COLORS` (400). Generation over the limit fails the same way.
- **Base color:** the filament of the separately printed base. Used in the 3D preview and the GLB only.
- **Nameplate colors:** the filaments of the plate and its letters. Used in the nameplate 3MF (part colors and names), the 3D preview and the GLB.
- **Terrain types (6), from ESA WorldCover:** `terrain` (default: bare ground and every class not listed), `water` (80), `forest` (10 trees, 95 mangroves), `green` (20, 30, 40, 90, 100: shrubs, grass, crops, wetland, moss), `urban` (50), `snow` (70). They work for GPX files from abroad too.
  - Cells without WorldCover data (open sea, missing tile) are water at or below sea level, else terrain.
  - Tie-break priority: water > snow > urban > forest > green > terrain.
- **Terrain color parts:** each terrain filament other than the `terrain` one is a cap: the top 1 mm of the terrain, cut along the region outline. Hard boundaries, no gradients.
  - Water is always its own region, whatever its filament, so the class grid is fetched for every model. With the terrain filament it merges into the terrain part and shows as a groove.
  - Patches under 2 mm² and strips under 0.8 mm wide take the color around them.
  - A water patch whose height (10th to 90th percentile) spans at most 10 m prints flat at its 10th percentile, so lakes print flat.
- **Surface levels:** water sits 0.2 mm and roads 0.1 mm below the terrain surface (water < roads < terrain), so the print reads as layered. Other color caps are flush. Every cap stays 1 mm thick below its level.
  - Recessed strips under about 0.64 mm next to the route go back to terrain, and terrain strips under 0.8 mm between water, roads, the route and the frame edge are filled, so no step leaves a thin fin.
  - Color regions show in the 3D preview only, not on the map.
- **Route:** raised ribbon, 0.6 mm high above the terrain surface (also over recessed water and roads). Route height comes from elevation data, not GPX elevation.
  - Width is a per-project setting: 0.4–2.0 mm in 0.1 mm steps. 0.4 mm is one standard nozzle line, the thinnest printable width. New projects start at 0.8 mm; older projects keep 1.2 mm until edited. The height is not a setting.
  - The ribbon is a separate part that sits 0.6 mm into the terrain. The terrain part has a matching groove, so the parts do not overlap.
  - The height is a constant (`routeGeometry.heightMm`); older projects' stored 0.8 mm is ignored.
  - At the frame edge the ribbon is cut flush with the outline. Pieces narrower than min(0.8 mm, 0.8 × width), measured before the flush trim, are removed, so with 0 % padding a route that runs along the edge can lose those pieces.
  - Gaps under 0.8 mm (two nozzle lines) between route passes are filled with route, so no unprintable terrain strip is left between them.
  - If nothing printable is left, the model has no route part and the UI shows a notice.
- **Nozzle:** a per-project setting, 0.4 mm (default, also for older projects) or 0.2 mm. It sets the narrowest part that stands up from the terrain: buildings (both modes) and landmark models. Such a part can wobble, snap or be knocked off by the nozzle, so it must be two lines wide.
  - 0.4 mm: at least 0.9 mm wide (two 0.45 mm lines; Bambu Studio lays 0.42 mm lines, so 0.8 left no margin) and 1.3 mm². Landmark models 12 / 15 / 18 mm.
  - 0.2 mm: at least 0.5 mm wide and 0.4 mm². Landmark models 10.4 / 13 / 15.6 mm (1.3 × the first size; the finer nozzle keeps the detail).
  - Inlays (colors, water, roads, rivers) and the route keep their limits with every nozzle: they sit in the terrain and cannot fall over, their detail is limited by the data, and finer limits would add triangles for nothing.
  - The building layer depends on it, so the map shows what prints. It counts in the "outdated" check only while buildings are on.
  - Measured on Bangkok 9.6 km at 200 mm (city blocks, roads, 2 models): 0.4 mm 1.40M triangles, 0.2 mm 1.45M (building pieces 913 → 1672). At 150 mm: 681k and 738k.
- **Buildings:** OSM buildings from the Overpass API, drawn on the map and printed as their own color part.
  - The map and the model use the same printable layer file, so the map shows exactly the buildings that print. While buildings are on, the map style's own buildings are hidden.
  - On/off is a per-project setting, off for new projects (older projects read as on). While on, the building filament counts toward the color limit.
  - **Mode**, a per-project setting: `landmarks` for new projects, `cityBlocks` for older ones (read as such). The layer depends on it, so the map shows the mode that prints.
    - City blocks: buildings closer than the nozzle minimum (0.9 / 0.5 mm) merge into blocks. Blocks are split by the roads (always, even with roads off), OSM rivers and water areas, and kept 0.4 mm from the route.
      - A piece under the nozzle minimum (0.9 mm and 1.3 mm², or 0.5 mm and 0.4 mm²) is enlarged to a little over it (0.92 mm and 1.35 mm², or 0.52 mm and 0.42 mm²) when it is at least 0.4 mm wide and 0.16 mm²; smaller pieces are dropped. Overpass downloads every building at least 0.4 mm wide (both modes and both nozzles share that download).
      - Block height: the area-weighted median of its buildings. A building at least max(1.5 × that, that + 6 m) tall stands on the block as a tower.
      - On the model, a block whose ground varies by more than 0.4 mm is split into 4 mm terrace tiles, so its roof steps down the slope. Tile slivers join a neighbor tile.
    - Landmarks: at most 50 of the most prominent buildings, each stretched across its short side to at least 2 mm (at most 3×; wider ones stay as they are), placed clear of the route (+0.4 mm), the roads (while on), OSM rivers and water areas, the frame edge and each other (the nozzle minimum).
    - Score = (1 + Wikipedia language count from Wikidata) × (1 + tag bonus) × √(height × area) × utility factor: fame first, size second. Tag bonus (capped at +5): wikidata/wikipedia +3; historic, tourism (not hotels), place of worship, temple-type building, tower +2 each; mall, civic amenity or building, name +1 each. Sheds, warehouses and other utility buildings ×0.3.
    - Fame of a named place (a temple's grounds, a museum site, a POI node with `wikidata`) goes to one building in it: the one that looks most like the place (its own tag bonus), then the largest. If that building cannot be placed, the next one in the place gets the fame.
    - Placement, most prominent first (at most 150 tried): original center, then nudged (rings of ¼ to 1 × the short side, the direction away from the overlap first), then a smaller short side (1.6, 1.2, then 0.92 or 0.52 mm by the nozzle, never below its own), then cut around what wins (pieces at least the nozzle minimum), else skipped.
    - Heights follow the data rule below (no landmark minimum). A building with an uploaded landmark model prints the model instead (below).
    - When Wikidata cannot be reached and nothing is cached, landmarks are ranked by their tags and the map shows a notice; generation goes on.
  - Height: OSM `height`, else `building:levels` × 3 m, else 6 m. The same vertical exaggeration as the terrain, clamped to 15 mm above the ground (was 20), and at least 0.4 mm above the highest ground under the footprint. Flat roofs; the bottom sits 0.6 mm below the lowest ground under the footprint.
  - Landmarks and blocks print at least the nozzle minimum wide and large (smaller holes are filled). At most 5000 features / 60k vertices, largest first. `building=roof` (open canopies) is left out.
  - Areas wider than 40 km get no buildings (the UI shows a notice). At that scale only very large buildings would remain.
  - The route, roads and water win: buildings are cleared from their footprints (and stop 0.02 mm short of the route ribbon, so no micron-thin terrain sheet is left between them). Priority is route > roads > water > buildings > other terrain color parts > terrain.
  - If Overpass fails during generation, generation fails with `BUILDINGS_UNAVAILABLE` (502).
- **Landmark models:** a library of user-uploaded 3D models (menu "Landmark models"), each tied to one OSM building or to a point picked on the map (a monument that is not in the building data, such as the Giant Swing). While buildings are on, a model whose point is inside the outline prints in place of its building (or on its point), in both modes, in the building filament (the same part).
  - Upload: STL (binary or ASCII), Z up, at most 30 MB and 500k triangles. The units do not matter (the print size is fixed). It must be a closed solid (manifold); a mesh with holes or crossing surfaces is rejected with the reason, and no repair is tried.
  - Shells: model files often hold several shells that overlap (a spire standing into a roof) or one whose faces point inward (read as a hole, so what stands on it floats). Each shell is turned outward and all are joined into one solid, also for models uploaded before. A piece that still does not reach the model's bottom would print in the air: the upload is rejected (`floatingParts`), and such pieces of older uploads are left out of the print.
  - Each model has a name, an optional Wikidata QID, the osmId of the building it replaces (none for a model on a point), that building's center point or the picked point, and a rotation (whole degrees clockwise seen from above; at 0 the model's +Y side faces north).
  - The page searches a place by name or QID (Wikidata) and flies the map there, loads the OSM buildings about 150 m around the map center (Overpass, cached 30 days), and the user clicks the building. In point mode a click anywhere on the map picks the point, or the coordinates of the found Wikidata place are used. The model outline is drawn over the pick so the rotation can be matched by eye (30 m across when there is no building to size it).
  - Stored in the `mst_landmark_model` table and in R2 as `Base/landmark-models/<uuid>.stl`. A delete is soft; the file of a replaced or deleted model is removed.
  - Size: the longest side of the model's XY box is 12 / 15 / 18 mm at 100 / 150 / 200 mm with the 0.4 mm nozzle, 10.4 / 13 / 15.6 mm with the 0.2 mm nozzle, scaled the same on every axis, so the height follows the model (no terrain exaggeration). A model taller than 15 mm (was 20) is scaled down as a whole, so it also prints narrower (at 200 mm with the 0.4 mm nozzle: a model taller than about 0.83 × its longest XY side).
  - Thin parts: the model is sliced every 0.2 mm; parts of a slice narrower than the nozzle minimum (0.9 / 0.5 mm) are grown to 1–1.5 × it. Thick parts keep the model's surface. Overhangs are left to the slicer. The Grand Palace (thin spires) grows 36 % in volume with the 0.4 mm nozzle at 18 mm, 12 % with the 0.2 mm nozzle at 15.6 mm; Golden Mountain about 1 %.
  - Placement: centered on its point and turned by its rotation. It stays 0.4 mm from the route: when it hits, it is nudged (rings up to its own size), else the part over the route is cut off. The same at the frame edge and against an older model (0.4 mm apart). At most 20 models per area, oldest first.
  - The building it replaces (its osmId, else the building that holds the point; a model on a point replaces a building only when it stands in one) is left out. In landmarks mode the named place it stands in (and places with its QID) go with it, so no other building of the same grounds inherits the fame. Models do not count toward the 50 landmarks.
  - Priority: route > model > roads > water > buildings. Roads and water give way to the model; other buildings stay 0.4 mm clear of it.
  - Height: its bottom sits on the highest ground under it; a plinth (its bottom outline) fills down to 0.6 mm below the lowest ground, so the whole model stays visible on a slope.
  - The map shows the model's footprint (its outline seen from above) like the other buildings. Uploading, editing or deleting a model near a project marks that project's model outdated (while buildings are on).
- **Roads:** OSM roads from Overpass, printed as a color inlay 1 mm thick, recessed 0.1 mm (see surface levels). Not drawn on the map.
  - On/off is a per-project setting, off by default (older projects read as off). While on, the road filament counts toward the color limit.
  - Major classes: `motorway`, `trunk`, `primary`, `secondary`, `tertiary`; `_link` roads are left out. Areas wider than 40 km keep only motorway, trunk and primary.
  - Minor classes `unclassified` and `residential` print only on areas of 50 m of ground per mm or less (5 / 7.5 / 10 km at 100 / 150 / 200 mm). Wider areas would print as solid road color.
  - Density guard: when the minor pieces (length × 0.8 mm) would cover more than 25 % of the outline, all of them are dropped and the major roads stay. The model shows a notice.
  - Width at print scale: motorway and trunk 1.2 mm, primary 1.0 mm, all other classes 0.8 mm. Gaps under 0.8 mm are filled, so a dual carriageway prints as one road.
  - Pieces shorter than 2 mm inside the outline are dropped. At most 100k vertices, most important class first, then the longest.
  - Roads in a tunnel or culvert (`tunnel=yes|culvert`) are left out.
  - Bridges (OSM `bridge`, any value but `no`) are not recessed: they print flush with the terrain, in the road color, lengthened 0.5 mm at each end so the deck spans the water edge. A river under a bridge shows as water on both sides of a flush deck.
  - With buildings on, one Overpass request fetches buildings and roads together. Otherwise a roads-only request is made.
  - If Overpass fails during generation, generation fails with `ROADS_UNAVAILABLE` (502).
- **Rivers, canals and water areas from OSM:** printed as part of the water region in every model, whatever the toggles. Not drawn on the map.
  - Lines: `waterway=river` and `waterway=canal`, and `waterway=stream` only with a `name` (for example Khlong Mae Kha). No ditches or drains, nothing in a tunnel or culvert.
  - Areas: `natural=water` with `water=moat|river|canal|lake` (ways and multipolygons). Ponds, reservoirs, wastewater and water without a `water` tag are left out. WorldCover misses narrow water such as the Chiang Mai moat (it reads as urban), so these areas fill it in.
  - Line width at print scale: river 1.0 mm, canal and stream 0.8 mm. Rivers and water areas up to 400 m of ground per mm (40 / 60 / 80 km at 100 / 150 / 200 mm), canals and streams up to 100 m/mm (10 / 15 / 20 km). Wider areas get none.
  - They join the WorldCover water: recessed 0.2 mm, the water filament. When water uses the terrain filament, they print as a groove in the terrain part. They are not flattened like lakes.
  - Line pieces shorter than 2 mm and areas smaller than 2 mm² inside the outline are dropped (smaller islands are filled). At most 50k vertices of lines (rivers first) and 50k of areas (largest first).
  - They come from the Overpass request the buildings or roads already make; with both off, a waterways-only request is made. One request per generation at most.
  - If Overpass fails during generation, generation fails with `WATERWAYS_UNAVAILABLE` (502). A stale cached answer is still used.
- **Part gap:** parts never touch exactly. Each part gives up its neighbor's volume grown by 0.001 mm, because export rounding (3MF 4 decimals, STL float32) would make touching faces overlap. Cap floors sit 0.02 mm above their pocket floors, so the gap holds on slopes up to 19:1. The gaps are far below print resolution.
- **Area:** auto-fit to the route bounding box, plus a user padding %.
  - Padding is 0–100 %, default 10.
  - `area.sizeMeters` is the east-west ground width of the outline, which maps to `sizeMm`.
  - The area is fitted again when the shape or padding changes, so the padded route box always fits inside the cut outline.
- **Shape geometry:**
  - The map outline and the mesh outline come from one shared function (`libs/common/src/frame-outline.ts`).
  - Circle and ellipse use 128 segments.
  - The ellipse is wide east-west, and north is always up.
- **Manual exaggeration:** 0.5–20×.
- **Settings changes:** older models are kept. The UI shows an "outdated" hint until the user generates again.
- **GPX parsing:** all tracks and segments are joined into one route line. Upload limit is 20 MB.
- **Vertical exaggeration:** auto mode fits relief to about 20 mm, capped at 10×, so flat areas do not amplify data noise. The user can override it manually.
  - Auto mode also keeps 3 m of data noise at or below 0.8 mm on the print (never below 1×). This binds only in small flat areas, for example 4.3× instead of 10× for the Chiang Mai moat (1.6 km at 100 mm). Manual mode has no such cap.
- **Terrain smoothing:** the elevation data has about 30 m of detail and a few meters of noise, so small areas printed waves. Heights are smoothed as if averaged over 60 m of ground (Gaussian).
  - The grid cell already covers part of that, so the added sigma is √(60² − cell²). Grids with cells of 60 m or more (areas wider than about 15 km at 100 mm or 22 km at 150 mm) are not changed.
  - Flat areas print with a high exaggeration, which turns the noise into waves (buildings and trees count as ground in the data, for example in Bangkok). Above 4× the footprint grows in proportion: 60 m × exaggeration / 4, at most 150 m (at 10×). The exaggeration is the one the heights get after the 60 m pass. Bangkok 9.6 km at 200 mm: relief 9.8 → 5.4 mm, and 16 % fewer triangles.
  - Steep terrain at a low exaggeration needs no smoothing: the noise is too low to see, and smoothing only blunts the ridges. The footprint applies in full only when 3 m of noise would print at least 0.4 mm high; below that it shrinks in proportion. Phu Soi Dao (8.8 km at 100 mm, 1.1×, 0.04 mm of noise) is not smoothed; the Chiang Mai moat and Bangkok are unchanged.
  - Always on, in auto and manual mode. No project setting.
  - The goal is fewer waves, not a flat plate: gentle real relief stays.
  - Sea nodes (height 0) stay at 0, and the coast is not pulled down toward the sea.
- **3D preview:** each part uses the color stored with the model (its filament's hex), and the piece sits in the real base tray in the base color. The nameplate of the saved text sits on the rim in its colors (when the model has the project's shape and size). Models from before P6 sit on a preview-only plinth.
- **Output:** downloads of a model (models from the nameplate work on):
  - Piece 3MF: one part per filament, no base. It holds one parent object made of the parts, so a slicer loads one object with aligned parts. Each part has a display color and a name with the full filament label, so the user knows which spool to load.
  - Piece STL: every part in one binary STL, each part its own shell, no base, no color (STL has no color a slicer reads). A slicer splits it into its connected pieces.
  - Base 3MF: the base alone, no color.
  - ZIP: one binary STL per filament, the base STL and `ATTRIBUTION.txt`, plus `…-plate.stl` and `…-plate-text.stl` when the project has text that fits.
  - GLB (glTF binary) for CG in Blender: the base, the piece on its pocket floor and the nameplate on the rim, each in its filament color, at real size (meters, Y up).
  - Older models keep their downloads: the 3MF with the base as a second, uncolored object 10 mm beside the piece, and the ZIP.
  - Model files are in R2. When a new model of a project is saved, the files of its older models move from `Model/Current/` to `Model/History/` and still download. A daily job deletes them after 3 days in history (`MODEL_HISTORY_RETENTION_DAYS`; dry run until `MODEL_CLEANUP_DRY_RUN=false`). A model without files is `expired`: its downloads answer 410 `MODEL_EXPIRED`, and the UI shows a notice instead of the preview and the downloads.
  - The nameplate has its own downloads in the nameplate section: a 3MF with the plate and the letters as two colored parts, and an STL with both parts. They follow the saved text and need no model.
  - The per-part STLs are stored for the preview. The ZIP with the nameplate, the GLB and the nameplate files are built at the first download and cached.
  - Download names: `mytrophy-<project name>` plus the suffix (for example `-base.3mf`, `-stl.zip`), also for the STLs inside the ZIP. The name loses its spaces and the characters a file name cannot hold; Thai stays. A project name that leaves nothing gives `mytrophy-<id8>`.
  - The "outdated" check (config hash) counts the material, the filament of every printed slot (id, hex and name), and the buildings and roads toggles. The building and road filaments count only while those are on. The base filament and the color limit do not count.
  - The 3MF description and an `ATTRIBUTION.txt` in the ZIP name the data sources: ESA WorldCover always (every model reads it), OSM ODbL only when the model prints OSM data (a buildings or roads part, or any OSM waterway or water area).
- **Generation:** synchronous request (up to 300 s; a dense city at 200 mm takes about a minute of mesh work). No auth for the POC.
  - Triangles: a model over 1.5M is still made and shows a notice (large file, slow slicer); over 2M it fails with `TOO_MANY_TRIANGLES` (422) and a message with what to change (smaller area, roads off, landmarks mode, lower exaggeration).
  - While it runs, the UI shows a checklist under the button: load map data, load buildings, load roads and rivers (only rivers while roads are off), build the file. Each row is waiting, running, done or failed. Rows of a feature that is off are hidden.
  - The frontend polls `GET /api/projects/:id/models/progress` every second while the request is pending. The state lives in the gateway's memory, so only gateway-level steps show: all mesh work is in "build the file".
  - When generation fails, the checklist is hidden and the error notice shows.

## Data sources (free, no API keys)

| Purpose | Source | Notes |
|---|---|---|
| Map display | OpenFreeMap style via MapLibre GL | OSM attribution required |
| Elevation | AWS Terrain Tiles (Terrarium PNG) | Decode `(R*256 + G + B/256) - 32768`. Oceans contain bathymetry, so clamp water. Attribution required. |
| Land cover | ESA WorldCover 10 m v200 (COG on public S3) | CC-BY 4.0, attribution required. Read with HTTP range requests, cached per block. |
| Buildings, roads, waterways and water areas | Overpass API (OpenStreetMap), `overpass-api.de` | ODbL, attribution required on the map and in the files. Public server: one request at a time, cache 30 days. It can queue a request for 30–45 s. |
| Landmark fame and place search | Wikidata API (`wbgetentities` sitelinks, labels and coordinates; `wbsearchentities`) | CC0, no attribution required. One request at a time (50 ids each), sitelinks cached 30 days (the place search is not cached), generic User-Agent. |

## UI language

- Two languages: Thai (`th`) and English (`en`).
- All UI wording lives in the database: the `form_wording` table, one row per key with its Thai and English text. The API sends it as `{ "<key>": { "th": "...", "en": "..." } }`.
- New keys go in the committed seed `MyTrophyService/seed/wordings.json`. project-service merges missing keys into `form_wording` on start and never overwrites existing values.
- `project-service` owns wordings. The frontend loads them through `GET /api/wordings`.
- Default language is Thai. The user's choice is saved in the browser (`localStorage`).
- If wordings fail to load, the frontend shows one hard-coded bilingual message with a retry button. This is the only hard-coded UI text.
- No i18n package.

## Coding rules (all projects)

- PascalCase for functions, const functions, class methods, classes and interfaces, for example `ParseGpx()`.
- lowerCamelCase for variables, including those inside functions, consts, classes and interfaces.
- Names a framework requires are exempt and follow the framework:
  - React hooks `useXxx`
  - Next.js `generateMetadata`, route handlers `GET`/`POST`
  - Nest lifecycle and interface methods (`onModuleInit`, `canActivate`, `transform`)
  - Nest kebab-case file names
- Put a newline before `if`, `return` and comments.
- Write a description comment above every function and every block of complex logic.
- Do not install a package that is not in the approved list without asking first.

## Approved packages

**Frontend:**
- `next`, `react`, `react-dom`, `typescript`, `@types/*`, `eslint`, `eslint-config-next`
- `tailwindcss`
- `maplibre-gl`, `react-map-gl`
- `three`, `@types/three`, `@react-three/fiber`, `@react-three/drei`

**Backend:**
- Nest CLI defaults: `@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express`, `reflect-metadata`, `rxjs`, plus dev tooling
- `@nestjs/microservices`, `@nestjs/config`
- `class-validator`, `class-transformer`
- `@types/multer`
- `fast-xml-parser`, `pngjs` (typed by a local `pngjs.d.ts`, not `@types/pngjs`), `geotiff`
- `manifold-3d`, `fflate`
- `pg`, `@types/pg`, `@aws-sdk/client-s3`, `@aws-sdk/s3-request-presigner` (Neon and R2, approved 2026-11-30)
- `typeorm`, `@nestjs/typeorm` (entities for Neon, approved 2026-11-30)

Use built-in `fetch` (no axios) and `crypto.randomUUID()` (no uuid).

## Milestones

| Phase | Scope | Done when |
|---|---|---|
| P0 (done) | Scaffold both repos and the 4 services | All services start. `GET /api/health` reports every service OK over TCP. |
| P1 (done) | GPX upload, parse, persist, map view | Sample `.gpx` shows on the map. `db/projects.json` and `db/gpx-files.json` are written. |
| P2 (done) | First full flow: square frame, one color | Terrain grid, solid mesh, STL download and 3D preview work. STL opens as manifold at the chosen size. |
| P3 (done) | All 5 shapes, sizes 50/100/150, padding, exaggeration | Every shape gives a manifold mesh whose outline matches the map overlay. |
| P4 (done) | Route part, 3MF and STL ZIP | Opens in a slicer as one object with aligned parts. |
| P4.5 (done) | OSM buildings on the map and as their own part | Map buildings match the model. `check:3mf` shows disjoint parts (0 overlap). |
| P5 (done) | Filament catalog colors, terrain colors from WorldCover, optional OSM major roads | A lake becomes its own part. A color over the limit (4 or 7) is rejected. `check:3mf` shows disjoint parts (0 overlap). |
| P6 | Magnet holes and base tray | One hole layout for terrain and base. The 3MF has the base as its own object, the ZIP a base STL. 15 standalone base files. Test print fits the base. |
| — | Wordings (th/en) | Wired in during P1 and used by every screen after that. |
