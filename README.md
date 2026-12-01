# Gravion — 3D Optical Table & Cold-Atom Optics Workbench

**Gravion** is a browser-based 3D optical bench planner and physics simulator built for cold-atom physics and cold-atom gravimeter development. It runs 100% client-side as an installable Progressive Web App (PWA) on GitHub Pages, Cloudflare Pages, or Netlify.

## Core Capabilities
- **1500 × 1500 mm Metric Optical Table:** 58 × 58 M6 tapped hole grid (25 mm pitch, 37.5 mm border margins) with laser-etched border rulers and high-DPI zoom-adaptive comma-separated hole coordinates (`A,1` starting at the TA pro front-left corner).
- **Realistic Lab Hardware:**
  - Official-dimension **TOPTICA TA pro** (`400×192×90 mm`, dual independent outputs: Front Main + Rear-Left Probe) and **TOPTICA DL pro** (`240×90×90 mm`) with independent shutters, custom beam display colors, and **FiberDock** (`40×40×41 mm`) PM fiber routing to **FC/APC collimators**.
  - **Thorlabs KM100** & **Polaris-K1** kinematic mirror mounts, **LMR1** lens mounts, **RSP1** $\lambda/2$ & $\lambda/4$ rotation mounts, **PBS / NPBS** cubes, **Thick Glass Plates**, **Rb-87 Vapor Cells**, **Bragg-tilted TeO₂ AOMs**, **Qubig-style EOMs**, **VA100 Adjustable Slits**, **Knife-Edge Blocks**, **ID25 Irises**, **D-Shaped Pick-Off Mirrors**, **BT610 Beam Dumps**, **6× Cage Beam Expanders**, and **45° Periscope Mirrors**.
  - Black anodized pedestal pillars with collision-aware **clamping forks** supporting `0.5 mm` fine positioning around bolted M6 screws.
- **Live Optics Physics Engine:** 3D ray-plane & solid laser-housing OBB intersection, Jones polarization calculus, Gaussian complex $q$-parameter ABCD beam propagation with a live **$w(z)$ Profile** drawer, logarithmic power-scaled beam brightness, and additive beam color mixing.
- **Workflow & Sharing:** Multi-select & named **Grouping** (drag, height, `±90°` rotate), laser-specific **Sync Height**, **3D Non-Overlap** collision prevention, **Save/Load** (`.gravion.json`), **Multi-View Engineering PDF**, **Locked Shareable 3D Viewer (`.html`)**, **3D `.GLB`**, **CSV BOM**, and local `.STL`/`.GLB` CAD import.

## Development & AI Handoff
See [`HANDOFF.md`](./HANDOFF.md) for the complete architecture, coordinate conventions, and engineering invariants before making edits.
