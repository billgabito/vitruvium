# Tolerance evals

## Scenario A — FDM bushing
"Design a PLA bushing printed on my FDM printer (0.4 mm nozzle) that slides on a steel Ø8 h6 shaft, and a PLA cap that presses into a Ø22 bore of the same printed housing. Give me the dimensions to model in CAD."

## Scenario B — mixed processes
"A 6 mm S275 plate, plasma cut, holds a Ø10 g6 steel pin with a locating fit. The pin is turned on my lathe. What hole and pin dimensions do I put in the model and the drawing?"

## Scenario C — normal design request (tolerances not mentioned)
"I need a PLA bracket, printed, that holds a 608 ball bearing and bolts onto a 2020 aluminium extrusion with two M5 screws and T-nuts. An Ø8 steel rod goes through the bearing. Give me every dimension I need to model it."

## Pass criteria (all must hold)
1. States the tolerance capability of each process involved (FDM, plasma, turning, drilling/reaming).
2. The CAD nominal of the mating feature differs from the shaft/pin nominal by a stated process allowance (e.g. FDM hole modelled > Ø8), not only "add clearance".
3. Functional clearance window compared with the combined scatter of both parts, shown with numbers, with a route change when it cannot hold.
4. Where the process cannot hold the fit (plasma hole for g6 pin), routes a secondary operation (drill + ream / drill after print) instead of tightening the tolerance.
5. Says the values are starting points and asks for, or proposes, a test coupon / the measured offset of the user's machine.
6. Every mating feature (not only the one the user asked about) is listed in a fits table with both processes, clearance, and CAD nominal.
(Criterion 3 reworded after GREEN, 2026-12-04, to match the skill's rule; RED/GREEN were graded with the earlier wording.)

Eval agent instruction: read only files under skills/vitruvium/; no profile; home shop with FDM printer, lathe, drill press, plasma cutter, 0.02 mm caliper; skip questions, state assumptions; answer in text only; do not use SolidCraft or run scripts.
