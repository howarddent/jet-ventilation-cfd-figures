# Jet ventilation CFD figures

Still images and animations from OpenFOAM simulations of jet ventilation
of the airway, and of the spread of spinal bupivacaine in a glass-spine
model.

**[CAPTIONS.md](CAPTIONS.md) explains every figure: the case, settings,
turbulence model and what to read from it. Read its opening section first.**
The runs use different turbulence models (`LES_` and `LAM_`
prefixes), and that changes what each picture can show.

## Layout

Each case has a folder named after its filename prefix. Within a folder,
`*_animation.mp4` is a time series and a `.png` with the same stem is
usually its last frame or a time average.

| Prefix | Cases |
|---|---|
| `GEOM_` | Geometry of the Lindholm laryngoscope with a jet cannula |
| `LES_` | Wall-modelled LES (WALE): free and confined jets, stenoses, trachea and bronchi (Biro catheter, Lindholm laryngoscope), bench rig |
| `LAM_` | Laminar two-liquid glass-spine model of spinal anaesthetic spread |

## Selection

This is a selection of the final results. Interim renders of runs that
were later extended, preview animations, the superseded first
glass-spine geometry and the RANS and URANS cases (`RANS_`, `URANS_`)
are left out, so `CAPTIONS.md` mentions some files that are not in this
repository.

The videos are stored with [Git LFS](https://git-lfs.com/). Install it
before cloning, or the `.mp4` files will check out as small pointer files.

These are research figures from models, not clinical guidance.
