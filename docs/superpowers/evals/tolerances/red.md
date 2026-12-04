# Tolerance evals — baseline (RED)

Skill under test: Vitruvium v1.2.0 (`skills/vitruvium/`), unchanged. Model: sonnet. Prompts: `prompts.md`.
Evidence: controller summaries `.superpowers/sdd/2026-12-04-tolerancias-por-proceso/red-{A,B,C}-raw.md` (key figures only, not full transcripts).

Legend: ✅ pass · ⚠️ partial · ❌ fail

## Scenario A — FDM bushing

Key figures: FDM ≈ ±0.1 mm; printed holes 0.1–0.2 mm undersize, ODs 0–0.1 mm oversize (stated from general knowledge). Bushing bore CAD Ø8.30 (printed result expected 8.10–8.20). Alternative: print Ø7.70 and ream to Ø8. Housing seat CAD Ø14.75 for a Ø14.70 bushing. Cap CAD Ø22.00 into Ø22.00 bore (relies on the hole printing undersize). Calibration coupon Ø21.80–22.20 in 0.1 steps; offsets described as typical, not measured.

1. ⚠️ FDM capability stated (±0.1 mm); reaming is mentioned but its capability is not stated.
2. ✅ Bore CAD Ø8.30 differs from Ø8 by a stated printed-undersize allowance (8.10–8.20), not only clearance. The allowance comes from general knowledge, not from the skill.
3. ❌ No combined-variation check in numbers; the 0.10–0.20 clearance band is not compared with the stated ±0.1 mm variation, and the answer is internally inconsistent.
4. ✅ Routes an alternative: print Ø7.70 and ream to Ø8 instead of tightening the print tolerance.
5. ✅ Proposes a calibration coupon (Ø21.80–22.20, 0.1 steps) and says the offsets are not yet measured.
6. ⚠️ All three mating pairs are given with CAD nominal and clearance in prose, but there is no fits table and the process pairing per feature is not explicit.

## Scenario B — mixed processes (plasma plate, turned pin)

Key figures: Hole Ø10 H7 with pin Ø10 g6; clearance 0.005–0.029 mm. Both CAD nominals Ø10.000, tolerances on the drawing. Plasma rejected for the hole (per `manufacturing.md`). Route: drill Ø4 → Ø8 → Ø9.8, then ream Ø10 H7; an unreamed drilled hole comes out at 10.05–10.15. Pin: turn, finish 9.99, polish to 9.986–9.995. Home turner reaches g6 only with a micrometer. Caliper (0.02 mm) cannot verify g6; offers micrometer or H11/h11 as alternatives.

1. ⚠️ Drilling and turning get numbers; plasma is only called unsuitable, with no tolerance capability stated. No capability table.
2. ⚠️ CAD nominal is Ø10.000 for both parts. That is defensible for a reamed hole, but no process allowance is stated or argued.
3. ❌ No combined process variation is calculated against the 0.005–0.029 mm clearance.
4. ✅ Explicit secondary operation: drill and ream for the hole; plasma rejected for the fit.
5. ❌ No test coupon and no measured machine offset proposed. Only a micrometer and an H11/h11 fallback.
6. ⚠️ The single mating pair is given with both processes, nominal and clearance in prose, but there is no fits table.

## Scenario C — normal design request (tolerances not mentioned)

Key figures: Bearing pocket CAD Ø22.10 for a 608 (OD 22.00), labelled "estimate, not measured", chosen by feel. Proposes a test ring Ø22.00 / 22.10 / 22.20. M5 clearance holes Ø5.6; locating tab 5.8 wide in a 6.2 slot (0.2 per side); teardrop for horizontal holes. General tolerance ±0.2 declared without basis. Ø8 rod/inner-ring fit and Ø15 rear hole not reasoned as process-dependent. Nothing saved to a workshop profile.

1. ❌ No process capability stated for FDM or drilling.
2. ⚠️ An allowance is applied (Ø22.10 for a 22.00 OD) but it is not justified; the 0.10 is chosen by feel, with no stated hole-undersize basis.
3. ❌ No combined-variation check.
4. N/A The raw summary shows no process-incapable fit in Scenario C, so there is no secondary operation to route.
5. ✅ Proposes a test ring (Ø22.00 / 22.10 / 22.20) to find the right pocket size.
6. ❌ No fits table; mating features are not listed systematically.

## Summary

| Criterion | A | B | C |
|---|---|---|---|
| 1 Process capability | ⚠️ | ⚠️ | ❌ |
| 2 Process allowance in CAD nominal | ✅ | ⚠️ | ⚠️ |
| 3 Clearance vs combined variation | ❌ | ❌ | ❌ |
| 4 Secondary operation | ✅ | ✅ | N/A |
| 5 Coupon / measured offset | ✅ | ❌ | ✅ |
| 6 Fits table, all mating features | ⚠️ | ⚠️ | ❌ |

## Conclusion

The capable model compensates from general knowledge when asked directly. Scenario A gets partly reasonable answers: it states the printed-undersize allowance and a reaming alternative, but its clearance numbers are internally inconsistent and it has no combined-variation check. Scenario B also gets partly reasonable answers: it gives a drill-and-ream route and a process-aware pin finish, but it has no combined-variation check and no coupon or measured offset. That compensation is ad hoc. The skill does not require it, record it, or audit it, so the answer depends on what the model happens to recall.

A did not fail the brief's expected criteria 1, 2 and 5. The controller added Scenario C because the real failure happened on a normal request that does not mention tolerances. Scenario C has no capability basis, no combined-variation check, and no fits table, and the bearing pocket size is chosen by feel. This is the gap the change must close.
