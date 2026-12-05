# Jet ventilation CFD figures

Still images and animations from OpenFOAM simulations of jet ventilation
of the airway, and of the spread of spinal bupivacaine in a glass-spine
model.

![Gas mixture in the trachea and main bronchi 20 ms after a 4 bar Biro catheter jet starts, with a model glottis and 5 cmH2O PEEP](LES_trachea-biro-4bar-PEEP5-glottis-inc/LES_trachea-biro-4bar-PEEP5-glottis-inc_gas-mixture-RGB_20.00ms.png)

*Biro catheter jet at 4 bar in an adult trachea with a model glottis and
5 cmH2O PEEP, wall-modelled LES: the gas mixture 20 ms after the jet starts
(the last frame of
[the animation](LES_trachea-biro-4bar-PEEP5-glottis-inc/LES_trachea-biro-4bar-PEEP5-glottis-inc_gas-mixture-RGB_0-20.00ms_animation.mp4)).
Blue is room air, green jet O2 and red lung gas, mixing as additive
colours. By now the trachea above the catheter tip is all room air drawn
in through the glottis. Below it is mostly air with some jet O2 and lung
gas, and the left main bronchus still holds the most lung gas (orange).*

![Flow direction in the same airway at 20 ms: red towards the lungs, blue towards the mouth](LES_trachea-biro-4bar-PEEP5-glottis-inc/LES_trachea-biro-4bar-PEEP5-glottis-inc_flow-direction_20.00ms.png)

*The same run at the same moment, coloured by flow direction: speed along
the airway, red towards the lungs and blue towards the mouth, with
in-plane streamlines (the last frame of
[the flow-direction animation](LES_trachea-biro-4bar-PEEP5-glottis-inc/LES_trachea-biro-4bar-PEEP5-glottis-inc_flow-direction_0-20.00ms_animation.mp4)).
Room air is drawn in through the glottis as a fast stream along both sides
of the catheter, about 170 L/min, 2.5 times the 67 L/min jet. Below the tip
the jet core fills the middle of the trachea, and patches of flow back
towards the mouth persist along the walls and at the bronchial entrances.
About 69 % of the flow goes down the right main bronchus.*

![Static pressure on the laryngoscope mid-plane at 20 ms, Lindholm laryngoscope with a jet cannula, model glottis and 4 mm tracheal stenosis](LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis/LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_pressure-midplane_20.00ms.png)

*Jet ventilation at 3 bar O2 through a cannula on a Lindholm laryngoscope,
with a model glottis and a 4 mm stenosis 40 mm below it, wall-modelled LES:
static pressure on the laryngoscope's mid-plane 20 ms after the jet starts
(the last frame of
[the pressure animation](LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis/LES_lindholm-trachea-gap3mm-tilt10-glottis-stenosis_pressure-midplane_0.25-20.00ms_animation.mp4)).
The scale is cmH2O relative to the room, with contours every 2 cmH2O. The
trachea between the glottis and the stenosis has filled to about
14 cmH2O and is still rising. Almost all of that pressure is lost across
the ring, and the trachea below it stays near room pressure.*

![Numerical schlieren of the shock cells at the tip of a 4 bar jet catheter](LES_centred-4bar/LES_centred-4bar_shockcells_schlieren_1.976ms.png)

*Shock cells at the catheter tip: a numerical schlieren (|grad rho|,
clipped at 1.2e4 kg/m4) of the first 12 mm beyond a 1 mm nozzle at 4 bar,
centred-jet LES, instantaneous at 1.976 ms. The nozzle is choked and
underexpanded: it discharges at 211 kPa into 101 kPa. So the gas leaves at
the speed of sound and then relaxes through a train of expansion fans and
oblique shocks, the "Mach diamonds", peaking at Mach 2.7. The cells are
about 1.5 mm apart, and five or six of them survive before turbulence
breaks the supersonic core up.*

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
