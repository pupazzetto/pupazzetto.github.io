# Sculpt algorithms: source and integration boundaries

## Sculpt 06b — native variable-connectivity strokes

Read-only upstream remains `8e45dafc0f7906e5238dfffc1a2df742bd25f29d`.
`sculptTopology.ts` adapts `src/mesh/dynamic/Subdivision.js:findSplit`,
`halfEdgeSplit`, neighbor completion / `fillTriangles`, and
`src/editing/tools/SculptBase.js:dynamicTopology` radius/detail thresholds.
Native indexed triangles use bounded conforming shared-edge templates already
used by preparation. Parent-edge rest/mask interpolation preserves stable old
vertex IDs; complete candidates replace the temporary buffer atomically.
The immutable gesture snapshot includes connectivity, masks and normals;
native history, editor identity and `.pupa` v4 remain the sole durable model.

Nonlinear insertion ports upstream's exact raw-normal sum, normalized angle,
signed `0.12 * angle * edgeLength` offset, and separate averaged raw face-cross
normals (`src/mesh/Mesh.js:updateVerticesNormal`). The tangent-neighbor step
adapts `src/editing/tools/Smooth.js:smoothTangent` / `SculptBase.laplacianSmooth`.
Native safety adaptations: planar edges stay linear, edges sharper than 30
degrees pin their vertices, full protection pins geometry, relaxation is
restricted to front-facing contact neighborhoods, and orientation failure
falls back to the linear batch. Saved Float32/Manifold/BVH checks still reject
the whole gesture on failure. This is guarded quality adaptation, not exact
unrestricted SculptGL topology parity; no minimum-angle/printability claim.

The seven compatible tools match the upstream calls: Brush except locked
Brush, Inflate, Flatten, Pinch, Crease, Drag and Twist. Smooth, Move and Mask
do not refine. Locked non-Brush replacement rebuilds from the gesture snapshot;
Continuous uses the shared bounded clock and latest actual pressure. Symmetric
planning uses valid contact neighborhoods before merged deformation; no mesh
clone, second renderer/history or persistent working topology is introduced.
The first refined Alpha frame is reconstructed from the new hit normal.
Twist retains a separate frozen angular reference: at a topology boundary it
inverts the angle already applied to the refined positions before resuming
rotation. The validator keeps independent linear parent-lineage references.
No angular travel triggers no refinement; a saved no-op restores the entire
original workspace rather than leaving a quality-only preview behind.

Native extension: Alpha density counts 128-level crossings in rows/columns and
targets three edge samples per crossing, scaled by the existing detail factor;
uniform alpha retains the upstream radius-only target. This is signal-aware
sampling, not an upstream Alpha-frequency feature or a universal accuracy
guarantee. Excess demand refuses the complete stroke under unchanged caps.
Connected halo/edge-incidence caches reduce measured repeated planning costs;
actual distance/front tests remain, and topology/component/radius changes
invalidate the appropriate cache. Tests compare caching with fresh planning.

Defaults: per-object activation OFF, shared subdivision 75%, guarded nonlinear
placement (Linear OFF). Settings are browser preferences keyed by native ID;
projects contain the actual edited geometry/masks/alpha. Same-ID reopen in the
same browser retains the mode; new IDs/other browsers default OFF. No project
schema, license or dependency was changed. Existing complete SculptGL MIT
copyright/notice and Pupazzetto AGPL-3.0-only obligations remain intact.
Decimation/collapse/flip and global Remesh are not exposed in this checkpoint.
The internal CAD-only Remesh attempt uses the already bundled Manifold
`levelSet` API (local `node_modules/manifold-3d/manifold.d.ts`, constructor
documentation near line 632), native ray queries and existing mesh BVH
distance queries. It does not copy SculptGL's extraction tables or renderer,
and adds no dependency or license. Its counterexample passes Manifold while
fusing disconnected components; other candidates fail saved Float32 or cavity
checks. There is no production Remesh adapter or UI. See the
[completion checkpoint](SCULPT_06_COMPLETION_CHECKPOINT.md) and raw evidence.

## Sculpt 06 PARTIAL — linear subdivision only

Inspected read-only upstream revision
`8e45dafc0f7906e5238dfffc1a2df742bd25f29d`:

- `src/editing/Subdivision.js`: `Subdivision.LINEAR`,
  `OddVertexComputer.computeTriangleEdgeVertex`, linear even-vertex handling,
  triangle face templates and `fullSubdivision`. Native
  `sculptSubdivision.ts` uses the linear shared-edge midpoint/four-triangle
  rule, also already present in Pupazzetto's conforming preparation. Upstream
  normally defaults LINEAR to false; this explicit native operation deliberately
  selects linear behavior to preserve CAD sharp edges. No Loop smoothing,
  quad support, SculptGL mesh state or multiresolution UI was copied.
- `src/editing/Remesh.js`: `prepareMeshes`, `createMesh`, `alignMeshBound`,
  voxel-grid allocation and `remesh`; `src/editing/HoleFilling.js`,
  `src/editing/SurfaceNets.js`, `src/editing/MarchingCubes.js`,
  `src/mesh/meshStatic/MeshStatic.js` and `src/editing/tools/Smooth.js`
  were traced as dependencies. This renderer-coupled, hole-filling path was
  audited, **not ported or exposed**. A bounded native adapter and its
  cavity/topology regression gates remain unfinished. No claim is made that
  raw upstream voxel output is safe native output.

Native adaptations add pre-allocation prediction against unchanged caps,
cancellable chunk yields, surface-aware mask transfer, native local Float32
conversion, orientation/Manifold/BVH checks and exact count/component/Euler
checks before one native history transaction. No separate scene, renderer,
history, storage format or dependency is introduced. Existing MIT copyright
and full notice remain at `apps/web/src/lib/sculptgl/LICENSE`; Pupazzetto
remains AGPL-3.0-only. See [partial checkpoint](SCULPT_06_PARTIAL_CHECKPOINT.md)
for measured scope and the precise uncompleted Remesh gate.

## Sculpt 05 — native surface masks

Upstream remains the verified read-only
`8e45dafc0f7906e5238dfffc1a2df742bd25f29d`. Adapted
`src/editing/tools/Masking.js:paint/clear/invert`, inherited
`Paint.js:stroke` pressure/alpha handling, `SculptBase.js:areaNormal/areaCenter`
mask weighting, and the existing nine tools' material-mask multipliers.
Hardness stays at upstream Masking's 0.25 (falloff `(1-distance)^1.5`).
Native storage represents blocked protection, 0..255, opposite upstream's
allowed material component. Consequently the UI's explicit Erase mask option
reverses the painting sign. Masking itself is not attenuated by its previous
protection, so protected vertices can be erased. No color paint, material editor,
mask extraction, blur/sharpen or topology tool was transplanted.

`sculptMask.ts` is the native attribute/persistence adapter. Welding and bounded
static refinement remain the existing geometry preparation. Mask values are
surface-reprojected with BVH nearest triangles and barycentric interpolation;
the 0.0002 mm reprojection tolerance refuses incompatible topology rather than
mapping through empty space. Mirrored face order, transforms and duplicate
positions are accounted for. Fully protected uniform faces decode to exact 1,
so there is no floating residual displacement. Geometric tools multiply their
actual upstream falloff/strength/rotation term; normals/centers use the allowed
weights. Primary and reflected painting merge from the same pre-stamp mask.

Persistent attributes are bound to saved local triangle corners. Byte
quantization is an explicit 1/255 native-storage adaptation. An optimal choice
of raw bytes or runs (uint32 count + byte value) is base64-encoded in one
immutable per-object resource; it is content-deduplicated in `.pupa` history.
Decoded cache retains at most four masks / 720,000 bytes at the existing
60,000-triangle cap. Unchanged native mesh resources are reused where their
ordered saved coordinates match; current masks are copied into welded buffers,
not maintained in a second scene or object store.

Mask painting, erasing, inversion and clearing reuse the same validated native
finish/commit lifecycle. First successful masking freezes a semantic object's
evaluated mesh without displacing its surface; Undo restores semantic data.
Mask visualization is vertex color on the existing temporary preview material,
not persistent object color. Visibility is a browser preference with no Undo.
Mask supports genuine Alpha, Lock Position, Symmetry, Continuous and both
Tablet factors, as upstream's Paint/Masking paths do.

Masks survive native transforms by retaining the editable local frame.
Clipboard, duplication and structural group children retain the resource.
Unacknowledged mesh replacement/loss is refused centrally; Chamfer/Fillet
require clearing first. Native Boolean consumption requires explicit localized
confirmation to remove masks, and native Undo restores both inputs and masks.
There is no pretend index transfer across topology changes.

This is an additive current v4 resource extension; baseline Sculpt 03/04 v4
inputs still load, with no destructive schema migration. Complete SculptGL MIT
copyright remains in `sculptgl/LICENSE` and `THIRD_PARTY_NOTICES.md`; the app
remains AGPL-3.0-only. No upstream renderer/history/storage/UI was copied.

## Sculpt 04 — native alpha and locked placement

Verified read-only upstream remains `8e45dafc0f7906e5238dfffc1a2df742bd25f29d`.
Adapted `src/math3d/Picking.js` (`addAlpha`, `getAlpha`, `updateAlpha`,
`initAlpha`), `src/Scene.js:onLoadAlphaImage`,
`src/editing/tools/SculptBase.js:updateSculptLock/updateContinuous`,
all nine tools' `getAlpha` displacement/rotation factors, and
`src/gui/GuiSculptingTools.js:addCtrlAlpha`. SculptGL copyright (c) 2019
Stéphane GINIER, MIT, remains complete in `sculptgl/LICENSE` and
`THIRD_PARTY_NOTICES.md`; Pupazzetto stays AGPL-3.0-only.

The port keeps aspect-ratio compensation, nearest monochrome sampling,
radius/√2 square half-side, tangent-travel orientation and reflected texture
handedness. Native alpha frames use world-mm positions plus object-local up,
rather than upstream's lookAt matrix and screen-pixel brush radius. A missing
alpha is exactly unity. Smooth multiplies its uniform relaxation; Crease
modifies its upstream falloff before the fifth-power ridge term; Move/Twist
freeze influence at contact, while Drag updates its moving influence.

Lock Position is available on the six stamp tools, as upstream exposes it;
Drag/Move/Twist have no lock checkbox. The initial real surface frame remains
anchored; pointer rays intersect its tangent plane to derive physical size and
orientation. Non-Continuous motion restores the one stroke snapshot before
replacing the imprint, rather than repeatedly building a moving trail.
Continuous builds the same anchored imprint with the existing bounded clock.
The initial eye direction is retained for front filtering. Zero drag is a
no-op, and cancellation restores the source. This removes upstream's tiny
screen-offset re-pick workaround and remains stable under camera/zoom changes.

No upstream raster assets were copied. The bundled Square is an explicitly
generated uniform signal within Picking's square footprint. Custom PNGs use
upstream mean RGB luminance, multiplied by decoded opacity (an intentional
transparent-PNG adaptation); white acts, black/transparent pixels do not.
Inputs are bounded to 2 MiB / 2048 pixels per side before browser decode, then
reduced to at most 256 pixels per side. Malformed PNGs retain the prior texture.
No external URL, image CDN or browser plugin is involved.

The last applied immutable texture is a per-object optional `sculptAlpha`
resource, content-hashed/deduplicated in `.pupa` history and cached on restore.
Geometry is fully baked and has no runtime texture dependency. UI preferences
keep only the latest custom texture, choice and Lock state in browser storage;
applied project resources remain selectable on another browser without that
storage. Existing Sculpt 03 v4 projects continue to load. The additive v4
resource extension is not a promise that an older Sculpt 03 reader understands
new alpha assets; older readers refuse unknown assets without replacing state.

## Sculpt 03 combined interface and verification

The existing Sculpt common-controls area now exposes real Symmetry for all
nine tools, and Continuous only for the six compatible stamp tools. The
existing Settings gear owns the two global tablet factor sliders. No new
scene, history store, project schema, source asset, backend or dependency was
introduced. Pupazzetto remains AGPL-3.0-only; the complete upstream MIT notice
and copyright remain in `apps/web/src/lib/sculptgl/LICENSE` and
`THIRD_PARTY_NOTICES.md`.

The original primary cursor stays a physical-radius projection with a 4 CSS
pixel center dot. An optional secondary marker uses the same sampled radius
and a genuinely intersected reflected surface, is visually subdued, and is
omitted if off-screen, occluded or coincident with the primary. Both are
input-transparent. Pointer capture, cancellation, visibility loss and workshop
switches share the original gesture rollback rather than committing timed
actions independently. See [the checkpoint](SCULPT_03_CHECKPOINT.md) for the
complete compatibility matrix, measured limits and acceptance evidence.

## Sculpt 03 Stage C — actual tablet factors

`src/gui/GuiTablet.js` uses **two sliders**, not checkboxes: radiusFactor and
intensityFactor, each 0..1 in 0.01 steps. `src/misc/Tablet.js` defaults them to
0.75 and 0, and both multipliers are exactly `1 + factor * (pressure*2 - 1)`.
The original names are Pressure radius/intensity; Pupazzetto retains the
requested Tablet Radius / Tablet Intensity concepts and IT descriptive labels.
The existing Settings gear contains one compact Tablet section. Factor zero
disables that pressure effect; no custom curve or plugin was introduced.

Radius is applied through `Picking.computeWorldRadius2`/radius update paths:
all six stamp tools and Drag use current sampled pressure; Move/Twist freeze
their picked radius at gesture start. Intensity pressure is used by the six
stamp tools' `stroke` methods. Upstream Move uses its own intensity directly,
and Drag/Twist have no pressure-intensity term. This precise applicability is
retained. Brush Clay/Accumulate and both reflected halves share the same sample.

`tabletPressure.ts` reads modern Pointer Events and genuine coalesced samples
explicitly (DOM properties are non-enumerable). Contact pen values are finite,
clamped 0..1, with unavailable/malformed input neutral at 0.5. Mouse/finger and
pen hover are always neutral. Genuine contact pressure zero remains zero,
including zero effective radius at factor one; kernels safely do nothing and
the dot remains precise. No pressure is invented on timed actions. Settings
factor snapshots are fixed per gesture, while held pressure is the latest
sample. Preferences persist in `pupazzetto.tablet.pressure` localStorage using
the existing browser-local settings pattern, independent of project/history,
autosave dirtiness and `.pupa` v4. Default factors preserve Sculpt 02 behavior.

Unit tests cover the four independent factor combinations, malformed/zero
pressure, non-enumerable coalesced fields, mouse/finger neutrality and gesture
applicability. Chrome tests verify actual live radius during pen motion, native
geometry changes, zero contact no-op, keyboard focus, both languages, reload
and unchanged project states/history/assets while editing preferences.

## Sculpt 03 Stage B — Continuous

Sources: `editing/SculptManager.js` (`canBeContinuous`, `start`, `update`,
`end`) and `SculptBase.updateContinuous`. Upstream runs `makeStroke` every
16.6 ms and bypasses movement-triggered sculpting while enabled. It supports
Brush, Smooth, Inflate, Flatten, Pinch and Crease, including Brush Clay and
Accumulate, but excludes Drag, Move and Twist (also LocalScale/Transform).
Pupazzetto preserves that distinction; Continuous is not Accumulate or path
interpolation. Default remains OFF.

`sculptContinuous.ts` uses elapsed time at a canonical 60 stamps/second in the
existing preview animation loop. Movement only updates the current contact,
so there is no second move-triggered stamp. Each frame performs at most four
steps; stalls drop excess debt. The existing 512-stamp stroke budget applies
to timed actions, including the shared mirrored effect. Only release performs
native validation/one commit. Release, cancellation, visibility loss, blur,
page hide, exit/unmount, lost capture and second-finger interruption stop the
clock and use the existing rollback policy. Leaving the actual viewport during
a Continuous stroke also cancels it. Timers never validate or commit separately.

## Sculpt 03 Stage A — symmetry

Upstream remains `8e45dafc0f7906e5238dfffc1a2df742bd25f29d` (clean/read-only).
Sources: `math3d/Picking.js` (`intersectionMouseMesh`, `intersectionRayMesh`),
`Geometry.mirrorPoint`, `SculptBase.makeStroke`, `Mesh.getSymmetryOrigin`,
`TransformData._symmetryNormal`, and the symmetric paths in Drag/Move/Twist.
Upstream's default plane normal is local `[1,0,0]`; symmetry is available for
all nine delivered tools. Pupazzetto defaults it OFF to preserve Sculpt 02.

`sculptSymmetry.ts` derives the local X=0 plane from the existing object's
frame (saved origin, rotation and mirrors), not its changing world bounds.
Nonuniform dimensions are already present in evaluated world-mm positions;
the plane normal uses inverse-transpose frame conversion. Baked meshes use
their saved `meshLocalFrame` origin. New asymmetric edits never recenter it.
Both reflected rays really intersect the current welded surface. No hit means
no opposite influence. Reflected Move/Drag rays transform travel; Twist swaps
angular handedness as upstream does. Each side has gesture state, not another
object, scene, mesh store or history transaction.

Native adaptation: both influence fields evaluate from the same pre-stamp
positions/normals. A bounded, reusable per-stroke scratch buffer merges them
with normalized falloff weights. Overlap fades continuously, never adds two
full-strength stamps, and the exact seam matches a single stamp. Normals update
once after the merged effect. Symmetry OFF bypasses merging. Existing native
commit limits, manifold/orientation/intersection checks remain unchanged.

## Sculpt 02 Stage C

The selector exposes the nine requested tools; conditional controls correspond
to the original kernels. Drag and Twist have no intensity/negative checkbox;
Move exposes intensity but not its optional upstream along-normal variant.
Brush alone exposes real Clay and Accumulate. All approved IT labels and EN
translations are retained. Existing shared workshop columns/accordions and
the absence of an Assemble Properties accordion in Sculpt are preserved.

Inventory caveat: the upstream folder also contains `LocalScale.js`, in
addition to `Paint.js`, `Masking.js` and `Transform.js`. LocalScale is a distinct
local scaling tool, absent from the nine explicitly requested tools. It is
intentionally not exposed or substituted. The requested nine are implemented;
this is not a claim that every upstream editing class has been integrated.

`sculptCursor.ts` projects a physical circle in the hit tangent plane using
the existing native camera and CSS viewport rectangle. SVG strokes and a
4 CSS pixel center dot use `pointer-events: none`; `cursor: none` applies only
to the actual interaction host/canvas with a valid custom reference. A scoped
default cursor suppresses the old hand when no reference is valid. Pointer
pressure uses the same upstream 0.75 radius factor as the active kernel; Move
and Twist retain their frozen gesture radius. Their reference is the projected
Move contact or fixed Twist pivot. Touch does not require hover. Pen/touch
release, cancellation, leave and workshop exit remove the custom reference.
Mouse hover is reprojected after camera/viewport changes, without a second
camera/renderer or new scene object. This replaces only the old cursor mesh;
the Sculpt 01 temporary draw buffer and native object/history model remain.

Profiling identified per-triangle temporary vectors in picking and normal
updates. Scalar arithmetic removes those allocations while keeping the exact
original ray boundary tolerance, arithmetic, normal weighting and all mesh
budgets/checks. `sculptCursor.test.ts` checks equivalence to the original paths.
Orientation checks also use the same scalar cross/dot arithmetic and unchanged
`1e-12` collapse threshold; saved-triangle validation no longer constructs
unused normals/adjacency. No test or geometric guard was removed. After
synchronous native validation, the controller yields once before commit so
queued Escape, workshop exit or source changes can cancel that transaction.
Cursor picking/projection is invalidated by pointer, buffer, camera or viewport
changes, rather than scanning every idle frame. `tests/perf/sculpt.perf.ts`
records reproducible before/after measurements for the same 24,320-triangle
indexed sphere. Reports describe local Node measurements, not tablet latency.

## Sculpt 02 Stage A

Current base: `64f7073` after the complete Pupazzetto rebrand and shared
collapsible workshop UI. Upstream was rechecked at the exact revision below,
with a clean read-only working tree. `sculptgl/tools.ts` additionally adapts
`src/editing/tools/{Smooth,Inflate,Flatten,Pinch,Crease}.js` and
`SculptBase.{areaNormal,areaCenter,laplacianSmooth}`. Smooth retains simultaneous
uniform Laplacian averaging (not an invented radial falloff); Inflate uses
per-vertex normals; Flatten uses the front-neighborhood mean plane and signed
one-sided projection; Pinch uses 0.05 attraction; Crease combines 0.07 pinch
with fifth-power falloff normal displacement. All share the real native stroke
and unchanged persisted-mesh validation. Mask/alpha remain one, dynamic
topology remains off, and the Sculpt 01 front culling guard is retained.
Input is welded through the native converter before adjacency construction;
open boundaries are refused, so the closed-shell Laplacian path applies.
New tools are staged in geometry before their controls are exposed.

## Sculpt 02 Stage B

`sculptgl/gestures.ts` adapts `src/editing/tools/{Drag,Move,Twist}.js`, plus
`Geometry.vertexOnLine` and `Geometry.signedAngle2d`. Drag uses successive
closest-point projections of its moving contact onto camera rays and upstream
15% radius spacing. Move freezes the initial connected patch and falloff and
recomputes displacement from the gesture snapshot, with upstream intensity.
Twist fixes the eye axis and initial contact, retains the upstream 30 CSS pixel
dead zone, and applies weighted signed angular travel with Rodrigues rotation
(equivalent to upstream quaternion axis-angle rotation). Re-evaluating from
the frozen snapshot avoids cumulative coordinate drift. Symmetry, Move's
optional along-normal mode, masking and alpha are omitted; they have no UI.
The connected/front patch safety adaptation also applies to gesture tools.

Brush Clay uses upstream `Brush.stroke`'s mean normal/center, signed radius ×
0.1 plane offset and `Flatten.flatten` one-sided projection. Accumulate selects
live positions instead of the stroke proxy for Brush distance/falloff, exactly
as upstream `Brush.brush`. Both default off to retain Sculpt 01 behavior.
Neither option changes mesh preparation or the native commit/validation gate.

The read-only sibling `../SculptGL-Upstream` supplied the original SculptGL
source at **`8e45dafc0f7906e5238dfffc1a2df742bd25f29d`**. Its MIT license,
Copyright (c) 2019 Stéphane GINIER, is retained verbatim in
[`apps/web/src/lib/sculptgl/LICENSE`](../apps/web/src/lib/sculptgl/LICENSE).
The fork as a whole remains AGPL-3.0-only, with its SketchForge notices intact.

## Adapted upstream code

The focused TypeScript port is
[`sculptgl/brush.ts`](../apps/web/src/lib/sculptgl/brush.ts). Source paths below
are relative to the recorded upstream commit:

| Original source | Adapted behavior |
|---|---|
| `src/editing/tools/Brush.js`: `stroke`, `brush` | Original non-Clay Brush displacement: intensity × radius × 0.1, signed normal displacement, polynomial falloff `3d⁴ − 4d³ + 1`, stroke proxy positions |
| `src/editing/tools/SculptBase.js`: `sculptStroke`, `makeStroke`, `getFrontVertices` | 15% radius screen spacing, interpolated stamps with a new surface pick at each, front vertex filtering |
| `src/math3d/Picking.js`: `intersectionRayMesh`, `pickVerticesInSphereTopological`, `computePickedNormal`, `polyLerp` | Nearest triangle picking, connected sphere neighborhood traversal, inverse-distance interpolation of vertex normals |
| `src/math3d/Geometry.js`: `intersectionRayTriangleEdges` | Double-sided Möller–Trumbore ray test and upstream `1e-15` boundary tolerance |
| `src/misc/Tablet.js`: `getPressureRadius`, `getPressureIntensity` | Default radius pressure factor 0.75; default intensity pressure factor 0 |

Scalar vector arithmetic replaces upstream gl-matrix calls. Native evaluated
triangles have stride three, rather than SculptGL's triangle/quad stride four.
Native camera rays and edit coordinates are world-space Y-up millimeters;
physical brush radius is projected through that same camera for stroke spacing.
An exact vertex hit uses the limiting vertex normal, avoiding upstream's
reciprocal-distance singularity. Mouse/touch pressure is neutral 0.5. Sculpt 03
uses actual finite pen contact pressure, including zero, as described above.

For the original Sculpt 01 adapter, Clay, Accumulate and Continuous were off; masks and texture
alpha are unity. Proxy positions are frozen at stroke start. Front vertex
culling is fixed on to limit displacement of back surfaces of CAD shells.
There is no stationary click dab. These are explicit fixed adapter choices,
not additional user controls at that checkpoint. Sculpt 02 adds genuine Clay
and Accumulate as described above; Clay is localized as **Modalità argilla**.

The bounded native buffer replaces SculptGL's Mesh/Octree/state interfaces.
Picking scans the bounded triangles; adjacency is built from welded indices.
No upstream renderer, scene, camera, UI, state stack, bootstrap, assets,
package manifest or module dependency has been copied.

## Native preparation, validation and persistence

`sculptMesh.ts` welds the evaluated mesh using the existing Manifold converter
and its unchanged 0.0001 tolerance. Static conforming shared-edge midpoint
subdivision targets edges ≤ `clamp(radius / 2, 0.25, 2)` mm, with at most 18
passes, 60,000 triangles and 32,000 vertices. Preparation yields between passes
and aborts stale selection/project/radius work. There is no smoothing, voxel
remesh, dynamic topology or persistent conversion on entry or hover.

`SculptStroke` owns only a temporary gesture buffer. Stamps are bounded to 64
per pointer segment and 512 per stroke. Release checks finite nonzero bounds,
positive-volume closed oriented Manifold status, triangle orientation/collapse,
and existing BVH triangle intersections between non-neighbor triangles. The
intersection query has a 1.5 million candidate budget; exhaustion refuses the
stroke. Additional separating axes prove disjointness for near-coplanar rotated
Float32 triangles before the existing intersection predicate. Shared-vertex
neighbors are excluded from this guard. These checks are conservative editing
guards, not a complete slicer/printability certificate. Validation may briefly
block the main thread on larger buffers; complexity budgets bound the work.

The exact Float32 local triangle representation intended for saving is checked
again through the native converter and BVH. Rejection, Escape, pointercancel,
workshop exit and exact no-op preserve the committed source and native history.
The first valid stroke creates an independent native `kind: "mesh"`,
`sourceFormat: "json"`, `meshLocalFrame: true`. It retains ID, name, color,
placement, rotation, mirrors and dimension references. World coordinates are
inverse-transformed into the original object frame; dimension scaling is
already present in evaluated world vertices and is not applied twice. Source
asset IDs, base parameters, construction children, CAD operations and taper
parameters are consumed only on successful commit.

The editor makes one native history transaction per successful stroke. First
Undo restores the original semantic object. No second history system or
confirmation geometry operation exists. At the Sculpt 01 checkpoint this used the existing derived mesh resources and
`.pupa` v3 history. The complete identity rebrand now uses `PUPMSH1\0` mesh
resources and `.pupa` v4 history; clipboard v2, the new Pupazzetto IndexedDB
namespace and native Booleans retain the same evaluated geometry semantics.

## License/dependency verification

The upstream manifest lists gl-matrix, yagui, hammerjs, file-saver, http-server
and raw-loader, plus its build/desktop development dependencies. None is
imported or newly installed by this integration; there are therefore no new
SculptGL transitive packages to redistribute or audit. The adapted source uses
TypeScript scalar operations and the repo's existing React/Three integration.
Locally checked existing runtime license notices: Three (MIT),
three-mesh-bvh (MIT, Garrett Johnson), manifold-3d (Apache-2.0). Their existing
packages/notices remain. No new dependency was added by the integration or identity rebrand.

## Validation and known input limits

`tests/unit/sculpt.test.ts` exercises the actual port, seam refinement, budgets,
transformed world/local coordinates, both signs, cancellation, invalid meshes,
native history and persistence, bases and baked Boolean operands.
`scripts/sculpt-browser-checks.mjs` drives the actual native surface via Chrome
mouse/pen/touch input, without a test-only sculpt API, as part of
`npm run test:browser`.

Brush claims a primary gesture only after a real selected-surface ray hit.
Modified/middle/right input and gestures starting in empty space continue
through native navigation. A second finger cancels an active brush stroke;
lift and restart in empty space for camera pinch. Native two-finger navigation
starting in empty space remains available. Physical pen/touch hardware and
slicer behavior have not been verified.
