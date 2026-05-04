# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Single-page 3D planning tool for aquariums and paludariums with their stands. The user configures dimensions, chooses tank type, picks wall color, and sees a live Three.js preview with weight/volume calculations.

## Running

Open `index.html` directly in a browser — no build step, no server required. All dependencies load from CDN via importmap (Three.js 0.160 + OrbitControls).

## Architecture

Everything lives in `index.html` as a single file: CSS → HTML sidebar → HTML canvas viewport → importmap → ES module script.

### 3D scene structure

| Object | Lifecycle | Description |
|---|---|---|
| `floor` | Static | Infinite plane, warm wood color |
| `sun` / `fill` | Static | Directional lights; never rebuilt |
| `wallMat` / `ceilMat` | Persistent material | Room wall/ceiling color — geometry rebuilt, material reused so color picker works live |
| `M_palu.substrate` / `M_palu.screen` | Persistent material | Paludarium-specific materials |
| `grp` (THREE.Group) | Rebuilt on `_update()` | Holds room walls, ceiling, stand, tank, lights |

`clearGrp()` traverses `grp` recursively (including sub-groups used by hinged doors), disposes every mesh geometry, removes the group, and assigns a fresh one. Shared materials in `M` and `M_palu` are never disposed.

### Build functions

All coordinates in cm. X = comprimento, Z = largura (depth), Y = altura. `z0` is the stand's Z center — computed in `_update()` to place the stand flush against the back wall.

| Function | Description |
|---|---|
| `buildRoom(mC, mL, mA, aA, RD)` | Back wall, left/right walls, ceiling as `PlaneGeometry` added to `grp`. Room sized proportionally: `RW = max(mC×4.2, 460)`, `RD` passed in, `RH = max((mA+aA)×2.6, 300)` |
| `buildStand(C, L, A, mdf, z0)` | MDF cabinet: top/bottom panels, two side panels, back panel, middle shelf, two front door panels with handles |
| `buildAquarium(C, L, A, gtMM, yBase, z0)` | Five glass panels + silicone rim trim + water fill (90%) + PointLight inside water |
| `buildPaludarium(C, L, A, gtMM, yBase, waterH, doorType, z0)` | Four glass panels (no front) + horizontal divider at `waterH` + water fill + substrate layer + front doors + top screen mesh + two PointLights (blue for water, green for land) |
| `_slidingDoors(C, A, gt, yBase, frontZ)` | Two overlapping glass panels on separate Z tracks with top/bottom rails and handles |
| `_hingedDoors(C, A, gt, yBase, frontZ)` | Two `THREE.Group` sub-groups, each rotated 18° open around their hinge edge, with 3 hinge pieces per side and a center latch |

### Z-offset pattern

`standZ = -RD/2 + mL/2` places the stand's back face against the back wall. This value is passed as `z0` to all build functions. Room geometry is built centered at the origin so the back wall is at `z = -RD/2`.

## Calculations

| Value | Formula |
|---|---|
| Litragem (aquário) | `(C−2g)×(L−2g)×(A−g) / 1000` — g = glass thickness in cm |
| Litragem (paludário) | Same formula using `waterH` instead of `A` |
| Peso da água | litragem × 0.9 kg/L |
| Peso do vidro (aquário) | `(C×L + 2×C×A + 2×L×A) m² × gt_m × 2500 kg/m³` |
| Peso do vidro (paludário) | Same + divider panel area |
| Peso do substrato | `(C−2g)×(L−2g) × min(landH×0.28, 7cm) × 1200 kg/m³` |
| Peso da mesa | `(2×C×L + 2×L×A + C×A + C×L) m² × mdf_m × 750 kg/m³` |

Glass thickness auto-suggestion by tank height: <30 cm → 4 mm, <45 → 6, <60 → 8, <75 → 10, ≥75 → 12.

## UI conventions

- All dimension inputs in **cm**; glass and MDF thickness in **mm**.
- **Segmented controls** (`.seg-ctrl`) are used for the tank type toggle (Aquário / Paludário) and door type (Correr / Dobradiça). Hidden radio inputs, styled via `:checked + span`.
- `#paluSection` is shown/hidden via JS when the tank type changes. It holds the water-area height and door-type inputs.
- The "AUTO" badge on glass thickness hides on manual edit, reappears when height changes.
- Warning banner appears when tank dimensions exceed stand dimensions.
- **Enter** in any number input triggers `window._update()`. Tank/door type radio changes also auto-trigger it.
- The wall color picker updates `wallMat.color` live without rebuilding the scene.
