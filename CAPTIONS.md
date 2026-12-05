# Jet ventilation figures — captions and settings

> **Read this first: these figures come from TWO DIFFERENT TURBULENCE MODELS.**
> Filenames are prefixed `LES_` or `URANS_` accordingly. The distinction is not
> cosmetic — it changes what the picture is showing and what may be concluded
> from it.

## Folder layout (reorganised 2026-10-01)

Each case's pictures are in a folder named after its filename prefix; the
filenames themselves are unchanged, so a file copied out of its folder still
says which case it is. The captions below refer to files by name only.

| Folder | Run (case / fleet job) | Model | Captioned under |
|---|---|---|---|
| `LES_centred-4bar/` | `jetVent-3D-LES-4bar` - centred jet | WALE LES | "LES - centred", "Animations", "Time-resolved vorticity", "Wide view", "Shock cells" |
| `LES_offcentre-4bar/` | `ocjLES` - jet 1 mm from the lower bore wall | WALE LES | "Off-centre LES", "Wide entrainment views" |
| `LES_offcentre-4bar-extended/` | `ocjLESext` - off-centre, domain to 190 mm | WALE LES | "Off-centre LES, extended domain" |
| `LES_centred-4bar-stenosis4x1/` | `cjLESsten1` - centred, 4 mm x 1 mm stenosis | WALE LES | "Centred LES with a downstream stenosis", "Stenosis case: vorticity" |
| `URANS_centred-4bar/` | `Center-jet` - centred jet | kOmegaSST URANS | "URANS - centred", "Animations" |
| `URANS_offcentre-4bar/` | `Off-center-jet` - off-centre jet | kOmegaSST URANS | "URANS - off-centre", "Animations" |
| `RANS_tidal-stenosis4x1/` | `tidalCal`, `tidalLung`, `tidalLungAnim`, `tidalPassive`, `tidalPassiveAnim` - tidal breathing (no jet) through the 4 mm x 1 mm stenosis | incompressible kOmegaSST URANS, axisymmetric | "Tidal breathing through the stenosis", "... passive expiration and work of breathing" |
| `LES_trachea-biro-4bar/` | `trachLES` - Biro catheter jet in an adult trachea and main bronchi | WALE LES | "Trachea and bronchi: Biro jet LES" |
| `LES_trachea-biro-4bar-PEEP10/` | `trachLESpeep` - the same airway, catheter withdrawn to 60 mm, jet ramped on against +10 cmH2O auto-PEEP (partial, 0-3.3 ms) | WALE LES | "Trachea and bronchi: jet starting against auto-PEEP" |
| `LES_trachea-biro-4bar-PEEP10_0-5.4ms/` | `trachLESpeep`, the same run's animations extended to 0-5.44 ms (partial) | WALE LES | "... auto-PEEP: 0-5.4 ms" |
| `LES_trachea-biro-4bar-PEEP10_0-9.85ms/` | `trachLESpeep`, the same run's animations extended to 0-9.85 ms (partial) | WALE LES | "... auto-PEEP: 0-9.85 ms" |
| `LES_trachea-biro-4bar-PEEP10_0-15ms/` | `trachLESpeep`, the **complete** run, 0-15 ms | WALE LES | "... auto-PEEP: complete run, 0-15 ms" |
| `RANS_venturi40-valve-10Lmin-O2/` | `Venturi-40-RANS/room` (p620) - 40 % Venturi mask valve, 10 L/min O2, standing in still room air | incompressible kOmegaSST RANS, axisymmetric, O2 as a passive scalar | "Venturi 40 % oxygen valve in room air" |
| `RANS_venturi40-hudson-mask-tidal400x12/` | `Venturi-40-RANS/mask` (p620) - the same valve on a Hudson-style mask over a face, tidal breathing 400 mL x 12/min | incompressible kOmegaSST URANS, 3-D, O2 and CO2 as passive scalars | "Venturi 40 % valve on a Hudson-style mask, tidal breathing" |
| `LAM_spinal-glass-spine-bupivacaine-3mL/` | `Spinal-baricity` / `spinalGlass` (p620) - NOT jet ventilation: 3 mL hyperbaric or plain bupivacaine in an idealised CSF-filled dural sac, with posture changes | laminar, two miscible liquids (`spinalMixingFoam`), 3-D | "Spinal anaesthesia: glass-spine model of bupivacaine spread" |
| `LAM_spinal-glass-spine-level-wall-bupivacaine-3mL/` | `Spinal-baricity` / `spinalGlassLevel` (p620) - NOT jet ventilation: the glass-spine runs repeated on a sac of constant width, which removes the sacral drainage artefact; use these in place of the folder above | laminar, two miscible liquids (`spinalMixingFoam`), 3-D | "Spinal anaesthesia: glass-spine model, level-wall sac" |

New cases get a folder of their own on the same pattern (e.g. the closed-end
centred LES `cejLES`, and further stenosis lengths as
`LES_centred-4bar-stenosis4x<L>/`).

## The three runs

| Run | Geometry | Turbulence model | Cells | Cost |
|---|---|---|---|---|
| `jetVent-3D-LES-4bar` | centred jet | **WALE LES** | 8,309,760 | 48.1 h, 12 cores (M4 Max) |
| `Center-jet` | centred jet | **kOmegaSST URANS** | 998,640 | 16.2 h, 12 cores (Ryzen 9 7900) |
| `Off-center-jet` | jet 1 mm from lower bore wall | **kOmegaSST URANS** | 998,640 | 17.3 h, 12 cores (Ryzen 9 7900) |

All three: 4 bar choked nozzle (r = 0.5 mm, 314.6 m/s, 211.3 kPa), 12 mm bore,
`rhoCentralFoam`, full 360° mesh, run to 2 ms.

## What the model difference means for these pictures

**LES resolves the turbulent eddies.** The instantaneous field genuinely
contains the shear-layer roll-up, vortex pairing and breakdown. This is why
the vorticity figure exists at all, and why the LES costs 8× more cells and
3× more core-hours than the URANS.

**URANS models the turbulence.** Its "instantaneous" field is far smoother
than reality — the eddies are represented by a turbulent viscosity, not
resolved. A vorticity plot of the URANS field would show the mean shear
layers, **not** the eddy structure, and presenting one beside the LES
vorticity figure would invite a false comparison.

So:

- **Mean quantities** (recirculation position, entrainment, backflow extent)
  are meaningful from both, and are what the URANS runs are for.
- **Eddy structure, vortex dynamics, anything instantaneous** is meaningful
  only from the LES.
- URANS also tends to under-predict jet spreading and to damp large-scale
  unsteadiness, so it may miss intermittent behaviour — for example a jet
  that flaps onto a wall now and then.

## Which comparisons are valid

- **`Off-center-jet` vs `Center-jet`** — *controlled*. Identical mesh counts,
  identical model, identical schemes and `controlDict`; only the jet position
  differs. **This is the pair to use for the effect of moving the jet.**
- **`Center-jet` vs `jetVent-3D-LES-4bar`** — same geometry, different model
  *and* mesh. Use to discuss modelling fidelity, not geometry.
- **`Off-center-jet` vs `jetVent-3D-LES-4bar`** — **confounded.** Geometry,
  turbulence model and mesh resolution all differ at once. Do not present
  these as a like-for-like comparison.

## Colour scales

Every map is **diverging and centred on zero**. A magnitude scale cannot
distinguish forward from reverse flow, nor clockwise from anticlockwise
rotation, and both matter here. Where a scale saturates that is deliberate:
the jet core is 560–590 m/s, so scaling to it would flatten everything else
to one colour.

---

# LES — centred 4 bar jet (`jetVent-3D-LES-4bar`)

WALE LES, 8.31 M cells. Figures at t = 1.976 ms (the final write).

**`LES_centred-4bar_backflow_1.976ms.png`**
Mean axial velocity, averaged 0.6–1.976 ms. Scale ±30 m/s, blue = reversed,
with in-plane mean streamlines. A symmetric pair of counter-rotating
recirculation cells sits above and below the jet, centred near x ≈ 30 mm.
Peak reverse flow −29.4 m/s. This is the entrainment mechanism: ambient air
drawn back along the bore wall toward the nozzle.

**`LES_centred-4bar_vorticity_1.976ms.png`**
**Instantaneous** out-of-plane vorticity, scale ±6e4 1/s (true range ±5e6),
blue and red are opposite senses of rotation. Kelvin–Helmholtz roll-up of the
nozzle shear layer (x ≈ 0–15 mm), vortex pairing and breakdown to turbulence
(x ≈ 15–30 mm), then large-scale eddies filling the bore.
**This figure is only possible because the run is LES** — a URANS field has no
resolved eddies to show.

**Measured entrainment ratio: 4.3 : 1** (delivered down the bore / jet), i.e.
about 3.3 parts entrained air per part jet. Jet 7.42e-4 kg/s (~37 L/min),
delivered 3.21e-3 kg/s (~160 L/min). Computed from mean(rho)·mean(U), which
drops the ⟨ρ′U′⟩ correlation, so ±4%. The jet inlet integrates to within 0.3%
of choked-nozzle theory, which validates the flux integration.

---

# URANS — off-centre 4 bar jet (`Off-center-jet`)

kOmegaSST URANS, 998,640 cells. Jet tube outer surface 1 mm from the lower
bore wall; 10 mm clearance on the far side. Figures at t = 2 ms.

**`URANS_offcentre-4bar_meanspeed_2ms.png`**
Mean speed, 0–250 m/s. The jet holds its own height rather than bending onto
the wall — **it does not attach**. Its lower shear layer scrubs the wall from
about x = 5 mm, giving ~100 m/s there while the far side stalls and reverses.

**`URANS_offcentre-4bar_recirculation_streamlines_2ms.png`**
**`URANS_offcentre-4bar_recirculation_arrows_2ms.png`**
Signed axial velocity, ±30 m/s, blue = reversed; streamlines and fixed-length
arrows respectively. **One** large recirculation cell fills the *upper* bore,
focus near x ≈ 34 mm — contrast with the symmetric pair in the centred case.
Arrows are fixed length deliberately: the reverse flow is ~20 m/s against a
560 m/s jet, and speed-scaled arrows would render it invisible.

**`URANS_offcentre-4bar_recirculation_animation.mp4`** (and `.webp`)
80 frames, t = 0.025 → 2.0 ms at 12 fps, 1600×440, instantaneous field with
streamlines recomputed per frame and a clock. The recirculation forms within a
few tenths of a ms, then grows and migrates downstream — the focus moves from
x ≈ 34 mm at 1.0 ms to x ≈ 45 mm at 2.0 ms, so it is **still developing at
2 ms**, not settled. Being URANS, this shows the modelled mean-flow evolution,
not eddy dynamics.

---

# URANS — centred 4 bar jet (`Center-jet`)

kOmegaSST URANS, 998,640 cells, identical set-up to `Off-center-jet` but with
the jet on the tube axis. Completed 2026-09-22, 16.2 h. This is the CONTROLLED PARTNER for the off-centre case.

**`URANS_centred-4bar_recirculation_streamlines_2ms.png`**
Signed axial velocity, ±30 m/s, blue = reversed, with streamlines. A
SYMMETRIC pair of counter-rotating recirculation cells, one above and one
below the jet — compare directly with the single upper-bore cell in the
off-centre case. Same mesh, model, scale and camera; only the jet moved.

---

## Reproducing

Case set-ups live beside this folder on the share. Figures were made with
ParaView 5.11.2 (`pvbatch`) from a z = 0 cutting plane sampled by OpenFOAM's
`surfaces` function object, with `vorticity` and `Q` computed by function
object beforehand.

---

# Animations (added 2026-09-22)

All three are H.264 MP4, 1600x440, 12 fps, instantaneous fields with in-plane
streamlines recomputed every frame and a clock top-left.

**`URANS_centred-4bar_recirculation_animation.mp4`** — `Center-jet`, 80
frames, 0.025 -> 2.0 ms. The symmetric pair of recirculation cells forms and
settles. **This is the controlled partner to the off-centre animation**: same
mesh count, same model, same colour scale and camera, only the jet position
differs. Play the two side by side.

**`URANS_offcentre-4bar_recirculation_animation.mp4`** — `Off-center-jet`, 80
frames, same settings. One cell, upper bore only, still migrating downstream
at 2 ms.

**`LES_centred-4bar_backflow_animation.mp4`** — `jetVent-3D-LES-4bar`, 83
frames, 0 -> 1.976 ms. Same view and scale as the URANS pair, but the field is
LES, so the resolved turbulence is visible and the picture is far busier than
its URANS counterpart. That contrast is itself informative: the URANS shows a
smooth modelled mean, the LES shows the eddies that actually do the entraining.

**Vorticity was deliberately not animated.** The runs wrote every 25 us while
the eddy turnover is roughly jet diameter / jet velocity = 1 mm / 560 m/s
~ 2 us. Resolved vorticity would therefore change completely between frames
and read as flicker rather than convecting structure. Velocity animates
acceptably because it is dominated by large scales. A properly time-resolved
vorticity animation needs a short re-run writing every ~1 us over ~100 us of
simulated time - about 2 h on the Mac, restarting from the last write.

---

# Time-resolved vorticity animation (added 2026-09-22)

**`LES_centred-4bar_vorticity_timeresolved_animation.mp4`**
**`LES_centred-4bar_vorticity_2.027ms.png`** (a representative still)

100 frames at 15 fps, 1600x440, 6.7 s. Out-of-plane vorticity, same ±6e4 1/s
diverging scale as the 1.976 ms still, so the two are directly comparable.

This comes from a **separate 100 us extension run**, not from the main LES.
The main run wrote every 25 us; the eddy turnover is roughly jet diameter /
jet velocity = 1 mm / 560 m/s ~ 2 us, so at 25 us the structures were entirely
decorrelated between frames and could only ever flicker. The extension
restarted from the last write (1.97564 ms) and sampled every **1 us**, at
which spacing the vortices genuinely convect: structures move ~0.56 mm per
frame, about 12 px in a 1600 px image.

Cost: 2 h 22 min on 12 cores of the M4 Max, ~8,900 time steps.

Method note worth keeping: the solver wrote **no full field data** during the
extension - 100 full writes of this case would have been ~170 GB and the I/O
would have dominated the run. Instead `writeInterval` was set to 1e8 time
steps so field writes never trigger, and a `surfaces` function object sampled
only the z = 0 plane with `vorticity` computed on the fly: 13 MB a frame,
1.3 GB in total. The sampling used `adjustableRunTime`, so the solver nudged
its own time step to land exactly on each 1 us mark - frames evenly spaced in
TIME, not in step count, which is what makes the motion smooth.

The case was restored to its original `controlDict` afterwards and no extra
time directories were left behind.

---

# Wide view: entrainment into the tube mouth (added 2026-09-22)

**`LES_centred-4bar_entrainment_wide_1.976ms.png`**

The centred LES again, but ZOOMED OUT to the whole domain: x = -50 to +90 mm
and out to r = 45 mm of ambient. Every other figure clips to the bore from
x = -4 mm, which puts the tube's own upstream opening at x = -25 mm outside
the frame entirely - so the air being drawn in could not be seen.

Mean speed, 0-20 m/s. The jet is 590 m/s and saturates completely on purpose:
the subject here is the slow entrained flow, not the jet. Black streamlines
are seeded two ways - just inside the tube mouth integrated BACKWARD (showing
where the entrained air comes from) and out in the ambient integrated FORWARD
(showing the induced flow feeding it). Splitting them by direction keeps the
bore clear instead of cluttering it with lines running its whole length.

What it shows: ambient air converging radially on the tube mouth from all
directions in a classic sink-like pattern, accelerating as it enters and is
drawn down the bore by the jet. This is the 4.3:1 entrainment ratio made
visible at its source.

The two white bands are not flow features: the horizontal one on the
centreline is the solid nozzle rod (r < 0.5 mm, upstream of x = 0), and the
pair running downstream are the tube wall itself (6 -> 6.5 mm), which is a
void in the mesh rather than fluid.

A log-scale variant (0.2 - 600 m/s, to show ambient and jet in one frame) was
tried and DISCARDED: over three decades the colour map compresses nearly
everything into flat purple and the jet reduces to a thin line. The linear
0-20 m/s scale is more informative.

---

# Shock cells at the jet tip (added 2026-09-22)

**`LES_centred-4bar_shockcells_density_1.976ms.png`**
**`LES_centred-4bar_shockcells_schlieren_1.976ms.png`**

Close-up of the first 12 mm downstream of the nozzle, centred LES,
instantaneous field. The nozzle is choked AND UNDEREXPANDED - it discharges
at 211 kPa into 101 kPa - so the flow leaves sonic and then relaxes through a
train of expansion fans and oblique shocks: the classic shock-cell or
"Mach diamond" pattern.

**Density view.** rho on 0.4-3.2 kg/m3 (Inferno). Bright bands are the
compressions, dark the expansions. The cyan line is the **Ma = 1 contour**,
bounding the supersonic core the cells sit inside.

**Numerical schlieren.** |grad rho|, greyscale, clipped at 1.2e4 kg/m4 - far
below the 4.6e4 peak, because a shock is nearly a discontinuity in density and
scaling to the maximum would wash everything else out. This is the numerical
analogue of a laboratory schlieren and resolves the barrel shock, the
reflected shocks and the shear-layer roll-up far more sharply than density
does. Rendered with flat shading (Ambient 1, Diffuse 0); with lighting on, the
white end of the map renders as grey and the image looks muddy.

Measured in this close-up, all consistent with an underexpanded jet:

| | |
|---|---|
| density range | 0.50 - 3.01 kg/m3 |
| pressure range | 17.1 - 211 kPa (well below ambient in the expansions) |
| peak Mach | 2.70 |
| shock-cell spacing | ~1.5 mm, matching 1.3*D*sqrt(Me^2-1) for Me ~ 1.56 |

About 5-6 cells are visible before the structure is broken up by the
turbulence, which is what sets the length of the supersonic core.

---

# Off-centre LES: shock cells and entrainment (added 2026-09-24)

`ocjLES` finished 2026-09-24 in 42 h 44 on 12 cores of the M4 Max
(6,864,960 cells, 0.809 s/step). Reached 0.002 s exactly, 81 writes, all
averaged fields present, zero errors, y+ max 14 on the bore wall.

**`LES_offcentre-4bar_shockcells_density_2ms.png`**
**`LES_offcentre-4bar_shockcells_schlieren_2ms.png`**

Same window, scales and method as the centred pair, so they may be shown side
by side. The white band near the bottom is the tube wall (a void in the mesh);
the bore is above it and the ambient below.

| | centred LES | off-centre LES |
|---|---|---|
| density | 0.50-3.01 | 0.51-3.01 kg/m3 |
| pressure | 17.1-211 | 17.9-211 kPa |
| peak Mach | 2.703 | 2.683 |
| peak abs(grad rho) | 4.62e4 | 1.15e5 |
| visible shock cells | 5-6 | 8-9 |

**CAVEAT - do not present the shock-train length as a wall effect.** The two
meshes resolve the jet lip differently. The centred mesh has 55 radial cells
across a uniform 2.5 mm band, ~25 microns at the lip all the way round. The
eccentric mesh spans 0.5 mm on the wall side and 4.5 mm on the far side with
the SAME 32 cells: ~8.5 microns on the wall side but ~77 microns on the far
side. Coarser resolution damps the Kelvin-Helmholtz roll-up, which is exactly
the mechanism that breaks a shock train up - so a longer, more regular train
is what under-resolving that side would produce anyway. Separating wall
confinement from mesh resolution needs a mesh with uniform lip resolution all
round, e.g. an extra intermediate ring so band 1 need not span both extents.

## Entrainment ratio

Mean quantities are not affected by that caveat, so this comparison is clean.

| kg/s | centred LES | off-centre LES |
|---|---|---|
| jet | 7.4233e-4 | 7.4233e-4 |
| delivered down the bore | 3.2071e-3 | 3.1176e-3 |
| entrained | 2.4648e-3 | 2.3753e-3 |
| **ratio (delivered/jet)** | **4.32 : 1** | **4.20 : 1** |

In clinical terms roughly 160 vs 156 L/min delivered, from the same 37 L/min
jet.

The jet inlet integrates to 7.4233e-4 kg/s in BOTH cases, identical to eight
significant figures - the same choked nozzle driven identically, which is a
good check that the two runs are comparable.

**Read this as "entrainment is essentially unchanged", not "reduced by 3%".**
The method (mean(rho)*mean(U), dropping the <rho'U'> correlation) carries
about +/-4%, and the two mass balances close to 2.4% and 3.7% respectively.
A 2.8% difference sits inside that. Moving the jet 1 mm from the wall
reorganises the flow substantially - one recirculation cell instead of a
symmetric pair - without materially changing how much air it delivers.

---

# Wide entrainment views - both LES cases (added 2026-09-24)

Whole domain, x = -50 to +90 mm, out to 45 mm of ambient either side of the
TUBE axis. Mean speed 0-20 m/s (Viridis); the jet is ~590 m/s and saturates
on purpose, because the subject is the slow entrained flow. Streamlines are
seeded twice in OPPOSITE directions - just inside the tube mouth integrated
BACKWARD (where the entrained air came from) and out in the ambient
integrated FORWARD (the induced flow feeding it). Splitting them that way
keeps the bore readable instead of choked with lines running its full length.

**`LES_centred-4bar_entrainment_wide_1.976ms.png`** - still, mean field
**`LES_centred-4bar_entrainment_wide_animation.mp4`** - 83 frames, 0 -> 1.976 ms
**`LES_offcentre-4bar_entrainment_wide_2ms.png`** - still, mean field
**`LES_offcentre-4bar_entrainment_wide_animation.mp4`** - 81 frames, 0 -> 2 ms

All 12 fps, 1500x960. The stills use UMean (clean mean flow); the animations
use instantaneous U, with a clock. **The two animations are directly
comparable** - same window, scale, seeding and frame rate - so play them side
by side.

## What the pair shows

OUTSIDE the tube both are much the same: a clean radial sink, ambient air
converging on the mouth from every direction. Moving the jet 1 mm off the
axis barely changes how the assembly draws air IN.

INSIDE the bore they differ completely. Centred: the entrained air spreads
symmetrically around the jet. Off-centre: the streamlines bunch toward the
lower bore following the jet, and a single closed recirculation cell sits in
the upper bore - the same one-sided structure the URANS pair showed.

This is consistent with the entrainment ratios, which are within uncertainty
of each other (4.32 vs 4.20, both +/-4%): **the offset reorganises the flow
inside the tube without materially changing how much air is entrained.** That
is arguably the main physical result of the whole four-run matrix.

The animations show the starting transient - jet penetration, entrainment
establishing within a few tenths of a ms, then the recirculation forming and
settling.

Note the white bands are geometry, not flow: the one on the centreline is the
solid nozzle rod (r < 0.5 mm upstream of x = 0), and the pair running
downstream are the tube wall (6 -> 6.5 mm), a void in the mesh.

## Reusable tooling

These were made with scripts in WSL at `~/OpenFOAM-cases/postproc/`, all
parameterised rather than per-case:

    sliceall.sh    <case> "<fields>" <latest|all> <name>
    wide_render.py <vtp|dir> <prefix> [axisY] [field]
    shock_render.py <vtp> <prefix> [x0 x1 y0 y1]
    shockslice.sh  <case>
    entrainment.sh <case> [axisY] [bore-radius]

**axisY matters.** The JET is on the mesh origin in both geometries, but the
TUBE axis is at y = 0 centred and y = +0.0045 off-centre. Framing, both
streamline seed lines and the entrainment bore faceZone all key off it.
Hard-coding it gives a mis-framed figure or, worse, integrates the wrong
region for the entrainment ratio.

---

# Off-centre LES, extended domain: animations (added 2026-09-27)

`ocjLESext` is the same off-centre 4 bar LES as `ocjLES` (jet 1 mm from the
lower bore wall, WALE, `rhoCentralFoam`), with the domain carried on
**100 mm past the tube exit** (tube ends at x = 90 mm, domain now to
x = 190 mm) and a non-reflecting `waveTransmissive` outlet, so the flow
leaving the end of the tube can be seen. 7,456,800 cells. Finished
2026-09-26 in 47 h on 12 cores of the M4 Max, reached 0.002 s exactly,
81 writes (every 25 us), exit 0.

**`LES_offcentre-4bar-extended_entrainment_wide_animation.mp4`**
81 frames, t = 0 -> 2.0 ms, 12 fps, 1500x960. Same method, colour scale
(instantaneous speed 0-20 m/s, Viridis, jet saturated on purpose) and
streamline seeding as the other wide animations, but the window runs
x = -50 to **+190 mm** (not +90) to include the tube exit and the plume
beyond it, with the height scaled to match. Because the window is wider,
this is **not frame-for-frame comparable** with the two -50..+90 mm wide
animations - the tube looks smaller.

What it shows: the jet front travels down the bore and reaches the tube exit
at about 0.5 ms, launching pressure waves into the far field;
entrainment at the mouth is established by about 1 ms and changes little
after that, with the one-sided recirculation in the upper bore. The flow
leaving the exit keeps changing to the end of the run - the outlet mass flow
still oscillates between about -0.7 and +1.6 g/s at 2 ms, so the
downstream plume has NOT settled.

**`LES_offcentre-4bar-extended_shockcells_schlieren_animation.mp4`**
80 frames, t = 0.025 -> 2.0 ms (t = 0 has no jet and no density field),
12 fps, 1600x620. Numerical schlieren of the first 12 mm of the jet, same
window, clipping and flat shading as the schlieren stills, with a clock.
The shock cells near the nozzle are established by the first frame and stay
essentially fixed for the whole run.

**CAVEAT - the break-up region flickers; that is not physics.** Frames are
25 us apart but the eddy turnover is ~2 us (see the vorticity note above), so
beyond about x = 7-8 mm, where the shock train breaks up, successive frames
are uncorrelated. Only the steady near-nozzle shock structure is meaningful
in motion. The same mesh caveat as the `ocjLES` stills applies to the
shock-train length.

Made with `sliceall.sh <case> "(U rho)" all zanim`, then `wide_render.py`
(axisY 0.0045, window -50 190) and `shock_render.py` per frame.

---

# Centred LES with a downstream stenosis (added 2026-09-29, final 2026-10-01)

`cjLESsten1`: the centred 4 bar LES (jet on the tube axis, same nozzle, bore
and open mouth at x = -25 mm) with a sharp-edged **4 mm diameter x 1 mm long
stenosis** starting 80 mm downstream of the nozzle, then 40 mm more of the
normal 12 mm bore. The tube ends open at x = 121 mm and discharges into the
ambient (domain to 190 mm, non-reflecting outlet). 10,300,512 cells, WALE
LES, M4 Max, 12 cores, run to 2 ms (finished 2026-09-30), extended to
4 ms (finished 2026-10-06). The stenosis
length is the study variable; this is the first length.

**`LES_centred-4bar-stenosis4x1_histories.png`**

Five panels, all from monitors recorded every 20 time steps (not from saved
fields):

- **A** mass flow through exact cross-sections (+ = downstream): jet, tube
  mouth, through the stenosis, tube exit.
- **B** area-averaged pressure over the same cross-sections, gauge.
- **C** pressure on the stenosis walls: upstream face and downstream face
  (mean), throat wall (mean), plus the upstream-face peak and throat minimum
  (dashed).
- **D** entrainment ratio = tube-exit flow / jet flow, 50 us running mean;
  the dashed line is the unobstructed centred LES (4.32).
- **E** time-mean pressure along the tube from 0.6 to 2.0 ms, on the axis
  and 0.5 mm inside the bore wall, band = +/-1 sd. Starts at x = 40 mm
  because nearer the nozzle the shock cells dominate the axis probes.

Bold lines in A-C are 20 us running means; the faint lines behind are the raw
monitor values. Shaded time = averaging window (from 0.6 ms).

**Headline numbers** (time means over 1.0-2.0 ms, after the start-up
transient; gauge pressures, 1 kPa = 10.2 cmH2O):

| quantity | value |
|---|---|
| jet flow (nozzle) | 0.742 g/s |
| net flow in at the tube mouth | ~0 (+0.02 g/s, fluctuating either way) |
| flow through the stenosis | 0.746 g/s |
| flow out of the tube exit | 0.735 g/s |
| **entrainment ratio** (tube exit / jet) | **0.99** (0.95 over 0.6-2.0 ms; unobstructed: 4.32) |
| bore pressure ahead of the stenosis, x = 60 mm | **2.93 kPa (~30 cmH2O)** |
| stenosis upstream face, mean / peak | 2.88 / ~6 kPa |
| throat wall, mean / minimum | -1.03 / ~-6 kPa |
| just beyond the stenosis, x = 81 mm | -0.13 kPa |
| stenosis downstream face, mean | -0.28 kPa |
| tube exit, x = 121 mm | -0.10 kPa |

What it shows: a 4 mm stenosis in the 12 mm tube **removes the entrainment
almost entirely**. The net flow through the tube mouth averages about zero,
so what passes the stenosis and leaves the tube is essentially just the jet's
own gas - entrainment ratio ~1.0 against 4.32 for the unobstructed tube,
i.e. about a quarter of the delivered flow. Ahead of the stenosis the bore
sits at ~3 kPa (~30 cmH2O) gauge, and almost all of that is lost across the
1 mm throat: just beyond it the pressure is slightly sub-ambient and it
recovers to ambient by the tube exit. The throat wall is on average below
ambient with dips to ~-6 kPa, and the upstream face sees peaks of ~6 kPa -
the flow through the constriction is strongly unsteady (the stenosis-entry
pressure fluctuates by +/-1.5 kPa, 1 sd). Around 0.53 ms a pressure wave
returning from the stenosis briefly drives ~1.4 g/s back OUT of the tube
mouth. The mean values settle after ~1 ms: the two halves of 1.0-2.0 ms
agree to within a few percent for the pressures, and the entrainment ratio
lies between 0.86 and 1.04 across sub-windows.

**The OPEN distal end is an assumption** of this set-up, not a given - a
closed or longer distal tube would change the downstream pressure and hence
the results.

**`LES_centred-4bar-stenosis4x1_histories_4ms.png`** (added 2026-10-06)

The same five panels after the run was **extended from 2 to 4 ms** (mac,
3-6 Oct; the monitors from both runs joined end to end). Panel E's means
are now over 0.6-4.0 ms. The figure above (to 2 ms) is kept for reference.

Means over each window (gauge pressures):

| quantity | 1-2 ms | 2-3 ms | 3-4 ms | **2-4 ms** |
|---|---|---|---|---|
| jet flow, g/s | 0.742 | 0.742 | 0.742 | **0.742** |
| net flow in at the tube mouth, g/s | +0.02 | -0.02 | -0.01 | **-0.02** |
| flow through the stenosis, g/s | 0.746 | 0.711 | 0.734 | **0.723** |
| flow out of the tube exit, g/s | 0.735 | 0.717 | 0.745 | **0.731** |
| **entrainment ratio** | 0.99 | 0.97 | 1.00 | **0.985** |
| bore, x = 60 mm, kPa | 2.93 | 2.81 | 2.83 | **2.82 (28.8 cmH2O)** |
| stenosis upstream face, mean, kPa | 2.88 | 2.83 | 2.80 | **2.82** |
| throat wall, mean / min, kPa | -1.03 / -5.96 | -0.73 / -5.62 | -0.94 / -5.95 | **-0.84 / -5.79** |
| just beyond the stenosis, x = 81 mm, kPa | -0.13 | +0.08 | -0.10 | **-0.01** |
| stenosis downstream face, mean, kPa | -0.28 | -0.05 | -0.22 | **-0.14** |
| tube exit, x = 121 mm, kPa | -0.10 | -0.03 | -0.06 | **-0.04** |

What the extension shows: **the 2 ms results stand.** Nothing inside the
tube drifts - the entrainment ratio stays at ~1.0, the bore pressure ahead
of the stenosis at ~2.8-2.9 kPa (~29 cmH2O, 4 % below the 1-2 ms value),
and the pressures beyond the stenosis and at the exit within ~0.1 kPa of
ambient, the differences between windows being of the size of the
turbulent fluctuation. The plume beyond the exit reaches the outlet
boundary at ~3.7 ms (the domain outflow rises from 0.33 g/s over 1-2 ms to
1.17 g/s over 3-4 ms as it arrives), with no visible effect on the
tube-exit pressure or flow - which answers the question left open in the
wide vorticity caption below.

---

# Stenosis case: vorticity animations (added 2026-10-01)

**`LES_centred-4bar-stenosis4x1_vorticity_preview_animation.mp4`**
`cjLESsten1`, 77 frames, t = 0.1 -> 2.0 ms (every saved time, 25 us apart),
12 fps, 1600x436, 6.4 s. Out-of-plane vorticity on the z = 0 centre plane,
**same +/-6e4 1/s diverging scale** as the centred-jet vorticity still and
animation (blue and red = opposite senses of rotation; the true range is far
larger, so the scale saturates on purpose). Window x = 50-160 mm, y = +/-15
mm: the bore ahead of the stenosis, the stenosis (80-81 mm), the distal tube
and the tube exit (121 mm) with the plume beyond. Walls show as grey. The
nozzle and its shock cells are deliberately out of view.

What it shows: the jet front reaches the stenosis at ~0.22 ms and the
flow forced through the 4 mm opening rolls up into a starting vortex ring at
the lip (~0.35 ms), which travels down the distal tube. From there the two
shear layers leaving the stenosis edges roll up into a regular train of
vortex rings (seen in this cut as red/blue pairs ~5 mm apart), which pair
and break up towards the tube exit and carry on into the plume beyond it.
The stenosis jet reaches ~65 m/s in the throat and ~95 m/s just beyond it.

**This is a PREVIEW, with the 25 us caveat.** At ~90 m/s an eddy here lives
~45 us, so frames 25 us apart catch each structure only a couple of times:
the rings visibly jump rather than glide. (It is still far better than the
nozzle, where the eddy lifetime is ~2 us - which is why the nozzle is out of
view.) The time-resolved version below is the one to show.

**`LES_centred-4bar-stenosis4x1_vorticity_timeresolved_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_vorticity_2.205ms.png`** (a representative still)

80 frames at 15 fps, 1600x436, 5.3 s, t = 2.005 -> 2.400 ms, one frame every
**5 us**. Same window, ±6e4 1/s scale and rendering as the preview above.
This is the one to show.

It comes from a **separate 400 us extension run**, not from the main LES:
the run restarted from its 2 ms write and sampled only the z = 0 plane, with
vorticity computed on the fly, every 5 us (`adjustableRunTime`, so frames are
evenly spaced in TIME), writing no full fields - the same method as the
centred-jet time-resolved animation. At this spacing a ring moves only a few
pixels per frame, so the structures visibly convect instead of jumping.
Cost: 12 h 47 min on 12 cores of the M4 Max (2026-10-01, 09:00-21:47),
1.3 GB of slices; the case gained no extra time directories.

What it shows: the flow through the stenosis is a steady train of vortex
rings. The shear layers leaving both edges of the 4 mm opening roll up
within a few mm of the stenosis; the rings travel down the distal tube at
regular spacing (~5 mm), pair and smear out over the last ~15 mm of the tube
and leave the exit as a broader, weaker plume. Ahead of the stenosis the bore
holds only weak, slow vorticity - the large eddies of the jet have decayed by
x = 50 mm. Inside the tube the pattern is the same throughout the 400 us -
the ring train there is settled. **Beyond the tube exit it is NOT** - see
the wide views below.

Made with `AllrunVortPreview.sh` in the case (postProcess with a `vorticity`
function object feeding a `surfaces` cutting plane), then
`postproc/vort_render.py` and ffmpeg. NOTE for re-use: in `postProcess`,
`writeControl none` on the vorticity function object does NOT stop it
writing a full `vorticity` field into every time directory (18 GB here);
those were deleted afterwards. Delete them again if this is re-run.

**`LES_centred-4bar-stenosis4x1_vorticity_timeresolved_wide_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_vorticity_preview_wide_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_vorticity_wide_2.4ms.png`** (last frame, 2.4 ms)

The same two animations (80 frames / 5 us, 15 fps; 77 frames / 25 us,
12 fps) zoomed out to **x = 40-190 mm, y = +/-20 mm**, i.e. all of the domain
downstream of the bore's x = 40 mm, to show where the stenosis jet ends.
1600x426, same +/-6e4 1/s scale. The close-up versions above are kept for
the ring detail.

What they show: **the jet beyond the tube exit is still a growing starting
jet at 2.4 ms.** Its head (tracked as the furthest point on the axis, within
8 mm of it, moving faster than 10 m/s) leaves the exit at ~1.4 ms and then
advances steadily at **~30 m/s** - 137 mm at 1.9 ms, 141 mm at 2.0 ms,
150 mm at 2.4 ms - with no sign of slowing; ahead of it the air is
essentially still (< 1 m/s). At that rate it would reach the end of the
domain (190 mm) at ~3.7 ms. So the main 2 ms run, and this extension, show
a settled flow INSIDE the tube (the monitors confirm it from ~1 ms) but not
a settled plume outside it. The stenosis results above (flows, pressures,
entrainment) are all measured at or inside the tube exit; whether the
still-developing plume beyond it affects the exit pressure is untested.


**`LES_centred-4bar-stenosis4x1_speed_wide_2.4ms.png`**
**`LES_centred-4bar-stenosis4x1_pressure_wide_2.4ms.png`**

**Instantaneous** speed (0-100 m/s, Viridis) and gauge pressure (+/-5 kPa,
blue = below ambient) at t = 2.4 ms, the last frame of the vorticity
extension, in the same wide window (x = 40-190 mm, y = +/-20 mm). Made with
`postproc/field_render.py` from the same z = 0 slices.

Speed: the jet leaves the 4 mm stenosis at ~65 m/s, speeds up to ~90 m/s in
the vena contracta just beyond it, and stays a narrow core with periodic
bulges (the vortex rings) down the distal tube; it leaves the exit and ends
at ~150 mm, with still air ahead of it. Pressure: the bore ahead of the
stenosis is uniformly above ambient (~3 kPa mean, patchy +/-2 kPa from the
turbulence); beyond the stenosis the tube sits near ambient with small
positive and negative patches, and outside the tube the pressure is ambient
apart from faint acoustic waves spreading from the exit. Single instants -
the time means are in the histories figure above.

**`LES_centred-4bar-stenosis4x1_speed_wide_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_pressure_wide_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_speed_timeresolved_wide_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_pressure_timeresolved_wide_animation.mp4`**

Animations of the two stills above, same window and scales (speed 0-100
m/s; gauge pressure +/-5 kPa, blue = below ambient). As with vorticity, the
plain versions cover the whole run, 0.1 -> 2.0 ms from the 25 us writes
(77 frames, 12 fps), and the time-resolved versions 2.005 -> 2.4 ms every
5 us (80 frames, 15 fps). Speed and pressure are dominated by larger
scales than vorticity, so the 25 us versions read well too.

What the full-run pressure animation shows: the pressure front from the jet
reaches the stenosis at ~0.22 ms and piles up against it (briefly above
+5 kPa, so the colour saturates there); part of it passes through the
opening and spreads down the distal tube as a curved wave, and part
reflects back up the bore. Around 0.5 ms the distal tube drops below
ambient - the reflected wave that drives the brief outflow from the tube
mouth seen in the histories figure - while sound waves radiate from the
tube exit into the far field. From ~1 ms the bore settles at ~3 kPa with
turbulent patches, the distal tube near ambient. The speed animation shows
the nozzle jet's front entering the window at ~0.3 ms, the stenosis jet
forming, and from ~1.4 ms the stenosis jet emerging from the tube exit and
pushing slowly downstream (~30 m/s head speed, ~150 mm by 2.4 ms).

Made with `postproc/field_render.py <slice-dir> <prefix> U|p` and ffmpeg.

**`LES_centred-4bar-stenosis4x1_pressure_fulldomain_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_pressure_timeresolved_fulldomain_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_pressure_fulldomain_2.4ms.png`**

The pressure animations above, over the **whole computational domain**:
x = -50 -> 190 mm, y = +/-70 mm (1600x934). This includes the jet tube
(the grey rod from the left edge to the nozzle at x = 0), the tube mouth
(x = -25 mm), the whole bore, the stenosis (80-81 mm), the tube exit
(121 mm) and all the ambient space around. Same z = 0 slices, same gauge
pressure scale (+/-5 kPa, blue = below ambient), same frame rates: 0.1 ->
2.0 ms every 25 us (77 frames, 12 fps) and 2.005 -> 2.4 ms every 5 us
(80 frames, 15 fps). The still is the last frame, t = 2.4 ms.

Added by this view: the shock cells just downstream of the nozzle (their
pressure swings are far beyond +/-5 kPa, so they show as saturated red and
blue dots); the faint sound waves that radiate from the mouth and the
tube exit into the open space; and, outside the tube, ambient pressure
everywhere else, so the outer boundaries are well away from the flow. The
tube occupies only a narrow strip of this frame - for detail inside the
bore use the wide (x = 40-190 mm) versions.

Made with `postproc/field_render.py <slice-dir> <prefix> p " -50" 190 70 5`.

**`LES_centred-4bar-stenosis4x1_speed_fulldomain_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_speed_timeresolved_fulldomain_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_speed_fulldomain_2.4ms.png`**
**`LES_centred-4bar-stenosis4x1_vorticity_fulldomain_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_vorticity_timeresolved_fulldomain_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_vorticity_fulldomain_2.4ms.png`**

Companions to the full-domain pressure set above: same window (whole
domain, x = -50 -> 190 mm, y = +/-70 mm, 1600x934, jet tube included), same
frames and rates (77 frames / 25 us at 12 fps; 80 frames / 5 us at 15 fps;
stills at 2.4 ms), and the same scales as the other stenosis views: speed
0-100 m/s (Viridis), out-of-plane vorticity +/-6e4 1/s (diverging).

Speed: the nozzle jet (~590 m/s) saturates the scale, so it shows as a solid
yellow core from x = 0 that breaks up within ~40 mm of the nozzle; the
stenosis jet and its plume leaving the tube exit (head at ~150 mm by 2.4 ms)
are as in the wide view. The air outside the tube is nearly still apart
from the plume beyond the exit. Vorticity: the
nozzle shear layer and the turbulent breakup in the proximal bore, the two
shear layers of the stenosis jet shedding ring vortices down the distal tube
and out of the exit, and thin boundary layers on the jet tube and the bore
walls. Nothing reaches the outer boundaries.

Made with `postproc/field_render.py <slice-dir> <prefix> U " -50" 190 70 100`
and `postproc/vort_render.py <slice-dir> <prefix> " -50" 190 70 6e4`.

**`LES_centred-4bar-stenosis4x1_pressure-cmH2O_tubelength_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_pressure-cmH2O_timeresolved_tubelength_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_pressure-cmH2O_tubelength_2.4ms.png`**
**`LES_centred-4bar-stenosis4x1_speed_tubelength_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_speed_timeresolved_tubelength_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_speed_tubelength_2.4ms.png`**
**`LES_centred-4bar-stenosis4x1_vorticity_tubelength_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_vorticity_timeresolved_tubelength_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_vorticity_tubelength_2.4ms.png`**

The full-domain views above cropped to the tube: the **full length of the
domain** (x = -50 -> 190 mm: jet tube, mouth, bore, stenosis, distal tube,
exit and plume) but only **y = +/-9 mm** (tube wall outer radius 6.5 mm),
2400x270, with a plain grey strip below for the clock and colour bar. Same
frames and rates (77 frames / 25 us at 12 fps; 80 frames / 5 us at 15 fps;
stills at 2.4 ms) and the same speed (0-100 m/s) and vorticity (+/-6e4 1/s)
scales.

**Pressure is in cmH2O gauge** (1 cmH2O = 98.07 Pa), scale -50 -> +50
cmH2O (= +/-4.9 kPa, i.e. the same range as the kPa versions), blue = below
ambient. The bore ahead of the stenosis sits at ~+30 cmH2O (time mean 2.93
kPa at x = 60 mm, see the histories figure), with turbulent patches beyond
+/-50 that saturate; the distal tube is near 0.

Made with `RENDER_W=2400 RENDER_BAND_MM=9 pvbatch-x postproc/field_render.py
<slice-dir> <prefix> pc|U " -50" 190 9` and the same environment with
`postproc/vort_render.py <slice-dir> <prefix> " -50" 190 9`.

**`LES_centred-4bar-stenosis4x1_density_fulldomain_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_density_tubelength_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_schlieren_fulldomain_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_schlieren_tubelength_animation.mp4`**
(+ a still of each at 2.0 ms, `..._2.0ms.png`)

Density and numerical schlieren (|grad rho|) on the z = 0 plane, in the same
two windows as above: full domain (x = -50 -> 190 mm, y = +/-70 mm, 1600x934)
and tube length (same x, y = +/-9 mm, 2400x270). **0.1 -> 2.0 ms only** (77
frames / 25 us, 12 fps): there is no time-resolved 2.0-2.4 ms version,
because that extension saved planes of p, U and vorticity only, without
density; it would need the 13 h extension re-run. Sliced from the saved
fields (rho, Ma) with a `surfaces` function object.

**The scales are NOT those of the shock-cell stills** (0.4-3.2 kg/m3,
1.2e4 kg/m4), which show only the first ~20 mm of the nozzle jet at this
size - the gas in the tube varies only ~1.17-1.26 kg/m3. Here: density
**1.10-1.30 kg/m3** (Inferno; ambient 1.20 is the mid red; the cyan line is
the sonic line, Ma = 1, around the nozzle jet core), and schlieren
**0-200 kg/m4** (white = uniform, black = strong gradient). Both saturate
heavily in the nozzle jet on purpose, to show the much weaker structure
elsewhere: the turbulent mixing region, the compressed (denser) bore ahead
of the stenosis, the lower-density cores of the stenosis-jet vortices, the
plume out of the exit, and - in the schlieren especially - the pressure
waves running up and down the tube and radiating from the mouth and exit.

Made with `postproc/density_render.py <slice-dir> <prefix> rho|sch " -50"
190 70|9 <lo> <hi>` (tube-length versions with `RENDER_W=2400
RENDER_BAND_MM=9`) and ffmpeg.

**`LES_centred-4bar-stenosis4x1_mesh.png`**

The computational mesh of the stenosis run (`cjLESsten1`, L = 1 mm):
10,300,512 hexahedral cells, 96 around the axis, an O-grid core on the axis.
Cell edges are drawn on a plane 1 um off the z = 0 centre plane (A-D) and on
x = const cross-sections (E-G); grey = solid (jet tube, tube wall,
stenosis) or outside the domain. Axes in mm.

- **A** whole domain (x = -50 -> 190 mm, r to 70 mm). Rendered at 4x and
  averaged down, so where cells are too small to draw individually the
  mesh shows as darker shading: the clustering at the nozzle (x = 0), the
  stenosis (80-81 mm), the jet axis and the nozzle-lip radius.
- **B** the same over the tube height only (y = +/-9 mm).
- **C** the nozzle: the jet inlet is the 1 mm end face of the jet tube,
  which is modelled as a solid rod; cells are graded fine at the nozzle
  lip radius (0.5 mm) and axially from x = 0.
- **D** the stenosis: 4 mm throat, 1 mm long; axial cells shrink to
  ~80 um at the proximal step and stay uniform through the throat, radial
  cells graded fine at the throat wall (~34 um) and at r = 0.5 mm.
- **E-G** cross-sections in the bore (x = 60 mm), in the throat
  (x = 80.5 mm), and a close-up of the throat's O-grid core.

Made with `postproc/mesh_render.py` (panels in
`postproc/mesh_panels_stenosis.json`) and `postproc/mesh_compose_stenosis.py`.

# Stenosis case: animations of the 2 -> 4 ms extension (added 2026-10-06)

`LES_centred-4bar-stenosis4x1_<field>_2-4ms_<window>_animation.mp4`, with a
still of the last frame (t = 4.0 ms) as `..._2-4ms_<window>_4.0ms.png`, for:

| field | frames | scale |
|---|---|---|
| `pressure` (fulldomain) | 400 / 5 us, 15 fps, 26.7 s | +/-5 kPa gauge |
| `pressure-cmH2O` (tubelength) | 400 / 5 us, 15 fps, 26.7 s | +/-50 cmH2O gauge |
| `speed` | 400 / 5 us, 15 fps, 26.7 s | 0-100 m/s |
| `vorticity` | 400 / 5 us, 15 fps, 26.7 s | +/-6e4 1/s |
| `density` | 80 / 25 us, 12 fps, 6.7 s | 1.10-1.30 kg/m3, sonic line cyan |
| `schlieren` | 80 / 25 us, 12 fps, 6.7 s | 0-200 kg/m4 |

Windows, scales and colour maps are exactly those of the 0.1-2.4 ms
full-domain and tube-length sets above, so the two periods can be played
one after the other. Pressure, speed and vorticity are time-resolved (the
z = 0 plane written every 5 us during the run, `postProcessing/zvort4`);
density and schlieren come from the full saves every 25 us (sliced on the
mac, `postProcessing/zrho4`).

What they show: inside the tube the flow is statistically steady
throughout - the turbulent nozzle-jet breakup in the first ~40 mm of the
bore, the bore ahead of the stenosis at ~+29 cmH2O, the stenosis jet
shedding ring vortices down the distal tube - matching the steady monitors
in the 4 ms histories figure. Outside, the stenosis jet's plume keeps
growing beyond the tube exit and reaches the outlet boundary (x = 190 mm) at
~3.7 ms; the tube-exit monitors show no effect from this.

Made with the same scripts and arguments as the earlier sets
(`field_render.py`, `vort_render.py`, `density_render.py`; tube-length
versions with `RENDER_W=2400 RENDER_BAND_MM=9`) and ffmpeg.

# Stenosis case: entrainment streamlines over the full length (added 2026-10-06)

**`LES_centred-4bar-stenosis4x1_entrainment_fulllength_animation.mp4`**
**`LES_centred-4bar-stenosis4x1_entrainment_mean_0.6-4ms.png`**

Speed on the same LOW scale as the other entrainment views (0-20 m/s,
Viridis; the ~590 m/s nozzle jet and the ~90 m/s stenosis jet saturate on
purpose) with black streamlines of the in-plane velocity, over the full
length x = -50 -> 190 mm, y = +/-25 mm, 2400x560. The animation runs the
whole simulation, **0.1 -> 4.0 ms** (157 frames, one every 25 us, 12 fps,
13 s); the still is the **time-mean flow** (UMean, averaged 0.6-4.0 ms).

**The seeding differs from the earlier `_entrainment_wide_` views**, which
seeded only at the tube mouth and in the ambient to its left. Here the
net flow at the mouth is ~0, so that seeding shows almost nothing; instead
there are vertical seed lines at ten stations along the length (x = -46,
-22.5, 20, 50, 72, 95, 115, 135, 160, 182 mm), integrated both ways. In
the animation, streamlines are ended where the in-plane speed is below
0.5 m/s: outside the jets the air moves only with the sound waves
(~0.3 m/s), and streamlines of that are meaningless loops. So **the
absence of lines at the mouth in the animation means the air there is
nearly still** - which is the point.

What they show:

- **Mouth:** no sustained inflow. In the mean the flow near the mouth is
  very slow (< ~1 m/s) and its streamlines do not form the clean radial
  sink of the unobstructed tube; the monitor gives ~0 net flow.
- **Bore ahead of the stenosis:** the nozzle jet breaks up within ~40 mm
  and fills the bore; the mean flow has recirculating cells either side
  of the jet - the gas has nowhere to go but through the 4 mm throat.
- **Stenosis and distal tube:** a single narrow jet through the throat
  with recirculation between it and the tube wall, shedding eddies.
- **Beyond the tube exit:** this is where entrainment now happens. The
  stenosis jet's plume draws ambient air in from all round the exit; a
  large starting vortex ring travels out with the plume head (reaching the
  outlet at ~3.7 ms). In the mean still the big swirls outside the exit
  are partly that ring's passage averaged in, not a steady feature.
- Early on (~0.4 ms) the gas already in the distal tube is pushed out of
  the exit ahead of the stenosis jet, before the jet itself emerges at
  ~1.4 ms.

Made with `postproc/entrainment_render.py` (derived from `wide_render.py`)
from the z = 0 planes (`zvortAll` 0.1-2.0 ms + `zvort4` 2.0-4.0 ms every
25 us) and, for the still, a slice of UMean at 4 ms.

# Tidal breathing through the stenosis (added 2026-10-08)

**A different kind of run from everything above:** no jet at all - quiet
breathing through the same 12 mm tube with the same 4 mm x 1 mm stenosis
(x = 80-81 mm). Incompressible URANS (`pimpleFoam`, kOmegaSST), on an
**axisymmetric 5 deg wedge** mirrored about the axis for display, so it shows
the mean (Reynolds-averaged), axisymmetric flow - no eddies, and no
wall-attached (asymmetric) jet even if a real one would choose a side.
Case `~/OpenFOAM-cases/Stenosis-tidal-RANS` on the p620 (README.md there).

Breathing: 12 breaths/min, flow a sinusoid with 18 l/min peak
(0.477 l each way, inspiration and expiration 2.5 s each). The mouth end is
open to still air at atmospheric pressure; the flow is driven from the far
end of the tube by a **single-compartment lung model** - alveolar pressure
= V/C - Pmus, compliance 0.1 l/cmH2O, with the diaphragm pressure Pmus
calibrated so the breath comes out at exactly 18 l/min. The tube continues
40 mm past the stenosis (to x = 121 mm, the original tube end) and then a
further 120 mm to the lung outlet at x = 241 mm, so the post-stenotic jet
does not reach the boundary.

**`RANS_tidal-stenosis4x1_calibration-breath.png`** - one breath with the
flow imposed: flow (top), area-averaged pressure at the mouth, ahead of,
across and after the stenosis and at the lung end (middle), and the muscle
pressure it requires (bottom). At peak flow the lung end is at -7.9 cmH2O
(inspiration) and +7.7 cmH2O (expiration); the tube itself costs only
~0.1 cmH2O - essentially all of it is the stenosis (~26 cmH2O/l/s at peak,
rising roughly as flow squared). **The sinusoidal expiration needs active
expiration** (Pmus down to -5.5 cmH2O): elastic recoil peaks at 4.8 cmH2O
but expiring at 18 l/min through the stenosis needs 7.7. A passive-
expiration run (`tidalPassive`) follows.

**Animations** - breath 3 of the lung-model run (t = 10-15 s, a frame every
25 ms, 201 frames at 20 fps = **half real time**, 10 s). The caption line
gives the time within the breath, the phase, the flow into the lung and the
alveolar pressure.

- **`RANS_tidal-stenosis4x1_speed-streamlines_stenosis_animation.mp4`** -
  speed 0-40 m/s (Viridis; the throat jet peaks at ~35-40 m/s) with white
  streamlines, x = 40-170 mm, the tube only (2000x370).
- **`RANS_tidal-stenosis4x1_speed-streamlines_fulltube_animation.mp4`** -
  the same over the whole length, x = -45 (in the still-air plenum at the
  mouth) to 241 mm (the lung outlet), y = +/-14 mm (2400x318).
- **`RANS_tidal-stenosis4x1_pressure_stenosis_animation.mp4`** and
  **`..._pressure_fulltube_animation.mp4`** - pressure relative to
  atmosphere, -10..+10 cmH2O, Cool to Warm (blue = below atmospheric),
  same two windows.

Streamlines are seeded across the bore at both ends of the window and
along r = 4.5 mm through the stenosis region, computed on the half plane
and mirrored. Speed scale is deliberately the same for both directions.

What they show:

- **The jet follows the flow.** On inspiration the stenotic jet points
  toward the lung, on expiration toward the mouth - with a long
  recirculation bubble between it and the wall on its downstream side
  (extending ~40 mm, about 3 tube diameters) and a weaker one in the
  corner ahead of the stenosis.
- **The recirculation outlives the flow.** At flow reversal (t = 2.5 and
  5 s) the bubbles from the half-cycle just ended are still turning while
  the through-flow is near zero; they wash out as the new jet forms on the
  other side.
- **Pressure is almost all one step.** The tube on each side of the
  stenosis sits at nearly uniform pressure; the whole drop is at the
  throat, and only ~1 cmH2O of the post-stenotic suction is recovered in
  the 40 mm after it. On expiration the mouth-side jet pulls the bore
  slightly below atmospheric (~-0.9 cmH2O) before the mouth.

Made with `postproc/tidal_render.py` (pvbatch-x) and
`Stenosis-tidal-RANS/make_animations.sh` from fleet job `tidalLungAnim`
(breath 3 of `tidalLung` re-run from its t = 10 s state with writes every
25 ms).

# Tidal breathing through the stenosis: passive expiration and work of breathing (added 2026-10-08)

Same tube, stenosis, mesh and lung model as the section above, but with
**passive expiration**: the inspiratory muscle pressure is the same
calibrated waveform, then at end-inspiration (2.5 s into each breath) the
muscles relax (Pmus falls to 0 over 0.2 s) and only the lung's elastic
recoil drives the air out through the stenosis. Six breaths were run
(`tidalPassive`); the flow settles by the third.

**`RANS_tidal-stenosis4x1_active-vs-passive.png`** - one settled breath of
each run overlaid against time in the breath: flow into the lung, lung
volume above FRC, alveolar pressure and the muscle pressure. Through this
stenosis the recoil cannot empty the lung in 2.5 s:

| | active expiration | passive expiration |
|---|---|---|
| tidal volume | 479 ml | 421 ml (start-to-peak) |
| volume left at end-expiration (gas trapping) | 0 | 77 ml |
| alveolar pressure at end-expiration (intrinsic PEEP) | 0 | +0.77 cmH2O |
| peak expiratory flow | 18.1 l/min | 14.0 l/min |

Passive expiration through the stenosis is a long, almost straight fall
in flow - the signature of a pressure drop rising as flow squared - and
is still about -6 l/min when the next inspiration starts, so the first
~0.2 s of each inspiratory effort only stops the outflow.

**Animations** - breath 6 of the passive run (t = 25-30 s, re-run from its
saved state with a frame every 25 ms; 201 frames at 20 fps = half real
time), same windows, scales and annotation as the active-expiration
animations above:

- **`RANS_tidal-stenosis4x1_passive_speed-streamlines_stenosis_animation.mp4`**
- **`RANS_tidal-stenosis4x1_passive_speed-streamlines_fulltube_animation.mp4`**
- **`RANS_tidal-stenosis4x1_passive_pressure_stenosis_animation.mp4`**
- **`RANS_tidal-stenosis4x1_passive_pressure_fulltube_animation.mp4`**

Compared with the active run, the expiratory (mouth-side) jet is weaker
and dies away slowly instead of following a sine wave, and the lung-side
pressure never returns to atmospheric.

## Work of breathing (no figure; table)

From the lung-outlet flow and pressure every 2 ms (`wob.py` in
`Stenosis-tidal-RANS`; table in `wob_results.txt`). A third run,
`Stenosis-tidal-RANS-nosten`, is the identical mesh with **no
stenosis**, driven through the same 18 l/min breath. Per breath: W_I =
muscle work during inspiration (integral of Pmus dV), W_E = active
expiratory muscle work, W_R = energy dissipated in the tube between mouth
and lung; per minute x 12 breaths; 1 kcal = 4184 J. "Metabolic" assumes
the respiratory muscles convert 5-10 % of their energy into work.

| same breath, 5.73 l/min | W_I J | W_E J | tube loss J | WOB J/min | mechanical kcal/min | metabolic kcal/min |
|---|---|---|---|---|---|---|
| tube **without** stenosis | 0.115 | 0 | 0.006 | 1.39 | 0.00033 | 0.003-0.007 |
| tube **with** stenosis, active exp. | 0.357 | 0.145 | 0.485 | 6.02 | 0.00144 | 0.014-0.029 |
| with stenosis, passive exp. (5.25 l/min) | 0.340 | 0 | 0.332 | 4.08 | 0.00098 | 0.010-0.020 |

The stenosis multiplies the work of breathing by about **4.3** for the
same ventilation (1.05 against 0.24 J per litre ventilated): the open
12 mm tube costs almost nothing (0.006 J a breath) and nearly all the work
without it is the elastic 0.112 J; the stenosis dissipates 0.485 J a
breath, more than four times the elastic work, and forces active
expiration. The passive run does less work only because it ventilates
less and traps gas. The kcal/min figures are small because quiet
breathing is only a few joules a minute; the model has only this tube and
a lung compliance (no tissue or chest-wall resistance, no smaller
airways), so the totals are lower than a real person's - the extra cost
of the stenosis is the meaningful number.

---

# Trachea and bronchi: Biro jet LES (added 2026-10-11)

Case `trachLES` (set-up `Trachea-jet-LES`, README there): a Biro
catheter (2.0 mm bore) on the axis of an idealised average adult male
airway - 18 mm trachea, 135 mm from glottis to carina, right main bronchus
15 mm at 30 deg, left 12.5 mm at 45 deg - with the tip 100 mm below the
glottis, 35 mm above the carina. Jet: the bench-measured Biro flow at 3 bar
gauge (4 bar absolute), 1.353 g/s, imposed in **air** at the tip - just
subsonic (~300 m/s, M 0.96), so no shock cells. Glottis open to a 1 atm
plenum, both bronchi open to 1 atm through non-reflecting outlets. WALE
LES, `rhoCentralFoam`, 5.83 M cells (snappyHexMesh, 0.0625 mm at the tip),
12 cores of the M4 Max: 10 ms in 4 d 5 h.

All views are the **z = 0 plane**, which holds the tracheal axis and both
bronchi. Walls are not part of the slice and show grey - which outlines
the airway, and the catheter as the grey strip on the axis ending at the
tip. The patient's right bronchus is to -y, i.e. **down** in the pictures.

**`LES_trachea-biro-4bar_speed-streamlines_animation.mp4`**
**`LES_trachea-biro-4bar_speed-streamlines_10ms.png`** (the last frame)

41 frames, t = 0 -> 10 ms (every 0.25 ms, the run's own writes), 6 fps,
2000x894. Instantaneous speed 0-40 m/s, Viridis, the ~300 m/s jet
saturated deliberately; black streamlines of the in-plane velocity seeded
across the plenum, the trachea and each bronchus. Window x = -25 .. 172 mm
(the inner plenum above the glottis to the bronchial outlets). It shows
air drawn in through the glottis from all round the plenum and carried
down the trachea at ~15-20 m/s (the entrained flow) around the catheter,
the jet striking the carina and splitting into both bronchi, with
recirculation on the outer wall of each. **As animation frames these are
0.25 ms apart** - many eddy turnovers - so the bronchial eddies change
completely from frame to frame; the slowly developing tracheal flow is
what reads as motion. Instantaneous field, not a mean.

**`LES_trachea-biro-4bar_vorticity_timeresolved_animation.mp4`**
**`LES_trachea-biro-4bar_vorticity_10.102ms.png`** (a representative frame)

100 frames at 15 fps, 1400x1416, 6.7 s. Out-of-plane vorticity,
+/-6e4 1/s diverging (blue and red = opposite senses of rotation) - the
same scale as the centred-LES and stenosis vorticity figures, so they
compare directly; the jet's own shear layer runs to ~6e5 and saturates.
Window x = 85 .. 172 mm, y = -32 .. 48 mm: the catheter tip, the jet, the
carina and both bronchi.

Like `LES_centred-4bar_vorticity_timeresolved_animation.mp4`, this is a
**separate short extension run**, not the main run's writes: restarted
from 10 ms and run to 10.2 ms writing no full fields, with only the z = 0
plane sampled (vorticity computed on the fly) every **2 us**. The eddy
turnover here is about bore / jet speed = 2 mm / 300 m/s ~ 7 us, so at
2 us the structures convect visibly between frames (checked on
consecutive frames) instead of flickering. 2 h on the M4 Max; the case's
controlDict was restored afterwards and no time directories added.

What it shows: the two shear layers leaving the catheter tip, rolling up
and breaking into eddies 20-30 mm downstream, and that turbulent jet
hitting the carina - most of it swept into the right main bronchus, the
straighter and wider of the two, a thinner sheet climbing the carina into
the left - with the eddies carried on down both bronchi. The flow is
**not** symmetric about the carina even though the jet is on the tracheal
axis: the right bronchus takes off at 30 deg against the left's 45 deg.

**Flows**, from the boundary patches, mean over 9-10 ms: jet 1.353 g/s
in; air drawn in from the plenum 3.95 g/s (top 1.04, sides 2.91); out
through the right main bronchus 4.46 g/s and the left 0.81 g/s - 85 %
right. These balance (5.30 in, 5.27 out), and the entrainment ratio,
bronchial outflow / jet flow, is **3.9**.

**The case's internal section monitors are wrong; don't quote them**
(`glottisFlow`, `trach50Flow`, `aboveTipFlow`, `belowTipFlow`,
`bronchRmidFlow`, `bronchLmidFlow`, found 2026-10-11). They summed the face
flux `phi` over each faceZone, but `rhoCentralFoam` deliberately marks its
`phi` unoriented, and OpenFOAM's `surfaceFieldValue` only applies a
faceZone's face-orientation flips to oriented fields. So 23-55 % of each
section's faces were added with the wrong sign. The patch flows above are
unaffected, since boundary faces always point out of the domain.

Recomputed correctly at 10 ms as the integral of rho U . dS over the same
sections, the flows are consistent:

| section | logged sum(phi), g/s | corrected, g/s |
|---|---|---|
| glottis | -0.76 | 4.03 |
| trachea at 50 mm | 2.00 | 3.74 |
| 5 mm above the tip | 2.00 | 3.91 |
| 15 mm below the tip | -0.70 | 5.18 |
| right mid-bronchus | 0.06 | 4.61 |
| left mid-bronchus | 0.12 | 1.09 |

Below the tip carries the above-tip flow plus the jet's 1.35 g/s, to within
0.1 g/s. These are single-instant values, so they match the outlet patches
(right 4.82, left 0.61 at that instant) only roughly; the 9-10 ms means
above are the figures to use. The jet-in-tube entrainment ratios earlier in
this file are not affected: `entrainment.sh` integrates rho U . dS over
outlet boundary faces and never sums `phi`.

# Trachea and bronchi: jet starting against auto-PEEP (added 2026-10-13, run in progress)

Case `trachLESpeep` (set-up `Trachea-jet-LES-PEEP`, README there): the
`trachLES` airway and Biro jet above, with three changes. The catheter is
withdrawn so its tip is **60 mm** below the glottis (75 mm above the
carina). Each bronchus ends in a lung reservoir at **+10 cmH2O** behind a
linear distal resistance (`fanPressure`), so the lungs empty passively at
the start, as at the end of the previous breath's expiration. The jet is
**off for 0-1 ms**, then its mass flow ramps linearly to the full
1.353 g/s over **1-6 ms**, and stays full to 15 ms. 7.25 M cells, 12 cores
of the M4 Max; the run is expected to finish about 19 Oct 2026. The
distal resistance acts only on flow out of the lungs, so once the jet
drives flow into them it meets no resistance there.

**`LES_trachea-biro-4bar-PEEP10_speed-streamlines_0-3.3ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_speed-streamlines_3.3ms.png`** (the last frame)

**Partial - the first 3.31 ms of 15 ms**, to be replaced when the run
finishes. 331 frames, one every 10 us (the run's z = 0 plane samples, not
its full writes), 30 fps, 11 s, 2000x894. Same view and window as the
`trachLES` animation, with the same black streamlines, but the colour is
**signed speed, -20 .. +20 m/s: blue = flowing towards the mouth, red =
towards the lungs**, white = still. The value is the speed |U|, its sign
that of U along the local airway axis: the tracheal axis above
carina - 10 mm, beyond that the axis of whichever main bronchus the point
is in. In the plenum "towards the lungs" means towards the glottis (+x).
The map is steep near zero - pale at 1.5 m/s, full colour at 6 m/s,
darkening to 20 m/s - so that the 2-6 m/s expiratory flow is clearly
blue; the colour bar is linear in m/s, so it shows that steepness. The jet
core (up to ~160 m/s at 3.3 ms, ~300 m/s at full flow) saturates dark red
deliberately. (Replaced the same day: the first version was plain speed,
0-20 m/s Viridis, which did not show direction.)

**`LES_trachea-biro-4bar-PEEP10_speed-magnitude-streamlines_0-3.3ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_speed-magnitude-streamlines_3.3ms.png`** (the last frame)

That first version, kept alongside at the user's request: the same 331
frames, view and streamlines, coloured by **speed |U|, 0-20 m/s,
Viridis** (dark purple still, yellow at 20 m/s and above), with no
direction shown. It shows the same features - the starting vortex ring,
the jet about 50 mm long by 3.3 ms, the expiratory flow parting round it -
but the 2-6 m/s expiration only as dark blue-green, and backflow cannot be
told from forward flow. Also partial, to be replaced when the run finishes.

What it shows: for the first millisecond the lungs empty, the flow
building up both bronchi and the trachea and leaving through the glottis
into the plenum (about 0.95 g/s, ~0.8 L/s, split 57/43 right/left). From
about 1.6 ms the jet appears at the tip as a small mushroom-shaped
starting vortex ring and grows, about 50 mm long by 3.3 ms with a
rolled-up vortex at its head whose inner side runs dark blue - air carried
back up beside the jet. The expiratory flow parts round it and carries on
up the trachea, blue throughout. Outside the glottis the air leaving the
trachea draws plenum air in beside it along the plenum wall (the pale red
patches at the glottis corners). By 3.3 ms (jet at 46 % of full flow) **no flow has reversed**:
from the cutting-plane monitors, every gram of jet gas so far leaves
through the glottis (outflow above the tip 1.40 g/s = flow from below the
tip 0.77 g/s + jet 0.62 g/s), while the jet's back-pressure has cut the
lungs' outflow from 0.97 to 0.77 g/s and raised the carina and outlet
pressures from about 2 to 3.5 cmH2O.

**`LES_trachea-biro-4bar-PEEP10_vorticity_0-3.3ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_vorticity_3.3ms.png`** (the last frame)

Also **partial**, the same 331 frames (every 10 us, 30 fps, 11 s,
2000x894) and the same window as the speed animation. Out-of-plane
vorticity, **+/-2e4 1/s** diverging (blue and red = opposite senses of
rotation) - a third of the +/-6e4 used for `trachLES` and the other
vorticity figures, so these do **not** compare directly with them. At
+/-6e4 the 0-1 ms expiration showed nothing at all, and at +/-1e4 the jet
became two solid bars; +/-2e4 shows both. The jet's shear layers reach
well beyond the scale and saturate.

What it shows: during expiration, the boundary layers on every wall
(opposite colours on opposite walls, the flow running towards the mouth)
and a weak separated region where the flow leaves the glottis into the
plenum. From about 1.6 ms the jet's two shear layers leave the catheter
tip and roll up into a starting vortex ring at its head, which moves down
the trachea as the jet strengthens, about 70 mm from the glottis by 2 ms
and near the start of the carina's divergence by 3.3 ms. By 3.3 ms the
shear layers have begun to wave - the first sign of transition - but the
jet is still laminar-looking and has not reached the carina.

Flows here are from the `*PlaneFlow` cutting-plane monitors
(`areaNormalIntegrate`), not the faceZone `sum(phi)` monitors, which are
wrong in `rhoCentralFoam` (see the `trachLES` section).

# Trachea and bronchi: jet starting against auto-PEEP: 0-5.4 ms (added 2026-10-14, run in progress)

Folder `LES_trachea-biro-4bar-PEEP10_0-5.4ms/`. The same `trachLESpeep` run
and the same three animations as in `LES_trachea-biro-4bar-PEEP10/` (see the
section above for the set-up, colour scales and view), re-made from all the
z = 0 slices to 5.44 ms (37 % of the 15 ms run): 544 frames, one every
10 us, 30 fps, 18 s, 2000x894. Still **partial**; the full run is due about
19 Oct 2026. The 0-3.3 ms versions are kept in their own folder.

**`LES_trachea-biro-4bar-PEEP10_speed-streamlines_0-5.4ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_speed-streamlines_5.4ms.png`** (the last frame)
Signed speed, -20 .. +20 m/s, blue towards the mouth, red towards the lungs,
with streamlines.

**`LES_trachea-biro-4bar-PEEP10_speed-magnitude-streamlines_0-5.4ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_speed-magnitude-streamlines_5.4ms.png`** (the last frame)
Speed |U|, 0-20 m/s, Viridis, with streamlines (no direction).

**`LES_trachea-biro-4bar-PEEP10_vorticity_0-5.4ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_vorticity_5.4ms.png`** (the last frame)
Out-of-plane vorticity, +/-2e4 1/s, as in the 0-3.3 ms version.

What the extra 2 ms show (jet at 89 % of full flow, 1.20 g/s, by 5.44 ms):
the jet's head reaches the carina at about 4 ms. Its shear layers, smooth
for the first ~50 mm below the tip, break down into small-scale turbulence
in the last ~25 mm above the carina, and the turbulent jet spreads into
both main bronchi, with large recirculating eddies in the right one. The
trachea above the jet stays blue throughout: **every gram of jet gas is
still leaving through the glottis** (glottis outflow 1.22 g/s against the
jet's 1.20 g/s at 5.44 ms). What has changed is below the tip. The lungs'
outflow, 0.97 g/s at the start of the ramp, falls steadily as the jet's
back-pressure builds, and **the net flow below the tip reverses at
5.42 ms**. The right main bronchus reversed first, at 5.32 ms (+0.07 g/s
into the lung by 5.44 ms); the left is still emptying (-0.06 g/s). The
carina wall pressure has risen from about 1 cmH2O at 1 ms and 3.7 at
3.3 ms to **9.1 cmH2O** at 5.44 ms, and the right outlet is at 10.0,
the lung reservoir's own +10 cmH2O, so the right lung has stopped emptying.
Flows are from the `*PlaneFlow` cutting-plane monitors.

# Trachea and bronchi: jet starting against auto-PEEP: 0-9.85 ms (added 2026-10-16, run in progress)

Folder `LES_trachea-biro-4bar-PEEP10_0-9.85ms/`. The same `trachLESpeep` run
and the same three animations as in the two sections above (set-up, colour
scales and view as there), re-made from all the z = 0 slices to 9.85 ms (66 %
of the 15 ms run): 985 frames, one every 10 us, 30 fps, 33 s, 2000x894. Still
**partial**; the full run is due about 19 Oct 2026. The 0-3.3 and 0-5.4 ms
versions are kept in their own folders.

**`LES_trachea-biro-4bar-PEEP10_speed-streamlines_0-9.85ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_speed-streamlines_9.85ms.png`** (the last frame)
Signed speed, -20 .. +20 m/s, blue towards the mouth, red towards the lungs,
with streamlines.

**`LES_trachea-biro-4bar-PEEP10_speed-magnitude-streamlines_0-9.85ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_speed-magnitude-streamlines_9.85ms.png`** (the last frame)
Speed |U|, 0-20 m/s, Viridis, with streamlines (no direction).

**`LES_trachea-biro-4bar-PEEP10_vorticity_0-9.85ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_vorticity_9.85ms.png`** (the last frame)
Out-of-plane vorticity, +/-2e4 1/s.

What the extra 4.4 ms show. The jet reaches its full 1.35 g/s at 6 ms (end
of the ramp). The lungs stop emptying and start filling: the right main
bronchus reversed at 5.3 ms, the left wavers from 5.6 ms and fills steadily
from 6.6 ms. **The glottis flow reverses at about 7.05 ms** (a few zero
crossings, inward for good from 7.4 ms): from then on the jet entrains room
air through the glottis instead of spilling gas out of it, and the trachea
above the tip turns red. Two large eddies sit in the plenum either side of
the catheter, feeding the inflow. Flows (g/s, + towards the lungs, 50-sample
means of the `*PlaneFlow` monitors) and carina wall pressure (cmH2O):

| t (ms) | glottis | below tip | R bronchus | L bronchus | carina |
|---|---|---|---|---|---|
| 5.44 | -1.22 | +0.03 | +0.07 | -0.07 | 9.3 |
| 7.00 | -0.02 | +1.04 | +0.83 | +0.20 | 11.9 |
| 8.50 | +0.74 | +2.31 | +1.69 | +0.50 | 11.9 |
| 9.85 | +1.63 | +3.23 | +2.07 | +0.83 | 11.4 |

At 9.85 ms the flow down the trachea below the tip is 2.4 times the jet's,
and the air drawn in through the glottis (1.6 g/s) exceeds the jet itself;
the right lung takes about 70 % of it. The turbulent jet breaks down above the
carina, and the carina pressure fluctuates between about 8 and 14 cmH2O
(one brief 22.7 cmH2O peak at 8.2 ms), above the +10 cmH2O auto-PEEP. The
inflow is helped by the outlet model: the fanPressure resistance acts on
flow out of the lungs only, so filling them meets no resistance beyond the
reservoir's +10 cmH2O.

# Trachea and bronchi: jet starting against auto-PEEP: complete run, 0-15 ms (added 2026-10-20)

Folder `LES_trachea-biro-4bar-PEEP10_0-15ms/`. The finished `trachLESpeep`
run (ended 19 Oct 2026 after 7 days 23 hours on the mac): the same three
animations as in the sections above (set-up, colour scales and view as
there), now from all 1500 z = 0 slices, 0-15 ms, one every 10 us, 30 fps,
50 s, 2000x894. These supersede the partial 0-3.3, 0-5.4 and 0-9.85 ms
versions, which are kept in their own folders.

**`LES_trachea-biro-4bar-PEEP10_speed-streamlines_0-15ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_speed-streamlines_15ms.png`** (the last frame)
Signed speed, -20 .. +20 m/s, blue towards the mouth, red towards the lungs,
with streamlines.

**`LES_trachea-biro-4bar-PEEP10_speed-magnitude-streamlines_0-15ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_speed-magnitude-streamlines_15ms.png`** (the last frame)
Speed |U|, 0-20 m/s, Viridis, with streamlines (no direction).

**`LES_trachea-biro-4bar-PEEP10_vorticity_0-15ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_vorticity_15ms.png`** (the last frame)
Out-of-plane vorticity, +/-2e4 1/s.

The whole run in brief. 0-1 ms: jet off, passive expiration against the
+10 cmH2O auto-PEEP. 1-6 ms: the jet ramps up to 1.35 g/s; the right main
bronchus reverses at 5.3 ms and the left fills steadily from 6.6 ms. The
glottis flow reverses at about 7.05 ms (inward for good from 7.4 ms). From
then to the end the jet entrains room air through the glottis and drives it
into both lungs, and that flow is **still rising at 15 ms**: the run ends
before a steady state. Flows (g/s, + towards the lungs, 50-sample means of
the `*PlaneFlow` monitors; 1 g/s of air is about 0.83 L/s) and carina wall
pressure (cmH2O):

| t (ms) | glottis | below tip | R bronchus | L bronchus | carina |
|---|---|---|---|---|---|
| 9.85 | +1.63 | +3.23 | +2.07 | +0.83 | 11.4 |
| 11.0 | +2.28 | +3.54 | +2.68 | +0.94 | 5.3 |
| 12.0 | +2.63 | +3.94 | +2.56 | +1.38 | 4.0 |
| 13.0 | +2.92 | +4.25 | +2.54 | +1.79 | 6.9 |
| 14.0 | +3.18 | +4.50 | +2.78 | +1.74 | 13.0 |
| 15.0 | +3.44 | +4.63 | +3.44 | +1.31 | 11.7 |

Over the last 5 ms (10-15 ms) the flow down the trachea below the tip
averages 4.07 g/s, **3.0 times the jet's 1.35 g/s**, and the lungs take the
same; about two-thirds goes to the right lung (2.7 against 1.4 g/s). By
15 ms the air drawn in through the glottis (3.4 g/s) is 2.5 times the jet.
The carina pressure averages 10.5 cmH2O over 10-15 ms but swings with the
large eddies of the broken-down jet: 4.3-18.2 cmH2O (5-95 %), dipping to
0.3 cmH2O around 11-12.7 ms and peaking at 23.8 cmH2O at 14.3 ms. As noted
above, the inflow is helped by the outlet model (no resistance to filling
beyond the reservoir's +10 cmH2O).

## Pressure field and entrainment over the last 1 ms (added 2026-10-20)

**`LES_trachea-biro-4bar-PEEP10_pressure_0-15ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10_pressure_15ms.png`** (the last frame)
Pressure on the same z = 0 plane and view, from the same 1500 slices (30 fps,
50 s, 2000x894): gauge pressure p - 1 atm in cmH2O, -20 .. +20 on a linear
diverging scale (red above atmospheric, blue below, white at 1 atm), no
streamlines. The jet's shock cells and the low-pressure cores of the eddies
it sheds reach well past +/-20 cmH2O and are saturated on purpose, so that
the airway pressures read off the bar. Once the jet is on, the trachea above
the tip sits a few cmH2O **below** atmospheric (about -2 to -6 cmH2O between
20 and 55 mm from the glottis at 15 ms). That suction draws room air in
through the glottis. The bronchi sit at about +5 to +15 cmH2O, which pushes
the gas on into the lungs against the +10 cmH2O reservoir.

**Entrainment over the last 1 ms (14-15 ms)**, time-averaged over all 2465
time steps of the `*PlaneFlow` and outlet monitors:

| | g/s | ratio to jet |
|---|---|---|
| jet (`jetInlet`) | 1.353 | 1 |
| in through the glottis | 3.28 | 2.42 |
| trachea just above the catheter tip | 3.27 | 2.42 |
| trachea below the tip (jet + entrained) | 4.62 | 3.42 |
| R main bronchus / L main bronchus | 3.13 / 1.47 | 2.31 / 1.09 |
| both lung outlets | 4.60 | 3.40 |

So the **entrainment ratio** (entrained flow / jet flow) is **2.4** over the
last 1 ms: for every gram of jet gas, 2.4 g of room air is drawn in, and
3.4 times the jet's flow goes down the trachea into the lungs. Mass balances
to under 1 % (glottis = above tip; above tip + jet = below tip = lungs). The
model has a single gas, so the ratio by volume is the same: about 2.7 L/s of
room air entrained against 1.1 L/s of jet. Over 10-15 ms the ratio is 2.0,
and it rises through the last 1 ms (glottis inflow 3.23 g/s at 14.0-14.25 ms,
3.39 g/s at 14.75-15 ms), so 2.4 is not a steady-state value. Carina wall
pressure over 14-15 ms: mean 13.7 cmH2O, 7.7-20.1 (5-95 %), peak 23.8 cmH2O
at 14.3 ms.

# Venturi 40 % oxygen valve in room air (added 2026-10-15)

Folder `RANS_venturi40-valve-10Lmin-O2/`. Not a ventilation case: a
representative model of a 40 % Venturi oxygen-mask valve, built and run on the
p620 (`~/OpenFOAM-cases/Venturi-40-RANS/room`). No manufacturer's geometry is
published, so the layout follows the user's description of the valves in use:
a 1.5 mm O2 jet bore ending 15 mm inside the valve, a cone round the jet pipe
from ~2 mm clearance out to the connector, two side windows with struts
(modelled axisymmetric as one 3 mm slot right round, 179 mm2), and a 19 mm
connector going straight into the mask with **no throat or diffuser**.
The valve stands in still air with nothing attached to its outlet.

Set-up: 10 L/min O2 (94 m/s plug flow, Mach 0.28, run incompressible),
simpleFoam + kOmegaSST, 2.5 deg wedge, 43.5k cells, converged by iteration
1000 of 5000. O2 is a passive scalar s (Sc 0.74, Sc_t 0.7); FiO2 = 0.21 + 0.79 s.
The O2/air density difference is ignored. No mesh-independence check yet.

**`RANS_venturi40-valve-10Lmin-O2_geometry-cutaway.png`**
The modelled valve, cut away: jet pipe (grey), inlet cone, windows, connector.

**`RANS_venturi40-valve-10Lmin-O2_speed-streamlines_to150mm.png`**
Speed on a log scale (0.05 - 100 m/s, Viridis) with white streamlines, from
55 mm behind to 155 mm beyond the valve outlet (x = 0 at the outlet; the
picture is the axisymmetric plane mirrored about the axis). Room air comes in
over the outside of the cone into the windows, and the whole room around the
free jet drifts towards it.

**`RANS_venturi40-valve-10Lmin-O2_O2-fraction_to150mm.png`**
O2 fraction, 0.21 - 0.45 (Inferno), same view.

**`RANS_venturi40-valve-10Lmin-O2_speed-streamlines_valve.png`**
**`RANS_venturi40-valve-10Lmin-O2_O2-fraction_valve.png`**
Close-ups of the valve (-40 to +25 mm), speed as above and O2 fraction
0.21 - 1.0. A recirculating vortex sits in the cone below the jet tip and
another along the connector wall; room air flows back into the open outlet
round its rim.

**`RANS_venturi40-valve-10Lmin-O2_centreline-and-jet-flow.png`**
Left: centreline speed and O2 fraction against distance from the outlet.
Right: jet flow (cells moving faster than 5 % of the centreline speed) and
its mean O2 fraction from 0 to 150 mm.

Results (`..._flows.json`; centreline samples in `..._centreline.csv`,
geometry parameters in `..._geometry-params.json`, mm):

| Through the valve | Flow (L/min) | Air:O2 | FiO2 |
|---|---|---|---|
| Net through the connector (O2 + air drawn in by the windows) | **26.2** | **1.62** | **0.51** |
| Leaving the outlet | **40.0** | 3.0 | **0.41** |
| Room air flowing back into the outlet round its rim | 13.8 | | |

The net figure is O2 plus window air only. The connector is short and open, the jet
has not filled the 19 mm bore by the outlet, so room air runs back in along
the wall, is caught by the jet and goes out again; counting it gives 40 L/min
at FiO2 0.41, close to the label (40 %, ~40 L/min). On a patient that
back-flow would come from the mask, so the inspired figure lies between the
two. FiO2 from the O2 flux and from flow balance agree (0.512 / 0.512), and
all 10 L/min of O2 leaves through the outlet.

| Distance from outlet (mm) | 0 | 10 | 25 | 50 | 75 | 100 | 125 | 150 |
|---|---|---|---|---|---|---|---|---|
| Jet flow (L/min) | 40 | 64 | 100 | 162 | 223 | 286 | 345 | 402 |
| Mean FiO2 of the jet | 0.41 | 0.33 | 0.29 | 0.26 | 0.25 | 0.24 | 0.23 | 0.23 |
| Centreline speed (m/s) | 45 | 27 | 17 | 10 | 7.4 | 5.8 | 4.8 | 4.1 |

With nothing on the outlet the free jet keeps entraining, and by 50 mm it is
almost room air. Limitations: axisymmetric (the two windows are one slot),
no mask or back-pressure (which reduces entrainment in use), incompressible,
single mesh.

# Venturi 40 % valve on a Hudson-style mask, tidal breathing (added 2026-10-16)

Folder `RANS_venturi40-hudson-mask-tidal400x12/`. The valve of the previous
section fitted to a representative Hudson-style face mask on a parametric adult
face, with the patient breathing 400 mL at 12/min (I:E 1:2, half-sine flow,
nose and mouth together). Run on the p620
(`~/OpenFOAM-cases/Venturi-40-RANS/mask`), two breaths from t = 1 s to 11 s.

Set-up, all representative rather than measured:
- **Face and mask**: face, nose (two nostrils), mouth slot and chin built from
  blended ellipsoids; the mask is a zero-thickness shell offset from a muzzle
  envelope, 173 mL inside, a "typical loose fit" with a 3 mm gap over the nose
  bridge and the rim sealed elsewhere, and two 12 mm side holes at
  (+-38, 0) mm. Valve connector (19 mm) enters below the mouth, angled up
  towards the face.
- **Valve**: not meshed. The connector face is a mapped inlet carrying the
  room run's outlet profile (U, k, omega, O2 fraction), including its back-flow
  ring, so 29.4 L/min goes into the mask whatever the patient does. Its O2
  flux is held at the 10 L/min supply.
- **Breathing**: the airway (nostrils + mouth, 220 mm2) has a table flow;
  breathed-out gas carries the previous breath's inspired O2 less the uptake
  and 4.2 % CO2.
- pimpleFoam, kOmegaSST, 890k cells (snappyHexMesh), fixed 1 ms step with
  converged outer iterations (transient-SIMPLE), O2 (s) and CO2 (c) as passive
  scalars, upwind. Room boundaries open at 1 atm. No mesh-independence check.

**`..._geometry-3quarter.png`**, **`..._geometry-side.png`**
The face (skin), airway openings (red), mask (translucent blue), valve
connector (green inlet, grey wall).

**`..._breaths.png`**
Airway flow (+ = in) and the valve's net flow into the mask; instantaneous
inspired O2 fraction with each breath's flow-weighted mean; inspired CO2 %.

**`..._animation.mp4`** (20 s, 10 frames/s, one frame per 0.05 s, t = 1-11 s)
**`..._frame-6.80s-peak-inspiration.png`**, **`..._frame-9.30s-peak-expiration.png`**
Four panels: O2 fraction (0.21-0.55, white to dark red) and speed (log scale)
on the mid-line plane, seen from the patient's right; O2 fraction on the
horizontal plane through the side holes, from above (face up the screen); and
the airway chart. On the chart the flat red line during expiration is the
imposed exhaled O2, not a result.

**`..._animation-CO2.mp4`** (20 s, 10 frames/s, one frame per 0.05 s, t = 1-11 s)
The same layout for CO2: CO2 % on the mid-line plane (log scale, 0.01-4.2 %,
white below 0.01 %), O2 fraction on the mid-line for comparison, CO2 on the
side-hole plane, and an airway chart of flow and CO2 only. Breathed-out gas is
diluted to well under 1 % in the mask and spills out through the side holes
and under the chin; the valve flow flushes the mask in the expiratory pause,
so 0.3 s into the next breath it is at about 0.05 %. On the chart the flat
line during expiration is the imposed exhaled 4.2 %, not a result.

Results (`..._breaths.json`; airway time series in `..._airway.csv`):

| Breath | Breathed in (mL) | Breathed out (mL) | Mean inspired FiO2 | Mean inspired CO2 |
|---|---|---|---|---|
| 1 (1-6 s) | 400 | 400 | **0.337** | 0 |
| 2 (6-11 s) | 400 | 400 | **0.337** | 0.02 % |

Inspired O2 starts each breath high (0.38, then 0.41 on breath 2) from O2 that
collected in the mask during expiration, falls to 0.325 at peak inspiratory
flow (22.6 L/min), when the side holes let in room air, and recovers to 0.38 as
flow ends. Both breaths give the same mean, so the run is periodic. The patient
gets 0.34 against 0.41 leaving the valve in still air and 0.51 for its net
O2 + window air. CO2 rebreathing is negligible: breath 2 starts at 1.7 % from
gas left in the mask and airway and is clear within ~0.3 s.

Limitations: the valve's output is imposed, so mask back-pressure cannot
change its entrainment; one face and fit; incompressible, O2/air density
difference ignored; single mesh; two breaths only.

# JetVent bench rig: Biro catheter at 3 bar into the flow-sensor rig (added 2026-10-20)

Folder `RANS_bench-rig-biro-3bar-SFM3300/`. A steady RANS model of the bench
rig used for the JetVent entrainment measurements, built to find out why the
bench gave an entrainment ratio of 0.79 for the Biro catheter at 3 bar while
the trachea LES gave 2.4. Run on the p620 (`~/OpenFOAM-cases/JetVent-bench-RANS`,
fleet job `benchRig`).

The rig (Intersurgical adult breathing-system parts): the long arm of a 15 mm
ID T-connector pushed into 15 cm of 22 mm ID corrugated tube; the catheter
through a cap sealing the T's inlet, tip 5 cm in; room air entrained through
the T's 15 mm side limb; a straight 15 mm connector at the far end carrying
the Sensirion SFM3300-AW flow sensor, which measured the total flow. The T's
run length (70 mm), limb position and length (at 30 mm, 35 mm long), how far
the joints push in (15 mm) and the connector length (40 mm) were assumed, not
measured.

**`..._geometry-section.png`** The modelled rig on the z = 0 plane, labelled.

Set-up: simpleFoam + kOmegaSST, half model (symmetry plane z = 0), 1.01 M
cells (snappyHexMesh), 4000 iterations per case; flows flat to < 1 % over the
last 3000. The jet is an incompressible air jet with the O2 jet's mass flow
(1.353 g/s = 61 L/min O2) and momentum flux (0.375 N): 2.27 mm bore at
277 m/s. The SFM3300-AW is a Darcy-Forchheimer porous zone in its 11.25 mm
channel, fitted to the datasheet pressure-drop curve. Corrugations modelled
smooth. No mesh-independence check.

Four cases:
- **typ** - sensor at the datasheet typical pressure drop (the bench as built)
- **max** - sensor at the datasheet maximum drop
- **nomesh** - the sensor's channel only, no flow-straightening screens
- **stall** - outlet blocked (porosity x 10^4): the jet's stall pressure

**`..._speed-streamlines_typ.png`, `_max.png`, `_nomesh.png`, `_stall.png`**
(and **`_all.png`**, the four stacked in that order)
Speed |U| on the z = 0 plane, Viridis 0-30 m/s (the ~280 m/s jet saturated
deliberately), with black streamlines of the in-plane velocity. Grey is the
rig walls; the room air round the rig is part of the model, so it is coloured
too. With the sensor in place the jet stays a narrow core through the T and
spreads across the 22 mm tube within 3-4 cm, with a large separation eddy on
each side where the 15 mm bore steps up to 22 mm. Beyond that the tube flow is
slow (5-6 m/s) and mixed, speeding up through the connector to ~23 m/s in the
sensor channel. Air comes down the side limb as an even stream. Without the
screens the limb stream and the channel (~30 m/s) are visibly faster. With the
outlet blocked the jet still mixes in the first few centimetres, the tube
beyond is stagnant, and the whole jet flow turns back out through the limb.

Results (`..._results.txt`, `..._results.json`; flows air-equivalent, as the
SFM3300 reads; ratio = entrained air / 61 L/min O2, the bench's definition):

| Case | Total at sensor (L/min) | Entrained (L/min) | Ratio | Pressure ahead of sensor (cmH2O) | Sensor drop, model / datasheet (cmH2O) | O2 % fully mixed |
|---|---|---|---|---|---|---|
| typ | 136.5 | 69.0 | **1.13** | 9.6 | 9.5 / 7.0 | 58 |
| max | 123.6 | 56.1 | **0.92** | 10.3 | 10.2 / 8.1 | 62 |
| nomesh | 190.2 | 122.8 | **2.01** | 6.3 | 6.2 / - | 47 |
| stall | 0 | - | - | 15.7 (stall) | - | - |
| bench | 109 | 48 | **0.79** | - | - | 65 |

Conclusion: the flow sensor is the main reason the bench entrainment is low.
The jet can only build ~10-16 cmH2O, and the sensor's screens use up most of
it, halving the entrainment (2.01 without screens, against 1.13 with); without
them the rig approaches the LES's 2.4. The rest of the gap to the bench's 0.79
is within the model's and the set-up's uncertainties:
- the modelled sensor is ~35 % more resistive than its datasheet curve (its
  geometric loss came out at ~1 channel velocity head, not the 0.32 allowed),
  which if corrected would raise the model's ratio;
- the stall pressure here is 15.7 cmH2O against the bench's 12 (measured into
  22 mm tube rather than with the tip in the 15 mm T bore, so not like for
  like), hinting that the equivalent jet may push harder than the real one;
- corrugations modelled smooth, assumed T-piece and connector dimensions,
  single mesh.

O2 % assumes full mixing of 61 L/min O2 with the entrained air; the model's
passive O2 tracer had not converged by 4000 iterations and is not used.

# Lindholm laryngoscope with jet injection cannula: approximate geometry (added 2026-10-20)

Folder `GEOM_lindholm-15cm-jet-cannula/`. Geometry only, no flow yet: an
approximate CAD model of a Karl Storz LINDHOLM operating laryngoscope, 15 cm
adult (8587A), with its jet-ventilation injection cannula (8587K), built for
CFD (`~/OpenFOAM-cases/Lindholm-jet/geom`, `gen_geom.py` -> gmsh). Units mm.
Axes: x along the scope from the mouth (x = 0) to the distal tip; y anterior
(the handle side, up in a supine patient); z to the surgeon's right.

Published (Storz product pages and instrument-set PDF, Pilling/Teleflex
Lindholm-style datasheet, University of Iowa tray list, GUDID; the cannula
bore from the user's JetVent bench data):
- length 150 mm; inside 39 x 24 mm (W x H) at the mouth, 18 mm at the distal end
  (18 x 21 mm ID, 19 x 23 mm OD per the Iowa list);
- injection cannula 8587K, working length 8.5 cm; bore 2.0 mm with a 45 deg bend.

Assumed (judged from photographs; no drawing is published):
- cross-section a near-flat-topped D at the mouth becoming an oval distally,
  tapering through 36.5 x 23.5 (10 mm), 30.5 x 22.5 (40 mm), 24.5 x 21.5
  (80 mm), 20.5 x 21 (110 mm) to 18 x 21 mm; wall 1.0 mm;
- distal 40 mm bent 12 deg anteriorly (two 6 deg mitres, leaving < 0.3 mm
  steps in the wall); tip bevelled 20 deg, anterior lip longer;
- cannula 3.0 mm OD, straight along the upper wall on the surgeon's left
  (z = -11.7, y = 4 mm), tip 60 mm in - the middle of the tube - pointing
  along the scope axis; outside the mouth it bends 45 deg up towards the handle;
- light carrier a 4 mm rod along the upper wall on the surgeon's right, to
  100 mm (it partly obstructs the lumen; can be removed).

**`..._geometry_sections_labelled.png`** Side section on the mid-plane (the
cannula and light carrier cut on their own axes), plan section at the
cannula's height, and cross-sections at x = 1, 40, 59, 100 and 140 mm seen
from the mouth, labelled with the dimensions above.

**`..._geometry_3q.png`** The model whole, from the mouth end; cannula red,
light carrier yellow.

**`..._geometry_3q_cutaway.png`** The same with half the scope cut away on
the mid-plane, showing the cannula and light carrier inside.

**`..._geometry_top.png`** Seen from anterior: the taper from 39 to 18 mm.

**`..._geometry_from_mouth.png`** Looking down the scope from the mouth.

`..._params.json` holds every dimension; `..._scope.stl`, `_needle.stl`,
`_light.stl` are the surfaces (mm).

Most uncertain, and what jet entrainment will depend on most: where the
cannula tip sits and which way it points, which side it is on (Storz's
"left-hand side" for its other scopes, read as the surgeon's left), and the
cross-section along the tube.

# Lindholm laryngoscope jet coupled to the trachea: RANS at 3 bar (added 2026-10-21)

Folder `RANS_lindholm-trachea-gap3mm-tilt10/`. A steady RANS model (simpleFoam,
k-omega SST, 1.6 M cells) of the approximate Lindholm 15 cm + 8587K injection
cannula (`GEOM_lindholm-15cm-jet-cannula/`) loosely coupled to the trachea
model: the trachea's glottic plane 3 mm beyond the nearest point of the scope
tip, its axis tilted 10 deg posteriorly (downwards) relative to the scope.
The glottic floor is a plate across the domain with the 17.6 mm glottic hole;
everything outside the scope and trachea is room/pharynx at 1 atm, and both
bronchi open to atmosphere. Run on the p620 (`~/OpenFOAM-cases/Lindholm-jet`,
fleet job `lindholmTrach`, 4000 iterations, flows converged to < 0.1 %).

The jet: 68.4 L/min O2 at 3 bar through the 2.0 mm bore, choked at the exit,
modelled as an incompressible jet with the same mass flow and momentum flux
(2.31 mm, 301 m/s; 75.6 L/min air-equivalent). A passive tracer marks jet gas.

Results (`..._results.txt`):

| | L/min |
|---|---|
| jet (air-equivalent) | 75.6 |
| drawn in at the scope's mouth | 378 |
| scope lumen at 80 / 135 mm | 431 / 404 |
| trachea | 464 (right 263, left 200 bronchus) |
| air entrained into the trachea | 388 - ratio 5.7 to the O2 flow |
| net inflow through the gap | 59 |

85 % of the jet gas reaches the lungs (15 % escapes back through the gap and
mouth); the gas entering the lungs is 31.8 % O2. Static pressure 10 mm down
the trachea is -2.9 cmH2O, in a stream of ~30 m/s (dynamic pressure ~5.5).

This is the free-flow upper bound of entrainment: there is no lung load, so
no pressure builds to oppose it (the bench rig, discharging through its flow
sensor, gave 1.1 for the Biro). The scope geometry is assumed, and there is
no mesh-independence check.

Speed figures: |U| in Viridis 0-40 m/s (the jet, ~300 m/s, saturated
deliberately) with black streamlines of the in-plane velocity; walls grey.

**`..._speed-streamlines_mid.png`** Mid-plane z = 0. Air is drawn in at the
mouth from all round, including back round the scope's proximal rim, down
the lumen at 10-15 m/s, across the gap and into the trachea, where the fast
core lies along the anterior wall.

**`..._speed-streamlines_jet.png`** The plane through the cannula axis
(z = -11.7 mm, surgeon's left): the jet leaves the tip at 60 mm and runs
along the scope wall to the tip; at the gap room air is pulled in sideways
between the scope and the glottic plate.

**`..._speed-streamlines_plan.png`** Plan at the cannula height (y = 4 mm),
seen from anterior, surgeon's right down: the jet stays against the left
wall and enters the trachea off-axis, so the tracheal flow is skewed to that
side; the lumen flow is slow past the light carrier on the right.

**`..._speed-streamlines_all.png`** The three stacked.

**`..._geometry_3d.png`** The CFD surfaces from above the mouth end, on the
surgeon's left: scope grey, cannula red, light carrier yellow, the glottic
floor as a translucent ring round the gap, trachea and bronchi blue.

**`..._geometry_sections_labelled.png`** Side section (mid-plane), plan at the
glottis height, and a close-up of the 3 mm gap and the 10 deg tilt.

`..._params.json` holds the coupling (glottis centre, trachea axis, gap,
tilt, jet size); `..._results.json` the numbers above.

# Lindholm laryngoscope jet coupled to the trachea: LES at 3 bar, in progress (added 2026-10-22)

Folder `LES_lindholm-trachea-gap3mm-tilt10/`. A large-eddy simulation of the
same coupled case as `RANS_lindholm-trachea-gap3mm-tilt10/` (scope + 8587K
cannula, glottic plane 3 mm beyond the scope tip, trachea tilted 10 deg),
running on the p620 (`~/OpenFOAM-cases/Lindholm-jet-LES`, fleet job
`lindholmLES`, 16 ranks, started 2026-10-21, expected to finish ~26 Oct).
pimpleFoam with the WALE sub-grid model, 3.69 M cells, adaptive time step
(~3e-7 s, Courant 0.8). Differences from the RANS:

- The supersonic jet region is not modelled: the cannula tip carries the
  same incompressible momentum-equivalent jet (2.31 mm at 301 m/s, the mass
  flow and momentum of 68.4 L/min O2), with no shock cells; its near field
  is meshed at ~0.19 mm.
- The room is shrunk to a pharynx-sized block round the scope, x -20..175,
  y -28..30, z -30..30 mm, open at 1 atm on five faces and closed at the
  larynx end by the glottic floor plate.
- 25 ms spin-up from rest, then time-averaging 25-60 ms. The results are in
  the section "Lindholm laryngoscope jet coupled to the trachea: LES at 3 bar,
  results" further down (added 2026-10-27).

**`..._speed-streamlines_jet_t13.5ms.png`** One instant, t = 13.5 ms (still
in the spin-up, not an average), on the plane through the cannula axis
(z = -11.7 mm, surgeon's left). |U| in Viridis 0-40 m/s (the jet saturated
deliberately) with black streamlines of the in-plane velocity; walls grey.
The scope tapers, so its side wall crosses this plane at about x = 100 mm
and the section closes there; beyond it the plane is in the pharynx. The
jet leaves the tip at 60 mm with an already ragged, turbulent edge (which
the RANS cannot show). Air is drawn in at the mouth both into the scope,
down either side of the cannula at 10-20 m/s, and round its outside; there
is a small recirculation inside the lower lip. Along the glottic floor
plate a thin fast layer carries pharyngeal air towards the glottic opening
(off this plane) through the 3 mm gap. The view stops at the glottic floor:
beyond it the airway does not cross this plane.

**`..._speed-streamlines_mid_t13.5ms.png`** The same instant on the
mid-plane z = 0. Air is drawn in at the mouth from all round, including back
round the scope's rim, with small eddies just inside both lips, and runs down
the lumen as an even stream of about 15 m/s. Over the last 20 mm of the scope
the jet arrives from the left side (out of this plane) and the flow breaks
into eddies, with a vortex at the 3 mm gap. In the trachea the flow is fast
(> 30 m/s) and turbulent; its fast core lies along the anterior (upper) wall
at first, as in the RANS, then fills the tube.

**`..._speed-streamlines_plan_t13.5ms.png`** The same instant on the plan at
the cannula height (y = 4 mm), seen from anterior, surgeon's right at the
bottom. The jet leaves the cannula at 60 mm and stays against the scope's
left wall to the tip, crosses the gap and enters the trachea on the left.
Past the end of the light carrier (~100 mm, bottom) it mixes with the slower
air from the right side of the lumen; this mixing zone, all eddies, is where
the LES differs most from the RANS's smooth picture. Outside the scope the
pharyngeal air is slow and circulates gently toward the mouth rim and the
glottic floor.

# Trachea and bronchi: jet against auto-PEEP, following the gases: in progress (added 2026-10-25)

Folder `LES_trachea-biro-4bar-PEEP10-gases/`. A repeat of the auto-PEEP run
(`LES_trachea-biro-4bar-PEEP10_0-15ms/`: Biro catheter at 4 bar, tip 60 mm
into the trachea, +10 cmH2O auto-PEEP, jet ramped up from 1 ms) with two
passive gas tracers added: the jet gas is labelled 100 % O2 and the gas
initially in the airway and lungs 100 % "lung gas"; the room (plenum) air is
whatever is neither (N2/room air). The tracers do not affect the flow, so the
flow is the same problem as the original run; being a chaotic LES it agrees
with it to 4 significant figures until ~3.8 ms and only on average after
that. Running on the mac (`~/OpenFOAM-cases/Trachea-jet-LES-PEEP-gases`,
fleet job `trachLESgases`, 12 ranks), extended on 28 Oct from 15 to 25 ms,
expected to finish ~5 Nov. Results
(where the jet O2 goes, lung-gas washout, room-air entrainment) will be added
then.

**`LES_trachea-biro-4bar-PEEP10-gases_speed-magnitude-streamlines_8.84ms.png`**
One instant, t = 8.84 ms, on the z = 0 plane, which holds the catheter, the
tracheal axis and both main bronchi. Speed |U| in Viridis **0-40 m/s** (twice
the range of the original run's 0-20 m/s pictures; the ~300 m/s jet core is
saturated deliberately) with black streamlines of the in-plane velocity;
walls grey. The jet stays a tight core for about 20 mm past the catheter tip,
then breaks into a broad turbulent plume that fills the lower trachea and
reaches the carina, turning mostly into the right main bronchus (fast along
its outer wall); the left bronchus has slow, eddying flow. Above the tip the
flow is slow and smooth, running down along both sides of the catheter: the
glottis reversed at about 7 ms and room air is now drawn in from the plenum,
round two eddies just above the glottis. At this time the airway gas is
86 % lung gas, 12 % jet O2 and 1.7 % room air (by mass); jet O2 has reached
the right lung (0.8 mg so far) but not the left.

**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_8.84ms.png`**
The same instant and plane as the speed picture, coloured by gas: lung gas
red, jet O2 green, room air (N2) blue, added together, so a mix shows as the
in-between colour (yellow = half lung gas, half jet O2; orange = mostly lung
gas with some jet O2; magenta = lung gas and room air). Each point is scaled
to full brightness, so the hue gives the proportions but not the amount.
Walls and catheter grey. Above the catheter tip the trachea is still pure
lung gas: since the glottis reversed at ~7 ms, the gas being drawn back down
is what was breathed out earlier. Room air has only just reached the glottis
(a thin blue-magenta tongue at its opening); the two magenta curls in the
plenum are exhaled lung gas, wrapped in room air, being drawn back in. The
jet is a narrow green core of pure O2 for ~15 mm past the tip, then breaks
into green-yellow streaks that mix with lung gas from ~25 mm on. The lower
trachea and carina are an orange-yellow turbulent mix; the right main
bronchus carries orange gas (some jet O2) to its outlet, while in the left
the jet gas reaches only partway and the outer part is still pure lung gas,
as the monitors say (jet O2 into the right lung, none yet into the left).
Made with `~/OpenFOAM-cases/postproc/gas_rgb.py` (pvbatch).

**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_0-9.08ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_9.08ms.png`** (the last frame)
The gas picture above as an animation of the run so far: every z = 0 slice
from 0.01 to 9.08 ms, one every 10 us, 908 frames, 30 fps, 30 s, 2000x922.
Same colours, window and labels.
What it shows:
- 0-1 ms, jet off: the airway is all lung gas, and expiration through the
  glottis pushes it into the plenum as a vortex ring (the two magenta-edged
  red curls either side of the catheter), which grows and rolls up over the
  whole run.
- From 1 ms the jet ramps up. By 3 ms the pure-O2 core reaches ~25 mm past
  the tip, capped by a mushroom-shaped starting vortex; by 5 ms it is
  breaking up into yellow-orange turbulence that reaches the carina and
  both bronchial entrances.
- 5-7.5 ms: the mixed region spreads back up the trachea to ~30 mm below the
  tip and down the right main bronchus, which turns orange to its outlet;
  the left takes jet gas only in streaks near its entrance.
- After the glottis reverses (~7 ms) the exhaled curls start to be drawn
  back, and room air only just reaches the glottis by the end (~9 ms). The
  trachea above the catheter tip stays pure lung gas throughout: what the
  jet entrains there so far is lung gas breathed out earlier, not room air.

**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_0-13.20ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_13.20ms.png`** (the last frame)
The same animation extended to 13.2 ms (88 % of the run; added 2026-10-28):
every z = 0 slice from 0.01 to 13.2 ms, one every 10 us, 1320 frames,
30 fps, 44 s, 2000x922. Same colours, window and labels; the 0-9.08 ms
version is kept. The first 9 ms are as described above. After that:
- Room air now enters the trachea. From ~9 ms a blue slug of room air
  is drawn through the glottis and down both sides of the catheter, edged
  in magenta where it meets lung gas. Its front is ~8 mm below the
  glottis at 9.5 ms, ~19 mm at 11 ms and ~42 mm at 13.2 ms, about 18 mm
  above the catheter
  tip. It has not yet reached the jet: a band of pure lung gas still
  separates the two.
- The exhaled curls in the plenum keep being drawn back towards the
  glottis.
- Jet gas now reaches both lungs. The orange-yellow mix fills the right
  main bronchus and, by 13.2 ms, most of the left, with only streaks of
  pure lung gas left along its walls.
- The pure-O2 core still runs ~25 mm past the tip before breaking up.

**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_0-14.99ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_14.99ms.png`** (the last frame)
The same animation extended to 14.99 ms (added 2026-10-29): every z = 0
slice from 0.01 to 14.99 ms, one every 10 us, 1499 frames, 30 fps, 50 s,
2000x922. Same colours, window and labels; the shorter versions are kept.
The run was extended from 15 to 25 ms, so this is the state at 60 % of
the new run, not the end. After 13.2 ms:
- The room-air slug keeps coming down both sides of the catheter, and by
  15 ms its front has reached the catheter tip. Pure lung gas is left
  only in a short band around the tip, and the jet has not yet mixed room
  air into the trachea below it.
- By mass the airway is now 53 % lung gas, 16 % jet O2 and 30 % room air,
  against 63/17/20 % at 13.2 ms and 86/12/2 % at 8.84 ms (cellZone volume
  integrals).
- Below the tip, the trachea, carina and both main bronchi are a fairly
  uniform orange mix of lung gas and jet O2. Only a few red streaks of
  pure lung gas remain, along the outer wall of the left bronchus.
- The pure-O2 core is unchanged, ~25 mm past the tip.

**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_0-17.48ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_17.48ms.png`** (the last frame)
The same animation extended to 17.48 ms (added 2026-10-31): 1748 frames,
30 fps, 58 s, 2000x922, same colours, window and labels; the shorter
versions are kept. The run is 70 % of the way to 25 ms. After 14.99 ms:
- The room-air slug now reaches ~20 mm past the catheter tip on both
  sides of the jet, and the jet has started to mix it in: blue and cyan
  (room air, room air + jet O2) pockets appear in the turbulent region
  below the tip.
- Pure lung gas is left only as a thin band at the front of the slug
  and a thin layer along the catheter. That layer, and the red curls in
  the plenum, show lung gas still leaving through the glottis.
- By mass the airway is now 40 % lung gas, 15 % jet O2 and 45 % room
  air, against 53/16/30 % at 14.99 ms. Room air has overtaken lung gas
  between 16 and 17 ms (48/16/36 % at 16 ms, 43/15/42 % at 17 ms).
- The carina and both main bronchi are still the orange lung-gas/jet-O2
  mix. A few red streaks of pure lung gas remain in the left bronchus,
  and the room air has not yet reached the carina.
- The pure-O2 core is unchanged, ~25 mm past the tip.

**`LES_trachea-biro-4bar-PEEP10-gases_wall-pressure_18.75ms.png`**
Airway wall pressure at the latest write, 18.75 ms (added 2026-11-01).
This is the instantaneous pressure on the `airwayWall` patch, in cmH2O
gauge (p - 101325 Pa), shown in anterior and posterior views. The plenum
box walls above the glottis are left out. The colour scale is clipped to
the 0.5-99.5 % range on the wall, -9 to +17 cmH2O. The full range is
-14.6 cmH2O, at the glottic rim, to +46 cmH2O, in a small spot near the
right outlet.
- The whole trachea, glottis to just above the carina (0-100 mm), is
  below atmospheric. The mean over each 10 mm band is -1.5 to
  -4.5 cmH2O, with patchy lows of down to about -9 cmH2O. The jet
  entrains along its length, so room air is being drawn in through the
  glottis at this moment.
- The pressure rises by about 13 cmH2O over the 40 mm from 95 mm to the
  carina and the start of the bronchi. This is where the jet slows and
  its momentum is recovered as pressure. The hottest spot is on the
  anterior carina, which the jet strikes.
- Both main bronchi are well above atmospheric: the right averages
  +11.8 cmH2O and the left +9.4. That is the auto-PEEP the jet holds in
  the lungs, consistent with the ~11-12 cmH2O carina monitor earlier in
  the run.
This is a single instant of a turbulent flow, so the trachea's blotches
move from write to write; the axial trend is what persists. Script:
`postproc/wallp_render.py <case.foam> <time> <out.png> [p|pMean] [lo hi]`.
It reads the decomposed case directly; the processor meshes and p were
rsynced to `~/fleet/results/mac/trachLESgases/wallp`.

**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_17.49-21.90ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_21.90ms.png`** (the last frame)
The latest stretch of the run ONLY (added 2026-11-03), not 0 -> t like the
earlier versions: every z = 0 slice from 17.49 to 21.90 ms, one every
10 us, 442 frames, 30 fps, 14.7 s, 2000x922. Same colours, window and
labels; play it straight after the 0-17.48 ms version. The run is 88 % of
the way to 25 ms. After 17.48 ms:
- The room-air slug, already ~20 mm past the catheter tip, is now drawn
  into the turbulent region and mixed through it. Blue-cyan room-air
  pockets fill the breakup zone below the tip, and from ~19.7 ms the
  lilac room-air mix spreads across the carina into both main bronchi,
  displacing the orange lung-gas/jet-O2 mix; by 21.9 ms the right bronchus
  and the inner half of the left are lilac, with orange left along the
  outer left wall and in streaks near the right outlet.
- The thin layer of lung gas along the catheter and the red curls in the
  plenum persist: lung gas is still leaving through the glottis.
- By mass the airway is 40/15/45 % (lung gas / jet O2 / room air) at
  17.49 ms, 28/14/58 % at 19.70 ms and 19/13/68 % at 21.90 ms (cellZone
  volume integrals).
- The pure-O2 core is unchanged, ~25 mm past the tip.

Flows over the same window (means 17.5-21.9 ms, boundary patches, so not
affected by the faceZone sign problem noted under `trachLES`): jet
1.353 g/s; room air in through the plenum 3.695 g/s (top 0.904, sides
2.791); out through the right main bronchus 3.114 g/s and the left
1.950 g/s (62 % right). In 5.048 g/s, out 5.064 g/s. **Entrainment ratio,
bronchial outflow / jet flow, 3.7** (3.9 in `trachLES` without auto-PEEP).

Made with `postproc/gas_rgb.py`, same arguments as before, on the p620:
the new slices rsynced to `~/fleet/results/mac/trachLESgases/zflow`
(newest, still-being-written slice skipped), frames and mp4 in
`~/fleet/results/mac/trachLESgases/anim_17.49-21.90ms/` (`run.sh` there
renders only this window and leaves `anim/` alone).

# Lindholm laryngoscope jet coupled to the trachea: LES at 3 bar, results (added 2026-10-27)

Folder `LES_lindholm-trachea-gap3mm-tilt10/`. The finished LES described in
"... LES at 3 bar, in progress" above (fleet job `lindholmLES`, p620, 16
ranks, 60 ms of flow in 5 days 12 hours). All numbers are time averages
over 25-60 ms (5300 samples). The two halves of that window (25-42.5 and
42.5-60 ms) agree within 0.5 % on every flow. The jet-gas tracer budget
closes to 0.2 % (lungs + out of the pharynx = jet). The flows had settled by
about 20 ms.

Results (`..._results.txt`), against the RANS of the same coupling
(`RANS_lindholm-trachea-gap3mm-tilt10/`):

| | LES | RANS |
|---|---|---|
| jet (air-equivalent), L/min | 75.6 | 75.6 |
| drawn in at the scope's mouth, L/min | 550 | 378 |
| scope lumen at 80 / 135 mm, L/min | 602 / 591 | 431 / 404 |
| into the trachea, L/min | 496 (R 305, L 191) | 464 (R 263, L 200) |
| air entrained into the trachea, L/min | 421 | 388 |
| ratio to the O2 flow (bench definition) | 6.15 | 5.67 |
| gap: out of the scope but not into the trachea, L/min | **+94 (spills out)** | **-59 (drawn in)** |
| jet gas reaching the lungs | 78 % | 85 % |
| O2 in the gas entering the lungs | 30.2 % | 31.8 % |
| static pressure 10 mm down the trachea, cmH2O | -2.7 | -2.9 |

- **Entrainment is a little higher than in the RANS**: 7 % more into the
  trachea, and a ratio of 6.15 against 5.67. The turbulent jet mixes faster
  in the LES. Even so, it draws 46 % more air down the scope (550 against
  378 L/min at the mouth) than the trachea takes.
- **The gap works the other way round.** In the RANS, room air was drawn
  in through the 3 mm gap. In the LES, 94 L/min of what reaches the scope
  tip (16 %) spills out through the gap instead of entering the glottis.
  It does so in every sample after the spin-up (94 +- 6 L/min). This spill
  carries jet gas: 23 % of the jet's O2 leaves through the pharynx, against
  15 % in the RANS.
- The net result is close to the RANS for the patient: 496 L/min at
  30.2 % O2 into the lungs, against 464 L/min at 31.8 %. Both runs have the
  bronchi open to atmosphere (no lung load), so this is still the free-flow
  upper bound. The bench rig gave a ratio of 1.1 for the Biro.
- No jet gas comes back into the scope's mouth (0.0 % at x = 5 mm). The
  pharynx block is open on five faces, so gas spilled at the gap leaves the
  model rather than recirculating. In a real pharynx some of it would come
  back.
- O2 rises along the scope as the jet mixes in: 20.9 % at the mouth, 22.4 %
  at 80 mm, 27.9 % at 135 mm (area averages), then 29.9 % 10 mm into the
  trachea and 30.2 % by 110 mm.

Pictures: time-averaged (UMean, sMean, 25-60 ms) on the same three planes as
the t = 13.5 ms snapshots, cut from the averaged fields with
`system/meanSlices` and drawn with the case's `render_slice.py` (now with
`MEAN=1` and `FIELD=O2`). The streamlines are of the mean in-plane velocity.

**`..._speed-streamlines_mid_mean25-60ms.png`** Mid-plane z = 0, |U| in
Viridis 0-40 m/s.
- Air enters the mouth from all round, with a small recirculation just
  inside each lip, and runs down the lumen as an even 15-20 m/s stream.
- Over the last 40 mm of the scope, fast (> 40 m/s) layers form along both
  walls, where the jet gas, arriving from the left side, has wrapped round.
- At the scope tip these wall layers squirt out through the 3 mm gap above
  and below, and run outward along the glottic floor into the pharynx: the
  spill.
- In the trachea the fast core lies along the anterior (upper) wall. There
  is a slow separated region just past the posterior lip of the glottis.

**`..._speed-streamlines_jet_mean25-60ms.png`** The plane through the
cannula axis (z = -11.7 mm). The jet leaves the tip at 60 mm and stays
against the anterior wall, and the section closes where the scope tapers.
Beyond it, in the pharynx, a thin fast layer runs along the glottic floor
away from the gap.

**`..._speed-streamlines_plan_mean25-60ms.png`** Plan at the cannula height
(y = 4 mm), seen from anterior, surgeon's right down. The jet runs along the
scope's left wall to the tip and enters the trachea on the left, so the
tracheal flow is fastest on that side. The air from the right side of the
lumen joins it past the end of the light carrier.

**`..._O2-percent_{mid,jet,plan}_mean25-60ms.png`** The same planes coloured
by O2 % = 20.9 + 79.1 x jet-gas fraction (Inferno, 20.9-50 %; the jet core,
100 %, is saturated). The lumen carries room air until the jet. The jet
stays a narrow > 50 % ribbon along the scope's left wall (plan) and mixes
out over the last 50 mm. The trachea is an even ~30 %. A faint O2-rich layer
along the pharyngeal side of the glottic floor is the jet gas spilled
through the gap.

**`..._speed-streamlines_all_mean25-60ms.png`**, **`..._O2-percent_all_mean25-60ms.png`**
The three planes stacked (mid, jet, plan).

`..._results.txt` / `..._results.json`: the numbers above. `..._params.json`:
the coupling (glottis centre, trachea axis, gap, tilt, jet size).

Caveats: the scope geometry is assumed; the supersonic jet core is replaced by
an equivalent incompressible jet; there is no mesh-independence check; and with
no lung load, both the LES and the RANS are upper bounds of entrainment.
          


# JetVent bench rig: Biro catheter at 3 bar, LES (added 2026-11-02)

Folder `LES_bench-rig-biro-3bar-SFM3300/`. A large-eddy simulation of the same
bench rig as the RANS above (`RANS_bench-rig-biro-3bar-SFM3300/`, same rig
geometry and assumed dimensions), to check the RANS's entrainment ratio with a
model that resolves the jet's mixing rather than modelling it. Run on the
katana, 8 ranks, 31 Oct to 2 Nov (`~/OpenFOAM-cases/JetVent-bench-LES`, fleet
job `benchLES`).

Set-up: pimpleFoam with the WALE sub-grid model, full model (no symmetry
plane), 1.90 M cells (snappyHexMesh, 0.25 mm at the jet exit), 40 ms
simulated. The jet is the same equivalent incompressible air jet as the RANS
(the O2 jet's mass flow, 61 L/min O2, and momentum flux, 0.375 N: 2.27 mm bore
at 277 m/s), on from t = 0, carrying a passive tracer for jet gas (O2 % =
20.9 + 79.1 x tracer). The SFM3300-AW is again a porous zone in its channel,
but recalibrated so that its in-place pressure drop follows the datasheet's
typical curve (the RANS's was 35 % too resistive). Flows and pressures are
averaged over 15-40 ms. Corrugations modelled smooth; no mesh-independence
check.

**`..._speed-streamlines_mean15-40ms.png`** Mean speed on the z = 0 mid-plane,
Viridis 0-30 m/s (the ~280 m/s jet saturated deliberately), with black
streamlines of the mean in-plane velocity. Grey is the rig walls; the room air
round the rig is part of the model. As in the RANS, the jet stays a narrow core
through the T and spreads across the 22 mm tube within 3-4 cm, with a
recirculating eddy on each side of the 15 -> 22 mm step (the lower one larger).
Room air comes down the side limb as an even stream; the tube flow beyond is
slow and mixed, speeding up to ~25-30 m/s in the sensor channel.

**`..._speed-streamlines_t40ms.png`** The same at one instant (t = 40 ms):
what the average hides. The jet breaks up into large turbulent eddies in the
first half of the tube; the streamlines are of the instantaneous velocity.

**`..._O2-percent_t40ms.png`** O2 % at t = 40 ms, Inferno 21-80 % (the jet core,
100 %, saturates), streamlines as above. The jet gas is mixed across the tube
within about 4 cm of the tip; from there to the outlet the gas is uniform at
~57 % O2. The side limb and the T behind the tip stay room air: no jet gas
escapes back through the limb. The instant is shown rather than the mean
because the tracer was still washing into the rig during the averaging
window (O2 at the sensor 23 % at 15 ms, 49 % at 27.5 ms, 56.2 % at 40 ms,
against 56.7 % for full mixing), so the 15-40 ms mean understates it.

Results (`..._results.txt`, `..._results.json`; flows air-equivalent, as the
SFM3300 reads; ratio = entrained air / 61 L/min O2, the bench's definition):

| | Total at sensor (L/min) | Entrained (L/min) | Ratio | Sensor drop, model / datasheet (cmH2O) | O2 % fully mixed |
|---|---|---|---|---|---|
| LES, 15-40 ms | 141.2 | 73.7 | **1.21** | 7.8 / 7.5 | 57 |
| LES, 15-27.5 ms | 140.5 | 73.0 | 1.20 | 7.8 / 7.4 | 57 |
| LES, 27.5-40 ms | 141.8 | 74.4 | 1.22 | 7.9 / 7.6 | 57 |
| RANS (typ) | 136.5 | 69.0 | 1.13 | 9.5 / 7.0 | 58 |
| bench | 109 | 48 | **0.79** | - | 65 |

Mean pressures along the rig (cmH2O): 10 mm before the tip -1.1, tube at
75 mm -2.7, tube at 130 mm +7.2, connector +8.0, sensor channel in +3.3,
out +0.1. The jet pulls the T slightly below atmospheric and recovers about
10 cmH2O as it mixes in the tube, almost all of which the sensor uses up.

Conclusion: the LES confirms the RANS. The two halves of the averaging window
agree to 1 %, and the modelled sensor now drops within 5 % of its datasheet
curve, yet the ratio is 1.21, slightly above the RANS's 1.13 and still 50 %
above the bench's 0.79. Making the sensor match its datasheet raised the
ratio, as the RANS caption anticipated, so the sensor model is no longer a
reason for the gap. What remains: the equivalent incompressible jet (the RANS
stall pressure, 15.7 against the bench's 12 cmH2O, suggests it pushes harder
than the real supersonic O2 jet), the assumed T-piece and connector
dimensions, smooth corrugations, a sensor at the datasheet's typical rather
than its own drop, and a single mesh.

Reproducing: `pvbatch-x render_les.py <out.png> [mean|inst] [speed|O2] [max]`
in the case directory (adapted from the RANS's `render_speed.py`); `post.py`
gives the results.


# Trachea and bronchi: jet against PEEP 5, incompressible, following the gases (added 2026-11-03)

Folder `LES_trachea-biro-4bar-PEEP5-gases-inc/`, files prefixed
`LES_trachea-biro-4bar-PEEP5-gases-inc_`. A companion to
`LES_trachea-biro-4bar-PEEP10-gases/`, with the same airway, the same Biro
catheter (tip 60 mm below the glottis), the same jet timing (off for 0-1 ms,
ramped up over 1-6 ms) and the same gas tracers. Lung gas is red, jet O2
green and room air (N2) blue. Two things differ:
- **PEEP +5 cmH2O** instead of +10, behind the same 10 cmH2O/(L/s)
  resistance.
- **An incompressible LES** (pimpleFoam, WALE). The real jet (O2 at 4 bar,
  M ~1 at the tip) is replaced by an air jet with the same mass flow and
  momentum, 277 m/s through a 2.27 mm disk. The compressible near field,
  the first ~20 mm of the jet, is not resolved.

Because both of these change at once, the difference from the PEEP10 run
cannot all be put down to PEEP. Each run is also a single realisation of a
chaotic flow. The run went to 15 ms on the p620 (fleet job
`trachLESpeep5inc`, case `~/OpenFOAM-cases/Trachea-jet-LES-PEEP5-gases-inc`,
3.3 days on 16 ranks).

Results, against PEEP10 over the same 0-15 ms (from
`_results-vs-PEEP10.txt`):

| | PEEP 5 (inc.) | PEEP 10 (compr.) |
|---|---|---|
| room air in at the glottis, 10-15 ms | 280 L/min | 141 L/min |
| ratio to the 67.4 L/min jet, 10-15 ms (14-15 ms) | **4.2** (4.5) | 2.1 (2.45) |
| flow into the lungs R / L, 10-15 ms | 240 / 108 L/min | 145 / 63 L/min |
| glottis flow turns from out to in | ~5.5 ms | ~7 ms |
| airway at 15 ms: lung gas / jet O2 / room air | **23 / 10 / 66 %** | 53 / 16 / 30 % |
| jet O2 injected by 15 ms | 15.6 mg | 15.6 mg |
| reached the R / L lung | 8.0 / 2.2 mg (65 %) | 6.0 / 0.9 mg (45 %) |
| still in the airway | 5.4 mg | 8.6 mg |
| mean pressure 10-15 ms: trachea / bronchi | -4.5 to -6 / +4.6 to +5.1 cmH2O | about -2 to -4 / +9 to +12 |

The ratios were still rising at 15 ms, so neither run had settled.
Up to 3 mL of lung gas was pushed above the glottis before the flow turned,
and all of it was drawn back by 10 ms. In neither run did any gas reach the
open room boundary. At 14-15 ms the gas going into the right lung was
23 % jet O2, 63 % returning lung gas and 13 % room air. In the PEEP10 run,
room air had not reached either lung by 15 ms.

**`_speed-magnitude-streamlines_15.00ms.png`**
The last instant, t = 15 ms, on the z = 0 plane. Speed |U| in Viridis
0-40 m/s, saturated in the jet core on purpose, with black streamlines of
the in-plane velocity; walls grey. Same window and scale as the PEEP10
speed picture.
- Room air is drawn in through the glottis as two fast wall jets
  (~30-40 m/s) that run down both sides of the catheter to the tip.
  The streamlines in the plenum all converge on the glottis.
- Past the tip, the jet widens into a turbulent plume that fills the lower
  trachea, strikes the carina and divides. The right bronchus takes the
  larger share, along its outer wall, and the left takes a fast stream
  along its lower wall.

**`_gas-mixture-RGB_15.00ms.png`**
The same instant and plane, coloured by gas, as in the PEEP10 pictures:
the colours of the three gases are added, so a mix shows as the
in-between colour.
- The trachea from the glottis to about 10 mm past the tip is pure room
  air (blue). The pure-O2 core (green) is ~20 mm long, against ~25 mm in
  the compressible run, and it mixes with the entrained air into cyan.
- The lower trachea and the carina are a magenta-violet mix of room air,
  lung gas and some O2.
- The bronchi are still mostly lung gas (orange-red), with room air and O2
  streaming down their centres.

**`_gas-mixture-RGB_0-15ms_animation.mp4`**
Every z = 0 slice, 0 to 15 ms, one every 10 us: 1500 frames at 30 fps,
50 s, 2000x922. Same colours, window and labels as the PEEP10 animations.
- Lung gas first flows out of the glottis under the PEEP.
- The jet starts at 1 ms and ramps up.
- The glottis flow turns at ~5.5 ms, and the room-air front then moves
  down the trachea (about 25 mm below the glottis at 10 ms, 45 mm at
  12 ms), reaches the tip at ~13 ms and mixes on into the carina by 15 ms.
  In the PEEP10 run the front reached only the tip by 15 ms.

**`_wall-pressure_15.00ms.png`** (instantaneous, t = 15 ms) and
**`_wall-pressure-mean_10-15ms.png`** (time-mean, pMean over 10-15 ms)
Airway wall pressure in cmH2O gauge, in anterior and posterior views, with
the plenum box walls left out. Colour scales are clipped to 0.5-99.5 % of
the wall values.
- **Instantaneous:** -11.6 to +34.2 cmH2O on the wall, median -2.4.
- **Mean:** -8.8 to +19.5 cmH2O.
- The whole trachea is below atmospheric: the monitors' 10-15 ms means are
  -6.1 at the glottis, -4.6 just above the tip and -4.5 to -4.9 at 50 and
  100 mm.
- The pressure rises over the last ~30 mm to the carina. The peak
  (+19.5 mean) is on the carina, where the jet strikes it.
- Both bronchi sit at about the +5 cmH2O PEEP (+4.6 right, +5.1 left at
  their mid-planes). In the PEEP10 run they were held at +9 to +12.
- The incompressible run's pressure is kinematic: it was multiplied by
  1.204 kg/m3 to give these values.

Scripts (in `~/OpenFOAM-cases/postproc/`):
- `trach_render.py <z0.vtp> <out> U`, with `CATH_TIP_MM=60`.
- `gas_rgb.py <z0.vtp> <out.png> 15.00 " -25" 172 " -32" 48 60`.
- `wallp_render.py <case.foam> 0.015 <out.png> [p|pMean]`, with `KIN=1`
  for this incompressible case and `CASE=` for the title; both are new
  options.
- The animation: `~/fleet/results/p620/trachLESpeep5inc/anim/run.sh`.
- The numbers: `compare_gases.py` in `~/fleet/results/p620/trachLESpeep5inc/`.

## LES_trachea-biro-4bar-PEEP5-glottis-inc (p620 job trachLESglottis; final results 2026-11-09 at the end of this section)

The PEEP5 incompressible gases case (`LES_trachea-biro-4bar-PEEP5-gases-inc`)
with a model glottis at the tracheal inlet: an elliptical aperture of
0.8 cm2, 15 mm antero-posterior x 6.8 mm across, with a rounded entry, a
1.5 mm vocal-fold section, and a cone widening to the 18 mm trachea 13 mm
below. The catheter passes through it, leaving 73.5 mm2 open. The case is
`~/OpenFOAM-cases/Trachea-jet-LES-PEEP5-glottis-inc` (7.0 M cells), and the
run went to 20 ms (finished 2026-11-09, 5 days on 16 ranks). The 0-7.38 and
0-17.25 ms animations below were made while it ran; the 0-20 ms one at
the end supersedes them.

**`_flow-direction_0-7.38ms_animation.mp4`** (738 frames, one every
0.01 ms, 30 fps)
The z = 0 slice, side to side through the tracheal axis, which cuts across
the slit's narrow 6.8 mm width.
- Colour is speed, red towards the lungs and blue towards the mouth, on a
  scale of -40 to +40 m/s. The jet core saturates on purpose.
- Black lines are in-plane streamlines.
- The catheter is the grey strip on the axis, ending at x = 60 mm.

What it shows:
- **0-5.5 ms:** the jet pushes gas back out through the glottis, up to
  42 L/min at 3-4 ms. A jet of gas rises from the slit into the plenum,
  with a vortex on each side.
- **About 5.6 ms:** the glottis flow turns.
- **By 7.4 ms:** about 90 L/min of air is drawn in, through a fast stream
  just below the slit, with eddies on each side of the catheter above it.
  Below the tip, the jet fills the middle of the trachea, flow runs back
  towards the mouth along both walls, and most of it turns into the right
  main bronchus.
- **Against the run without a glottis,** the timing is almost the same
  (the turn there was also at about 5.5 ms). The flows are a little smaller
  with the glottis: 0.5 ms means of 88 against 102 L/min in at 7.0-7.5 ms,
  and 42.5 against 45.3 L/min out at 3.5-4 ms. The pressure in the
  aperture over 6-7.24 ms is -2.2 cmH2O, against -0.8 without the glottis.

Script: `~/fleet/results/p620/trachLESglottis/anim/run_flow.sh`
(`trach_render.py` in `~/OpenFOAM-cases/postproc/`, mode `Udir`, with
`CATH_TIP_MM=60`).

**`_flow-direction_0-17.25ms_animation.mp4`** (1725 frames, one every
0.01 ms, 30 fps, 57.5 s) and **`_flow-direction_17.25ms.png`** (its last
frame), added 2026-11-08 with the run at 86 %. Same slice, colours and
script as the 0-7.38 ms version, which it extends; still interim.
- **After 7.4 ms** the inflow through the slit settles at about
  170 L/min: means of 167 L/min over 10-15 ms and 171 over 15-17.25 ms,
  2.5 x the 67.4 L/min jet. In the animation it is the fast red stream
  that leaves the slit and runs along both sides of the catheter.
- **Below the tip**, the jet fills the middle of the trachea. Blue
  pockets of flow back towards the mouth persist along the walls, and at
  the entrance to each main bronchus.
- **Against the run without a glottis** (`LES_trachea-biro-4bar-PEEP5-gases-inc`),
  the glottis cuts entrainment by about 40 %: 167 against 280 L/min over
  10-15 ms, close to the 141-158 L/min of the PEEP10 run without a
  glottis. The pressure in the aperture is -11.1 cmH2O against -6.1.
  Bronchial outflow over 10-15 ms is 152 right and 82 left, against
  240 and 108 L/min.
- **Airway contents by volume** (lung gas / jet O2 / room air) are
  35/16/49 % at 15 ms (23/10/66 % without the glottis) and 23/16/61 % at
  17.25 ms. Less room air comes in, so lung gas washes out more slowly,
  and the gas left in the airway has a higher share of jet O2.

**`_flow-direction_0-20.00ms_animation.mp4`** (2000 frames, one every
0.01 ms, 30 fps, 66.7 s) and **`_flow-direction_20.00ms.png`** (its last
frame): the whole run, final. Same slice, colours and script.

Final results, glottis run against the same case without a glottis
(`LES_trachea-biro-4bar-PEEP5-gases-inc`, which ran to 15 ms). Flows are
air-equivalent L/min, pressures cmH2O; jet 67.4 L/min in both.
- **Early outflow:** the jet first pushes gas out through the glottis,
  peaking at 42.5 L/min at 3-4 ms (45.3 without the glottis). The flow
  turns at about 5.6 ms (5.5).
- **Entrainment through the glottis:** 167 L/min over 10-15 ms against
  280 (2.5 x against 4.2 x the jet), and 170.5 over 15-20 ms. It is
  steady from about 9 ms: the two halves of 15-20 ms agree within 0.3 %.
  The plenum's patches agree (34 top + 136 sides = 170 L/min).
- **Pressures over 15-20 ms:** -11.4 in the glottic aperture, -7.9 at
  50 mm and -6.1 at 100 mm down the trachea (10-15 ms without the
  glottis: -6.1, -4.5, -4.9), against +5 PEEP at the bronchial outlets.
- **Where the gas goes, 15-20 ms:** 163 L/min out of the right main
  bronchus and 74 out of the left (69 % right); 238 L/min down the
  trachea at 100 mm (348 without the glottis over 10-15 ms).
- **Jet O2 reaching the lungs:** 5.9 mL of the 12.9 mL injected by
  15 ms (46 %), against 8.4 mL (65 %) without the glottis; 11.7 of
  18.5 mL (63 %) by 20 ms. The rest is still in the airway.
- **Airway contents by volume** (lung gas / jet O2 / room air): 69/15/16 %
  at 10 ms, 35/16/49 % at 15 ms (no glottis 23/10/66 %), 21/16/62 % at
  17.5 ms and **12/16/72 % at 20 ms**. With the glottis the washout of
  lung gas runs about 2.5-3 ms behind.
- **In the last frame:** room air enters through the slit as a fast
  stream along both sides of the catheter. Below the tip the jet core
  fills the middle of the trachea; a large patch of flow back towards the
  mouth sits along one wall before the carina, and smaller ones at the
  entry to each main bronchus.

**`_gas-mixture-RGB_0-20.00ms_animation.mp4`** (2000 frames, one every
0.01 ms, 30 fps, 66.7 s) and **`_gas-mixture-RGB_20.00ms.png`** (its last
frame), added 2026-11-10. The same z = 0 slice, coloured by gas as in
`LES_trachea-biro-4bar-PEEP5-gases-inc`'s gas animation: red lung gas,
green jet O2, blue room air, mixes as the additive colours (legend in the
frame). Script: `~/fleet/results/p620/trachLESglottis/anim/run_gas.sh`
(`gas_rgb.py` in `~/OpenFOAM-cases/postproc/`).
- **0-5.5 ms:** the jet pushes lung gas up through the slit, and it
  curls into the plenum as a mushroom of lung gas and air (magenta).
- **5.6-11 ms:** the flow turns and room air comes in through the slit
  as a front moving down the trachea. Lung gas mixed with jet O2
  (orange) fills the trachea below the tip and the bronchi.
- **The front reaches the catheter tip at about 11.5-12 ms**, as it does
  without the glottis, but arrives mixed with lung gas. Room air over
  50-58 mm (just above the tip) is 61 % at 12 ms, 75 % at 13, 87 % at 14
  and 97 % only by 16 ms; without the glottis it is 63, 97 and 100 % at
  12, 13 and 14 ms.
- **15 ms:** air with jet O2 (pale cyan-blue) runs from the tip to the
  carina, with lung gas and jet O2 (orange) still in both bronchi.
- **20 ms (last frame):** the trachea above the tip is all room air.
  Below it the mixture is mostly air with some jet O2 and lung gas, and
  the left main bronchus still holds the most lung gas (orange).
  Airway contents 12/16/72 % lung gas / jet O2 / room air.

## LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis (katana job lindholmGlotSten; final results 2026-11-10 at the end of this section)

The Lindholm + jet-cannula LES (`LES_lindholm-trachea-gap3mm-tilt10`: 3 bar
O2, 68.4 L/min, 3 mm gap, trachea tilted 10 deg) with two additions:
- **A model glottis** at the tracheal inlet: an elliptical aperture of
  0.8 cm2, 15 x 6.8 mm, with a rounded entry, a 1.5 mm vocal-fold section,
  and a cone to the trachea 13 mm below. There is no catheter through it.
- **A 4 mm stenosis:** a sharp-edged ring 1 mm thick, with a 12.6 mm2 lumen
  and its upper face 40 mm below the glottic plane.

The case is `~/OpenFOAM-cases/Lindholm-jet-LES-glottis-sten` (5.2 M cells),
and the run goes to 20 ms. **The first two pictures are interim, from the run
while it was at 4.5 ms; the final ones follow them.** The cannula is 11.7 mm to the side of the tracheal axis,
so the jet strikes the glottic floor beside the slit, which is 3.4 mm
half-width, rather than going through it.

**`_speed-streamlines-midplane_0.25-4.50ms_animation.mp4`** (18 frames,
one every 0.25 ms, played at 3 fps) and **`_speed-streamlines-midplane_4.50ms.png`**
The mid-plane z = 0, from the mouth along the scope, across the glottis
(cut along its 15 mm axis) and down the trachea.
- Colour is speed, 0-40 m/s. The jet saturates on purpose; it lies 11.7 mm
  off this plane.
- Black lines are in-plane streamlines.

What it shows:
- **0.5 ms:** room air is drawn in at the mouth, and gas moves gently
  through the stenosis.
- **1.25 ms:** turbulence fills the distal half of the scope.
- **By 2.25 ms:** fast flow escapes along the glottic floor through the gap,
  and a 30+ m/s jet issues from the stenosis, with a vortex on each side.
- **3.5-4.5 ms:** the stenotic jet reaches 15-20 mm down the trachea and
  breaks into eddies, while the trachea above it is almost still.

Monitors at 4.4 ms (last 50 samples):
- The stenosis sets the flow. The trachea and lungs take 21.9 L/min, which
  has levelled off since ~2.3 ms.
- About 9 cmH2O builds up above the ring and falls by 9.5 cmH2O across it,
  leaving about 0 below.
- Of 300 L/min along the scope tip (251 drawn in at the mouth, plus the
  jet), 278 L/min goes back out through the gap. The room takes 53.7 L/min
  net, so the bench-definition entrainment ratio is -0.79.
- For comparison, the run without a glottis or stenosis had a ratio of 6.15
  and 496 L/min into the trachea.
- No jet gas has passed the stenosis yet. Jet gas makes up 15 % of the
  gas at the glottis.

Script: `render_slice.py <run dir> mid <out.png> <t>` in the case directory
(rendered from slices copied to `~/fleet/results/katana/lindholmGlotSten`),
then ffmpeg at 3 fps.

**Final, 0-20 ms (added 2026-11-10).** The run finished at 20 ms (5 days
on 8 ranks).

**`_speed-streamlines-midplane_0-20.00ms_animation.mp4`** (80 frames, one
every 0.25 ms, played at 8 fps, 10 s) and **`_speed-streamlines-midplane_20.00ms.png`**:
the same picture as the interim one above, for the whole run. It
supersedes the 0.25-4.50 ms version.

**`_O2-percent-midplane_0-20.00ms_animation.mp4`** and
**`_O2-percent-midplane_20.00ms.png`**: the same plane coloured by O2 %,
20.9 + 79.1 x the jet-gas fraction, on 21-50 % (saturated above), with
the in-plane streamlines. Made with `FIELD=O2`.

Both from `~/fleet/results/katana/lindholmGlotSten/anim/run_full.sh`.
`_results.txt` is the case's `post.py` output.

Means over 10-20 ms (halves 10-15 and 15-20 ms agree within 3 %), against
the run without a glottis or stenosis (`LES_lindholm-trachea-gap3mm-tilt10`,
means over 25-60 ms). Flows are air-equivalent L/min, the jet 75.6
(68.4 L/min O2) in both.

| | glottis + stenosis | neither |
|---|---|---|
| along the scope near its tip | 326 | 591 |
| out through the gap | 303 | 94 |
| down the trachea | **23.3** | **496** |
| room, net | 52 out | 421 in |
| entrainment ratio (bench definition) | -0.77 | 6.15 |
| pressure 10 mm below the glottis, cmH2O | +8.8 | -2.7 |

- **The stenosis sets the flow.** The trachea takes 23 L/min, a twentieth
  of the run without it, and it is steady from about 4 ms. The jet builds
  about +8.8 cmH2O above the ring, and almost all of it is lost across it:
  -0.7 cmH2O just below, and 0 at the outlets. At 23 L/min the mean speed
  in the 12.6 mm2 ring is 30 m/s.
- **Everything else spills out of the gap.** The flow along the scope
  drops to 326 L/min, because the glottis and ring push back on it, and
  303 L/min of it leaves through the gap. The room loses 52 L/min net
  instead of supplying 421, which makes the bench-definition ratio
  negative.
- **Gas at the glottis** is about 18 % jet gas (area mean), or 35 % O2.
  At the narrowest part of the stenosis it is 13-15 % jet gas, or 31-33 %
  O2. Without a glottis or stenosis, the gas entering the lungs was 30.2 %
  O2.
- **No jet gas reached the lungs within 20 ms.** That is because of the
  time it takes to get there, not because it can't. At 23 L/min, jet gas
  first crosses the ring at about 10 ms. By 20 ms it is 5 % of the gas at
  60 mm down the trachea, and 0.2 % at 110 mm. `post.py`'s "jet gas
  reaching the lungs 0 %" therefore describes only the first 20 ms. Once
  the airway is flushed, the lungs would get gas at about 31-35 % O2, but
  at 23 L/min.
- **In the O2 animation:**
  - **0-2 ms:** jet gas fills the distal scope.
  - **By 5 ms:** it reaches the glottis, and O2-rich gas leaks out along
    the glottic floor through the gap.
  - **About 10 ms:** a thin O2 thread crosses the ring.
  - **10-20 ms:** below the ring the stenotic jet mixes it into the
    trachea, which still holds mostly the room air it started with.

**`LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_O2-percent-tracheal-plane_10-20.00ms_animation.mp4`**
**`LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_O2-percent-tracheal-plane_20.00ms.png`** (the last frame)
(added 2026-11-11) O2 % on the tracheal plane, the plane through the
trachea and both main bronchi seen from the front, every 0.25 ms from
10 to 20 ms (40 frames, 4 fps), with in-plane streamlines. The slices
come from a 10-20 ms rerun of the case (p620 job `lindholmTplane`) that
wrote only this plane. The colour scale runs from room air (20.9 %) and
saturates above 50 %. The grey strip across the trachea 40 mm below the
glottis is the stenosis ring: 1 mm thick, with a 4 mm lumen. The thin
O2 thread through the ring spreads into a stenotic jet that mixes it
into the upper half of the trachea. By 20 ms that gas has not reached
the carina, and the bronchi still hold room air.
Made with `render_tplane.py` via `~/fleet/results/katana/lindholmGlotSten/anim/run_tplane.sh` on the p620.

**`LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_O2-percent-tracheal-plane-scale21-30_10-20.00ms_animation.mp4`**
**`LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_O2-percent-tracheal-plane-scale21-30_20.00ms.png`** (the last frame)
(added 2026-11-11) The same frames with the colour scale capped at 30 %
instead of 50 %, to show the gas below the stenosis. Everything above
the ring now saturates. Below it, the stenotic jet is visible carrying
24-29 % O2 gas along the trachea. By 20 ms it is diluted to 22-23 % a
few cm short of the carina, and the bronchi are still room air.
(`anim/run_tplane_v30.sh`, which passes 30 as `render_tplane.py`'s
colour maximum.)

**`LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_pressure-midplane_0.25-20.00ms_animation.mp4`**
**`LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_pressure-midplane_20.00ms.png`** (the last frame)
(added 2026-12-05) Static pressure on the laryngoscope's mid-plane
(z = 0: scope, glottis and trachea, seen from the side), every 0.25 ms
from 0.25 to 20 ms (80 frames, 10 fps). The scale is cmH2O gauge, with
room air at 0. It is diverging, fixed at +-20 for every frame, with black
contours every 2 cmH2O. The segment between the glottis and the stenosis
fills up: about 1 cmH2O at 0.25 ms, 8 at 2.5 ms, 11 at 5 ms, 9 at 10 ms
and 14 at 20 ms, still rising when the run ends. Nearly all of it is lost
across the 4 mm ring. The trachea below stays near 0, apart from the
eddies of the stenotic jet. Inside the scope the entraining jet leaves
suction eddies down to about -15 to -20 cmH2O.

**`LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_pressure-tracheal-plane_5-20.00ms_animation.mp4`**
**`LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_pressure-tracheal-plane_20.00ms.png`**
**`LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_pressure-tracheal-plane_mean10-20ms.png`**
(added 2026-12-05) The same scale on the tracheal plane, from the
lindholmGlotSten run's full fields. Those were written only every 5 ms,
so the animation is just four snapshots (5, 10, 15, 20 ms, 1 s each),
plus the 10-20 ms mean (pMean). Same picture: the subglottic segment is
pressurised, the ring holds it back, and the trachea and bronchi stay at
room pressure. Made with `render_pressure.py <case> <mid|tplane> <out dir>`
in the run directory (katana).

## LES_trachea-biro-4bar-PEEP10-gases: full run, 0-25 ms (added 2026-11-05)

**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_0-25.00ms_animation.mp4`**
**`LES_trachea-biro-4bar-PEEP10-gases_gas-mixture-RGB_25.00ms.png`** (the last frame)
The finished run (fleet job `trachLESgases`, mac, 12 ranks, 17 days 5
hours): every z = 0 slice from 0 to 25 ms, one every 10 us, 2500 frames,
30 fps, 83 s. Same colours, window and labels as the earlier versions
(red lung gas, green jet O2, blue room air), which it supersedes; they
are kept. After 21.9 ms the room-air mix keeps displacing the lung
gas/jet O2 mix from both main bronchi; the pure-O2 core, ~25 mm past
the tip, is unchanged throughout.
- By mass the airway is 40/15/45 % (lung gas / jet O2 / room air) at
  17.49 ms, 19/13/68 % at 21.90 ms, 15/13/72 % at 23.5 ms and
  **12/12/76 % at 25 ms** (cellZone volume integrals).
- Flows, means over 21.9-25 ms (boundary patches): jet 1.353 g/s; room
  air in 3.815 g/s (top 0.988, sides 2.827); out through the right main
  bronchus 3.522 g/s and the left 1.640 g/s (68 % right). Bronchial
  outflow / jet 3.8 (3.7 over 15-25 ms). Inflow through the glottis
  faceZone 3.18 g/s, 158 L/min air-equivalent, 2.3 x the 67.4 L/min jet
  (141 L/min, 2.1, over 10-15 ms).
- Against the +5 cmH2O incompressible run (`LES_trachea-biro-4bar-PEEP5-gases-inc`):
  that run entrained 280 L/min at the glottis over 10-15 ms (4.2 x the
  jet) and its airway was 23/10/66 % at 15 ms. At +10 cmH2O the airway
  reaches 66 % room air only at about 21 ms, roughly 6 ms later, and
  even at 25 ms the glottic inflow is little more than half the PEEP5
  figure.
Made with `postproc/gas_rgb.py` via `~/fleet/results/mac/trachLESgases/anim/run.sh`
(now niced) on the p620.

## Spinal anaesthesia: glass-spine model of bupivacaine spread (added 2026-11-14)

**Superseded 2026-11-15** by the level-wall runs in the next section, which
remove the sacral drainage artefact described below. Kept for comparison.

Folder `LAM_spinal-glass-spine-bupivacaine-3mL/`. This is a separate
project from the jet-ventilation work: the spread of local anaesthetic
in the CSF under gravity as the patient is moved, after the glass-spine
teaching demonstrations. Case `~/OpenFOAM-cases/Spinal-baricity`, fleet
job `spinalGlass` on the p620 (four runs, 1 h 23 min in all, 16 ranks);
full results in `p620/spinalGlass/` on this share.

**Model.** An idealised adult dural sac: a circular tube from S2 to the
top of C7 (open there), 554 mm long, 86 mL, 7 mm wide at the sacral tip,
16 mm lumbar, 13 mm thoracic, with no cord or nerve roots. Supine, its
highest point is L4 and its lowest T8 (Hirabayashi 1995); every other
dimension is a round assumed value. 162,000 cells. The solver is
`spinalMixingFoam`, OpenFOAM's `twoLiquidMixingFoam` with gravity turned
in time to follow the posture, laminar. At 37 C: CSF 1000.3 kg/m3,
hyperbaric bupivacaine 1021.0 (from memory, not checked against a
source), plain 999.3. 3 mL is injected over 15 s at L3/4 in the
posterior midline (3.04 mL arrives). The needle jet is not resolved: the
inflow is about 0.1 m/s through a 2 mm2 patch, against about 4 m/s from
a real 25G needle. Posture timings are assumed: the first posture is
held to 30 s, and each turn takes 5 s.

**Pictures.** The sac is drawn translucent with gravity down the page,
vertebral levels marked, and the solution as nested violet shells at
0.5, 2, 6, 15 and 40 % of the injected concentration. The bars give the
share of the dose at each level. 0-180 s, one frame every 0.5 s, 8 fps
(4 x real time), 45 s. Each animation has its last frame as a PNG and a
`_mL-per-level.csv` (mL at each vertebral level every 0.5 s).

**`LAM_spinal-glass-spine-bupivacaine-3mL_hyperbaric-sitting-to-supine_0-180s_animation.mp4`**
Hyperbaric, injected sitting, laid supine at 30-35 s. It sinks to the
sacrum while sitting. At 180 s 72 % is still at S2-L5; about 15 % has
run over the lumbar crest into the thoracic hollow, T11-T6, most at T8.

**`LAM_spinal-glass-spine-bupivacaine-3mL_hyperbaric-left-to-right-lateral_0-180s_animation.mp4`**
Hyperbaric, injected in left lateral, turned through supine (30-35 s) to
right lateral (35-40 s). At 180 s it lies from S1 to T3: 60 % at L5-L1,
28 % at T12-T3. Caution: on its side the solution drains out of the
sacrum, because the wide lumbar tube's lower wall is below the narrow
sacrum's. That comes from the concentric circular sections and a level
table with no hip or shoulder tilt, and is not to be read as real.

**`LAM_spinal-glass-spine-bupivacaine-3mL_plain-sitting-to-supine_0-180s_animation.mp4`**
Plain, same postures as the first. It stays near the injection, rising
slightly while sitting. At 180 s it is at L5-L1, 70 % at L3-L4, and
never passes T12.

**`LAM_spinal-glass-spine-bupivacaine-3mL_plain-left-to-right-lateral_0-180s_animation.mp4`**
Plain, same postures as the second. At 180 s S1-T12, 83 % at L5-L1.

The 180 s end point is not a final block height: the hyperbaric
solution was still creeping cephalad at low concentration in both runs.
Made with `post/render_spine.py` via `post/Allpost.sh` in the case
folder, on the p620.

## Spinal anaesthesia: glass-spine model, level-wall sac (added 2026-11-15)

Folder `LAM_spinal-glass-spine-level-wall-bupivacaine-3mL/`. The four runs of the section above, repeated
with one change to the sac to remove the sacral drainage artefact. Fleet
job `spinalGlassLevel` on the p620 (1 h 23 min, 16 ranks); full results in
`p620/spinalGlassLevel/` on this share.

**What changed.** The sac's section is now an ellipse 16 mm wide at every
level; only its front-to-back depth varies (7 mm at the S2 tip, 16 mm
lumbar, 13 mm thoracic, as the diameters were before). With the subject
on either side the dependent wall is therefore level from S2 to C7.
Before, the sections were circles, so on its side the lumbar wall lay
4.5 mm below the sacral tip's and 1.5 mm below the thoracic wall's, and
heavy solution drained out of the sacrum for that reason alone. The sac
is now 97 mL (was 86). The constant width is a modelling choice, not
anatomy. Everything else (densities, 3 mL over 15 s at L3/4, postures,
mesh density, pictures) is as in the section above, with its caveats.

**`LAM_spinal-glass-spine-level-wall-bupivacaine-3mL_hyperbaric-left-to-right-lateral_0-180s_animation.mp4`**
Hyperbaric, left lateral, turned to right lateral at 30-40 s. The
solution now runs along a level floor in both directions and reaches the
sacral tip: at 180 s S2 holds 6 % (1 % before) and S2-S1 15 % (9 %),
L5-L1 48 % (60 %), T12-T2 36 % (28 % to T3). Cephalad limit T2 (T3 before).

**`LAM_spinal-glass-spine-level-wall-bupivacaine-3mL_hyperbaric-sitting-to-supine_0-180s_animation.mp4`**
Hyperbaric, sitting, laid supine at 30-35 s. The wider sacrum holds more:
at 180 s 75 % at S2-L5 (72 % before), with 26 % in S2 (17 %); 17 % in
the thoracic hollow T11-T6 (20 % before), most at T8.

**`LAM_spinal-glass-spine-level-wall-bupivacaine-3mL_plain-sitting-to-supine_0-180s_animation.mp4`**
Plain, same postures. Unchanged to the nearest per cent: L5-L1, 69 % at
L3-L4, never above T12. It never reaches the parts of the sac that changed.

**`LAM_spinal-glass-spine-level-wall-bupivacaine-3mL_plain-left-to-right-lateral_0-180s_animation.mp4`**
Plain, lateral. Almost unchanged: S2-T12, 88 % at L5-L1.

Each animation has its last frame (`_180s.png`) and `_mL-per-level.csv`.
