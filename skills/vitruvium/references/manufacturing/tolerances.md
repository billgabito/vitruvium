# Tolerances by manufacturing process (steps E, G, J)

Every process has its own accuracy. A fit is designed for the processes that make **both** parts, not for an ideal machine. A hole modelled at Ø8.00 for an Ø8 shaft fits only if the process makes it exactly Ø8.00 — no process does.

## The rule

For every mating feature (shaft/hole, pin/slot, tab/slot, snap, press fit, sliding joint, thread, gasket groove):

1. **Know each part's process** — from its route (`06-manufacturing/routes.md`). Different processes on the two parts are normal (turned pin in a printed hole).
2. **Take each process's capability** — the workshop profile's measured value first (`machines[].accuracy`, `fit_offsets`); otherwise the table below, marked "typical, not measured".
3. **Choose the function** — press, location, sliding, free/clearance — and its target clearance (negative = interference).
4. **Check it can hold**: the target range must be wider than the combined variation of both parts (worst case: sum of both tolerances; RSS only for ≥ 4 contributors or production lots). If it cannot hold, do not tighten the number — change the route: drill after print, drill + ream, machine the bore, use a catalog bushing or dowel, or redesign to a clearance fit with a retainer.
5. **Compensate the model**: CAD nominal = target size + the process's systematic bias (e.g. FDM holes come out undersize → model them larger). The CAD is what the machine receives; it must already contain the allowance.
6. **Write it down** in `06-manufacturing/fits.md` (one row per fit) and put the functional tolerance on the drawing. Only fits the workshop can measure (`manufacturing.md`, Measurement).

## Typical capability (starting points — replace with measured values)

| Process | Typical tolerance | Systematic bias / notes |
|---|---|---|
| FDM (desktop, 0.4 nozzle) | ±0.2–0.5 mm, or ±0.5 % | Holes print undersize 0.1–0.3 mm; outer sizes slightly oversize; Z steps in layer height; first layer flares (elephant foot) — chamfer bottom edges |
| SLA/DLP resin | ±0.05–0.15 mm | Post-cure shrink; holes slightly undersize |
| SLS / MJF (nylon) | ±0.3 mm, or ±0.3 % | Powder in small holes; holes < Ø2 unreliable |
| CNC milling | ±0.05–0.1 mm (ISO 2768-m); ±0.01–0.02 with care | Internal corner radius = tool radius |
| Manual milling | ±0.05–0.1 mm | Depends on DRO and operator |
| Turning | ±0.02–0.05 mm on Ø; ±0.1 mm on length | IT7–IT8 achievable with care |
| Drilling (twist drill) | +0.05 to +0.25 mm oversize, not round | Not a location fit; ream for H7 |
| Reaming | H7 | Needs pre-drill 0.2–0.3 mm under |
| Laser cutting (sheet) | ±0.1–0.2 mm | Kerf 0.1–0.3 mm; small taper |
| Plasma cutting | ±0.5–1 mm | Taper and HAZ; holes not for fits — drill after |
| Waterjet | ±0.1–0.25 mm | Taper on thick plate |
| Press-brake bending | ±0.5 mm per bend, ±1° | Errors add along each bend in the chain |
| Welded fabrication | ±1–3 mm (ISO 13920 class B ≈ ±2 mm for 400–1000 mm) | Distortion; machine critical faces after welding |
| Sand casting | ±1–2 mm (ISO 8062) | Machine all fit surfaces |

## FDM fits (diametral clearance, typical desktop printer, before calibration)

| Function | Clearance on diameter | Note |
|---|---|---|
| Press (printed into printed) | 0.0–0.1 mm | Lead-in chamfer; prone to cracking along layers |
| Snug / location | 0.15–0.2 mm | |
| Sliding / rotating | 0.3–0.4 mm | Holes printed vertical (axis along Z) are roundest |
| Free / clearance | 0.5–0.6 mm | |
| Metal shaft in printed hole | add the printer's hole offset (above) to the clearance | Or drill/ream the hole after printing for precision |
| Bolt clearance hole | screw Ø + 0.4–0.6 mm | |

Example: PLA bushing sliding on an Ø8 h6 shaft (Ø7.991–8.000). Target clearance 0.3 mm → hole Ø8.3; printer prints holes 0.15 mm undersize (measured) → **model Ø8.45**. Unmeasured printer → model Ø8.45 and print the coupon first, or print Ø7.8 and ream to Ø8.3.

## Test coupon (calibration real hardware needs)

FDM, resin and laser/plasma kerf depend on the specific machine, material, nozzle and settings. Before the first precise fit on a machine-material pair without a measured offset:

1. Model a parametric coupon: a plate with holes and matching pins Ø3, Ø5, Ø8, Ø10 (the sizes the project uses), each in steps of 0.1 mm around nominal; for cutting, a slot set and a square of known size to measure kerf.
2. Make it with the same settings as the parts, measure with the workshop's instruments, and try the fits by hand.
3. Save to the workshop profile: `fit_offsets` (hole and shaft bias per size range, material, nozzle, layer height, date) and which clearance gave press / sliding / free.
4. Use those values from then on. Re-run when the machine, material or settings change.

When there is no time for a coupon, say the fits are unverified, and prefer a feature that can be fixed after making (ream, drill, sand) over one that cannot.

## Drawings

Put the general tolerance of the process in the title block (ISO 2768-m for machined parts; for prints, a note such as "general ±0.3 mm unless stated"). Do not put a machining tolerance class (H7, g6) on a feature whose process cannot reach it unless the route includes the operation that does (ream, bore, grind).
