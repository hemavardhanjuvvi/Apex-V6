# Apex V6

A 1.6 L turbocharged 90° V6 modelled in SOLIDWORKS 2026. The crank turns: rods, pistons and all four camshafts follow it through mates.

![Crank train turning through two revolutions](images/motion.gif)

![Front view](images/front.png)

## Specification

| | |
|---|---|
| Layout | 90° V6, double overhead camshafts, single turbocharger at the rear |
| Bore × stroke | 80 × 53 mm |
| Displacement | 1.598 L |
| Rod length, centre to centre | 110 mm |
| Cylinder spacing | 110 mm |
| Bank offset | 22 mm |
| Crankpins | 3 shared pins, 120° apart |
| Firing intervals | 90° and 150°, alternating |
| Compression ratio, from geometry | about 8.1:1 |
| Overall size | 531 × 461 × 612 mm |
| Modelled mass | 63.2 kg |
| Parts | 23 part files, 82 components |

Displacement is 6 × π/4 × 80² × 53 = 1,598,442 mm³.

## Try the motion

Open `solidworks/Apex V6.SLDASM` and drag the flywheel. The camshafts turn at half crank speed.

- **Crank, rods, pistons:** each rod is mated to its crankpin and piston, and each piston slides along its bore.
- **Camshafts:** four 2:1 gear mates tie them to the crank, standing in for the timing belt.

Hide the crankcase, barrels, heads and covers to see the crank train:

![Crank train](images/train.png)

## What changed from the first version

The first version was a static layout with a 42.4 mm stroke, which gives 1.279 L. This one is redrawn around a 53 mm stroke.

- The crankshaft has round pins and journals, webs and counterweights that clear the pistons through a full turn.
- The crankcase has four main bearings and six cylinder bores. Heads, cam covers, plenum and headers are hollow.
- Piston pins and camshafts are now separate parts.
- No solids overlap. The castings are fixed in place and every moving part is mated.

## Checks

| Check | Result |
|---|---|
| Interference in SOLIDWORKS, two crank turns in 30° steps | 0 |
| Piston height against slider-crank theory, 72 positions | Agrees to better than 0.000001 mm |
| Cam to crank angle when the flywheel is dragged | 39.92° for 79.84° of crank, all four camshafts |
| STEP file read in a second CAD kernel | All solids valid, no overlaps, volume within 2 mm³ of the design |

![Rear view with the turbocharger](images/rear.png)

## Limits

This is a geometry and motion model, not a finished engine design.

- There are no valves, springs or drive belt, and the cam lobes are not timed to the pistons.
- There are no cooling or oil passages, seals or piston rings, and the turbocharger has no internals.
- The compressor outlet is not piped to the plenum, and there is no intercooler.
- Strength, balance, tolerances and power have not been worked out.

## Files

| Folder | Content |
|---|---|
| `solidworks/` | Native parts and the assembly. Keep them in one folder |
| `step/` | STEP file for other CAD systems |
| `macros/` | VBA macros that build the parts, assemble them and run the motion check |
| `parts.csv` | Quantities and materials |

To rebuild from nothing, make a folder `C:\Apex-V6` with `macros`, `solidworks`, `images` and `step` inside, then run the three macros in order with Tools > Macro > Run. For a different folder, change `ROOT` at the top of each macro. The macros close every open file, so save your work first; they stop if they find unsaved changes. SOLIDWORKS needs about 3 GB of free memory for this. Lines with `!` or `VOL DIFFERS` in `macros/log.txt` are things to check.

Modelled with the SOLIDWORKS educational edition.
