# Tolerances by manufacturing process (steps E, G, J)

Every process has its own accuracy. A fit is designed for the processes that make **both** parts, not for an ideal machine. A hole modelled at Ø8.00 for an Ø8 shaft fits only if the process makes it exactly Ø8.00 — no process does.

## The rule

For every mating feature (shaft/hole, pin/slot, tab/slot, snap, press fit, sliding joint, thread, gasket groove):

1. **Know each part's process** — from its route (`06-manufacturing/routes.md`). Different processes on the two parts are normal (turned pin in a printed hole).
2. **Take each machine's capability**, best source first: values the user set (`source: manual`) → measured with the coupon (`source: measured`) → typical values for that machine model, researched and saved in the profile (`source: typical`) → the generic table below. Use the best one available by default; never stop a design to ask for a coupon or for custom values. → "Typical values by default, custom values any time" below.
3. **Choose the function** — press, location, sliding, free/clearance — and its target clearance with the window that still works (e.g. sliding 0.2–0.4; negative = interference).
4. **Check it can hold**: remove the systematic bias first (step 5); what is left is the scatter (repeatability). The functional window (largest − smallest clearance that still works) must be wider than the combined scatter of both parts — worst case: sum of both full bands (each ±0.1 part contributes 0.2; two parts → 0.4); RSS only for ≥ 4 contributors or production lots. With typical values the check is an estimate (they mix bias and scatter): use them, say so in `fits.md`, and prefer fits that can be corrected after making (drill, ream, sand, crush ribs). If it cannot hold, do not tighten the number — change the route: drill after print, drill + ream, machine the bore, use a catalog bushing or dowel, use a compliant feature that absorbs the scatter (crush ribs, slotted or split bore — printed press fits), or redesign to a clearance fit with a retainer or retaining compound.
5. **Compensate the model**: bias = size as made − size modelled (signed; FDM holes ≈ −0.1 to −0.3, pins ≈ 0 to +0.1). CAD nominal = target size − bias, for holes and pins alike (hole bias −0.15 → model the hole 0.15 larger). The CAD is what the machine receives; it must already contain the allowance.
6. **Write it down** in `06-manufacturing/fits.md`, one row per fit: `fit | part A (process) | part B (process) | function | target clearance | process variation (source) | CAD nominal A | CAD nominal B | drawing tolerance | check`. Put the functional tolerance on the drawing. Only fits the workshop can measure (`manufacturing.md`, Measurement).

## Typical values by default, custom values any time

The default is **typical values for the user's own machines**, not a generic process. The user can replace them whenever they want.

1. **Research once per machine.** When a machine enters the profile with its brand and model (or is first needed for a fit), look up its typical tolerances: the manufacturer's stated accuracy first, then the defaults its maker ships for it (slicer profile: XY/hole compensation, kerf for cutters), then independent tests that measured it. Data rules of `catalog-search.md` apply. Model unknown or nothing found → the generic table below for its process.
2. **Save them** in the profile under that machine (`accuracy`, `fit_offsets`) with `source: typical`, `ref` (URL or document) and `date`; per material and nozzle where it matters.
3. **Tell the user in one line, without stopping:** "Using typical tolerances for your <model> (<ref>): holes −0.15 mm, general ±0.2 mm. You can change them any time." Then go on with the design.
4. **Custom values any time:** the user can say it in the conversation ("my holes come out 0.1 smaller", "use ±0.05 on the lathe") or edit the profile file (`~/.vitruvium/workshops/<name>.yaml`). Save what they say with `source: manual` and the date. Manual values win over everything until the user changes them; never overwrite them with typical or measured values without asking.
5. **Measured values** from the test coupon are saved with `source: measured`; offer the coupon when a fit is tight or a typical value proved wrong.

Every row of `fits.md` says which source its numbers came from.

## Typical capability by process (generic fallback — used only when the machine has no values)

| Process | Typical tolerance | Systematic bias / notes |
|---|---|---|
| FDM (desktop, 0.4 nozzle) | ±0.2–0.5 mm or ±0.5 %, whichever is larger | Holes print undersize 0.1–0.3 mm; outer sizes slightly oversize; Z steps in layer height; first layer flares (elephant foot) — chamfer bottom edges |
| SLA/DLP resin | ±0.05–0.15 mm | Post-cure shrink; holes slightly undersize |
| SLS / MJF (nylon) | ±0.3 mm or ±0.3 %, whichever is larger | Powder in small holes; holes < Ø2 unreliable |
| CNC milling | ±0.05–0.1 mm typical; ±0.01–0.02 with care | Title-block ISO 2768-m is looser (±0.1–0.3 mm up to 120 mm) — tolerance fits explicitly; internal corner radius = tool radius |
| Manual milling | ±0.05–0.1 mm | Depends on DRO and operator |
| Turning | ±0.02–0.05 mm on Ø; ±0.1 mm on length | IT7–IT8 achievable with care |
| Drilling (twist drill) | +0.05 to +0.25 mm oversize, not round | Not a location fit; ream for H7 |
| Reaming | H7 | Pre-drill 0.2–0.3 mm under (hand reamer 0.1–0.2 mm under); in plastics the hole closes after reaming — H7 not held |
| Laser cutting (sheet) | ±0.1–0.2 mm | Kerf 0.1–0.3 mm; small taper |
| Plasma cutting | ±0.5–1 mm | Taper and HAZ; holes not for fits — drill after |
| Waterjet | ±0.1–0.25 mm | Taper on thick plate |
| Press-brake bending | ±0.5 mm per bend, ±1° | Errors add along each bend in the chain |
| Welded fabrication | ±1–3 mm (ISO 13920 class B: ±2 mm for 30–400 mm, ±3 mm for 400–1000 mm) | Distortion; machine critical faces after welding |
| Sand casting | ±1–2 mm (ISO 8062) | Machine all fit surfaces |

## FDM fits (actual diametral clearance after printing — typical, not measured)

These are the clearances the parts must have **after** printing. The CAD is never these numbers: every printed feature gets its own bias (rule step 5): CAD = target − bias, bias signed as made − modelled (holes negative → model larger; pins positive → model smaller). Two printed parts → apply both.

| Function | Actual clearance on diameter | Note |
|---|---|---|
| Press (printed into printed) | −0.1 to 0.0 mm (interference) | Lead-in chamfer; prone to cracking along layers — prefer a metal pin |
| Press (metal part — bearing OD, dowel — into printed) | −0.05 to −0.15 mm on crush-rib tips (3–6 ribs); plain bore 0 to −0.05 | Plain bore rarely holds the window — prefer ribs; PLA creeps, so add a shoulder or retainer for axial load |
| Snug / location | 0.1–0.2 mm | |
| Sliding / rotating | 0.2–0.4 mm | Holes printed vertical (axis along Z) are roundest; horizontal holes sag at the top — use a teardrop or drill after |
| Free / clearance | 0.5–0.6 mm | |
| Bolt clearance hole | screw Ø + 0.4–0.5 mm actual for M3–M5 (ISO 273 medium: M3 +0.4, M4–M5 +0.5, M6 +0.6, M8–M10 +1.0, M12–M16 +1.5) | Compensate the hole bias in CAD |
| Precision (location on a metal shaft) | not from the printer | Print undersize and drill or ream after |

Example: PLA bushing sliding on an Ø8 h6 shaft (Ø7.991–8.000). Target actual clearance 0.3 mm (window 0.2–0.4) → hole Ø8.3; the printer's measured hole bias is −0.15 (coupon scatter ±0.05) → CAD = 8.3 − (−0.15) = **model Ø8.45**; worst case 0.25–0.36 mm, inside the window. No manual or measured value → use the printer's typical bias from the profile (e.g. −0.2) → model Ø8.5, write "typical" in `fits.md`, and mention once that the user can set their own value or print the coupon. Or model Ø7.9 and open it after printing: drill Ø8.1, measure, and step to Ø8.2 only if tight — twist drills cut 0.05–0.25 oversize, so one Ø8.2 pass can reach 0.46, outside the window. Do not ream a PLA sliding fit to H7: on h6 it is near zero clearance.

## Test coupon (calibration real hardware needs)

FDM, resin and laser/plasma kerf depend on the specific machine, material, nozzle and settings. The coupon is optional: offer it when a fit is tight or a typical value proved wrong; never block a design on it.

1. Model a parametric coupon: a plate with holes and matching pins Ø3, Ø5, Ø8, Ø10 (the sizes the project uses), each from −0.2 to +1.0 mm around nominal in 0.1 mm steps; holes in the same orientation as the real part (vertical and horizontal if both are used); export with fine tessellation (coarse STL facets make holes undersize). For cutting, a slot set and a square of known size to measure kerf.
2. Make it with the same settings, material and orientation as the parts, measure holes with gauge pins or drill shanks (calipers read small printed holes poorly), pins with a micrometer or caliper, and try the fits by hand. Note the scatter between repeats, not only the mean.
3. Save to the workshop profile with `source: measured`: `fit_offsets` (hole and shaft bias = measured − modelled, signed, per size range, material, nozzle, layer height, date) and, for press / sliding / free, the measured actual clearance (press_mm, sliding_mm, free_mm; the CAD size follows from CAD = target − bias).
4. Use those values from then on. Re-run when the machine, material or settings change.

Without a coupon or manual values, say the fits rest on typical values, and prefer a feature that can be fixed after making (ream, drill, sand) over one that cannot.

## Drawings

Put the general tolerance of the process in the title block (ISO 2768-m for machined parts; for prints, a note such as "general ±0.3 mm unless stated"). Do not put a machining tolerance class (H7, g6) on a feature whose process cannot reach it unless the route includes the operation that does (ream, bore, grind).
