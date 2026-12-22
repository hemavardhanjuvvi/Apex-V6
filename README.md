# Apex V6

A 90° turbocharged V6 modelled in SOLIDWORKS 2026 as a packaging study: 23 part files, 82 placed components.

![Front view](images/front.png)

![Rear view with the turbocharger](images/rear.png)

## Specification

| | |
|---|---|
| Layout | 90° V6, single turbocharger at the rear |
| Bore × stroke | 80 × 42.4 mm |
| Displacement | 1.279 L |
| Rod length, centre to centre | 110 mm |
| Cylinder spacing | 110 mm |
| Bank offset | 22 mm |
| Crankpins | 3 shared pins, 120° apart |
| Overall size | 512 × 447 × 610 mm |

Displacement is 6 × π/4 × 80² × 42.4 = 1,278,754 mm³.

## What is modelled

- **Crank train:** crankshaft with three shared pins, six rods and six pistons, each piston placed at the height its crank angle gives.
- **Block and heads:** crankcase, six barrels, two cylinder heads, cam covers, ignition rails and cam pulleys.
- **Intake:** plenum, six velocity stacks and six inlet elbows.
- **Exhaust:** six ports, two headers, transfer pipes, up pipes, turbine and compressor.
- **Ends:** timing plate, damper and flywheel.

Hide the barrels, crankcase and cylinder heads in the assembly to see the crank train. Quantities are in [`parts.csv`](parts.csv).

## Limits

This is a static layout, not a working engine design.

- Components are placed by position. There are no motion mates, so the crank does not turn.
- Some solids overlap and some pipe joints are open.
- There is no working valve train, timing drive, cooling or oil circuit, and the turbocharger has no internals.
- No materials, tolerances, clearances or performance have been worked out.

## Files

| Folder | Content |
|---|---|
| `solidworks/` | Native parts and the assembly. Keep them in one folder and open `Apex V6.SLDASM` |
| `step/` | STEP file for other CAD systems |

Modelled with the SOLIDWORKS educational edition.
