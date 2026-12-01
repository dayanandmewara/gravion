# Gravion — Technical Architecture & AI Coding Handoff

Use this document as the source of truth when modifying **Gravion** in Google AI Studio, ChatGPT, GitHub Copilot, or Cursor.

## 1. Repository Structure (Zero-Build PWA)
- `index.html` — Complete self-contained 3D workbench (HTML + Tailwind CDN + Three.js r128 + STLLoader + GLTFLoader + GLTFExporter + jsPDF). No build step is required for GitHub Pages deployment.
- `manifest.json` — PWA web app manifest (`Gravion`, standalone desktop window install).
- `sw.js` — Offline-first service worker caching the app shell and CDN assets.
- `icons/` — Branded Gravion app icons (`icon-192.png`, `icon-512.png`, `favicon.ico`).

## 2. Critical Coordinate & Hardware Invariants (Do Not Break)
1. **Optical Table Dimensions:** `TABLE_SIZE_MM = 1500`, `GRID_COUNT = 58`, `GRID_PITCH_MM = 25`, `GRID_MARGIN_MM = 37.5` (`1425 mm` hole-to-hole span, `3,364` M6 holes).
2. **Coordinate Origin (`A,1` at TA pro corner):**
   - Columns `A..BF` run left-to-right (`+X`, `ix = 0..57`).
   - Display Rows `1..58` run bottom-to-top from the **TA pro front edge** (`hzToTaRow(hz) = 58 - hz`, `zToTaMM(z) = 1500 - z`).
   - Engraved per-hole labels use comma formatting (`A,1`, `AF,12`) via the high-DPI dynamic `updateLocalEngravingPatch()` texture (`1536×1536 px` over `350×350 mm`) to stay razor-sharp without GPU memory bloat.
3. **Minimum Native Laser Height:** `50 mm` above the optical table (`0 mm` riser). All horizontal components in `DEFAULT_DEMO_PROJECT` sit at `y = 50 mm` (upper periscope mirror at `y = 145 mm`).
4. **Official TOPTICA Port Offsets (`LASER_HEAD_SPECS`):**
   - `toptica_tapro`: `400 × 192 × 90 mm`, `nativeBeamHeightMM = 50`.
     - `main` (Front): `localPos: { x: 200, z: -44 }`, `localDir: { x: 1, z: 0 }` (default fiber-coupled via FiberDock to FC/APC outcoupler).
     - `probe` (Rear-Left, 44 mm from back): `localPos: { x: -156, z: -96 }`, `localDir: { x: 0, z: -1 }`.
   - `toptica_dlpro`: `240 × 90 × 90 mm`, `nativeBeamHeightMM = 50`, `main` centered at `{ x: 120, z: 0 }`.
   - `FIBERDOCK_DIM`: `40 × 40 × 41 mm`.
5. **Default Layout (`DEFAULT_DEMO_PROJECT`):**
   - Contains the user's custom-aligned **90-component** cold-atom gravimeter layout (3 TOPTICA lasers, 3 Glass-Plate + NPBS Doppler-free Rb-87 SAS loops, 4 Bragg-tilted double-pass AOMs with centered `VA100` slits, Qubig EOM, 6× Beam Expander, 45° Periscope).
   - Upper-right quadrant (`AL..BE`) is reserved for importing the user's custom vacuum chamber CAD model.

## 3. Key Subsystems Inside `index.html`
- **Optics Physics (`retraceOptics`):**
  - Solid laser-head OBB occlusion (stray beams never pass through laser housings).
  - Bragg-tilted `+1st On-Axis` AOM default (`alignMode: 'first_on_axis'`): +1st order stays on optical axis (`0.0 mm`); 0th order deflects off-axis by $2\theta_B$ and is blocked by centered slits (`slitCenterMM: 0.0`).
  - Thick Glass Plate (`glass_plate`): dual-surface Fresnel reflections (2 parallel probes separated by $\Delta d$) + ~92% refracted pump.
  - Beam rendering (`addBeamSegmentMesh`): logarithmic power-to-brightness mapping (`0.1 mW–1500 mW`) + `THREE.AdditiveBlending` (`depthWrite: false`) for true coaxial beam color mixing.
- **Optomechanics & Collision (`resolveForkAnchor`, `findCollidingComponent`):**
  - Compact black-anodized pedestal + extruded clamping fork (`FORK_SPEC`: `25 mm` slot travel, `rMin = 18 mm`, `rMax = 43 mm`) with fork-to-fork collision avoidance and `Snap: Fork (0.5mm)` fine positioning.
  - 3D OBB SAT non-overlap constraint (`state.preventOverlap`).
- **Grouping & Export:**
  - `state.selectedIds` supports `Shift+Click` multi-select, named `groupId`/`groupName` clubbing, whole-group dragging, height sync, and `±90°` rotation.
  - Shareable 3D Viewer export (`#btn-do-export-3dhtml`) injects `window.__ATOMOPTICS_EMBEDDED_PROJECT__` with `viewerMode: true` and all components locked.

## 4. Recommended Next Enhancements
1. **Browser-side `.STEP` / `.STP` Import:** Integrate `occt-import-js` (OpenCASCADE WASM) into `#modal-import` so users can drop official Thorlabs/TOPTICA/chamber `.STEP` files directly without converting to `.STL`/`.GLB` first.
2. **Vacuum Chamber Viewport Calibration:** Add viewport-axis alignment guides when the user imports their chamber CAD model into the upper-right reserved zone.
3. **Optional Modularization:** If the single-file `index.html` grows beyond ~2,500 lines, split into Vite ES modules (`src/engine/`, `src/scene/`, `src/ui/`) with a GitHub Actions workflow deploying `dist/` to GitHub Pages.
