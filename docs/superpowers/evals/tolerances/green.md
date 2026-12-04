# Tolerance evals — GREEN (after skill change)

Skill under test: Vitruvium on branch feat/tolerancias-por-proceso (commit 1880253). Model: sonnet. Prompts: `prompts.md` (unchanged from RED). Text-only eval: no project folder exists, so no `fits.md` file is written; fits appear inline in the answer.
Evidence: controller summaries `.superpowers/sdd/2026-12-04-tolerancias-por-proceso/green-{A,B,C}-raw.md` (key figures only, not full transcripts).

Legend: ✅ pass · ⚠️ partial · ❌ fail · N/A not applicable

Cycles: 0. The controller instructed not to change the skill, so no fix-and-rerun cycle was run. Grading was revised once after the controller corrected the green-B summary (B5 changed from ❌ to ⚠️); no skill change was made.

## Scenario A — FDM bushing

Key figures: cites `tolerances.md`. Unmeasured printer: typical biases hole −0.2 mm, OD +0.05 mm (made − modelled), assumed scatter ±0.1 mm per part, all marked "unverified". Bushing: target actual clearance 0.30 mm, window 0.2–0.4 mm; hole Ø8.3 actual → CAD Ø8.50 (8.3 − (−0.2)). Reaming to H7 in PLA rejected. Plan B: model Ø7.9, drill Ø8.2, measure. Cap press: press window 0.1 mm vs combined scatter 0.4 mm → cannot hold, so the route changes to 4 crush ribs. Housing bore CAD Ø22.20 (target 22.0, bias −0.2); cap body CAD Ø21.75; rib tips CAD Ø22.15. Coupon Ø8 and Ø22 over −0.2 to +1.0, with gauge pins, recording bias and scatter. Fits table present, but without a process-variation column.

1. ⚠️ FDM bias and scatter are stated; drill and ream capability are not quantified.
2. ✅ Bushing CAD Ø8.50 and housing CAD Ø22.20 differ from their targets by explicit bias values (−0.2 mm, +0.05 mm).
3. ⚠️ A numeric check is shown, but at the assumed ±0.1 mm scatter it does not guarantee the 0.2–0.4 mm window; the answer defers to the coupon. The criterion (clearance ≥ combined variation) is not met at the stated scatter.
4. ✅ Routes a change where the process cannot hold the fit: 4 crush ribs for the cap press, and drill Ø8.2 after printing Ø7.9 for the bushing. Reaming to H7 in PLA is rejected.
5. ✅ Coupon Ø8 and Ø22, −0.2 to +1.0, gauge pins; records bias and scatter; all values marked unverified.
6. ⚠️ Fits table covers all three mating pairs with both processes, target clearance and CAD nominals, but has no process-variation column.

## Scenario B — mixed processes (plasma plate, turned pin)

Key figures: cites `tolerances.md`. Plasma ±0.5–1 mm; holes not for fits, so the hole is removed from the plasma DXF (2 mm mark only). Route: drill Ø5 → Ø9.8 (0.2 mm under) → ream Ø10 H7. Model: hole Ø10.000 (reamer bias ≈ 0, not compensated); pin Ø9.990 (mid-g6). Drawing Ø10 H7 / Ø10 g6; plasma contour note "general ±1 mm"; ISO 2768-m for machined features. Fits row: both processes, clearance 0.005–0.029 mm, variations (lathe ±0.01–0.02 mm, reamer ≈ +0.005 mm), CAD nominals, drawing tolerances, check. Caliper cannot verify g6: options are a ground h6 rod (recommended, deletes the operation), a micrometer, or fit-to-hole. Position dimensioned from drilled features, not from the plasma edge.

1. ⚠️ Plasma, lathe and reamer capabilities are stated with numbers; drilling appears only as route steps, with no tolerance capability stated.
2. ✅ The pass rests on two stated choices: the hole is modelled at Ø10.000 because the reamer bias is stated as ≈ 0 and not compensated, and the pin is modelled at Ø9.990, the mid-g6 value, with the reason stated.
3. ⚠️ The variations are listed in the fits row (lathe ±0.01–0.02 mm, reamer ≈ +0.005 mm), but the combined variation is not computed against the 0.024 mm window. This is the same gap as in RED.
4. ✅ Drill and ream for the hole; plasma hole removed from the DXF.
5. ⚠️ States that the machine capabilities are typical values, not measured in the shop, and that nothing was verified (starting points). Proposes checking the hole with the pin as a gauge and marking the fit unverified. No coupon and no measured offset is proposed for the lathe or reamer, so the second half of the criterion is only partly met.
6. ✅ The single mating pair is given as a complete fits row: both processes, clearance, variation, CAD nominals, drawing tolerances and check.

## Scenario C — normal design request (tolerances not mentioned)

Key figures: cites `tolerances.md`. Unmeasured printer: typical bias holes −0.2 mm, pins and outsides 0 to +0.1 mm; every fit marked "unverified". Bias applied to hole diameters only; other dimensions nominal with a general ±0.3 mm note. Bearing pocket: target actual Ø21.95 mm (≈ 0.05 mm interference on the 22.0 mm OD; press window 21.90–22.00 mm) → CAD Ø22.15. States that the 0.10 mm window is narrower than typical scatter ±0.2 mm, so it is not guaranteed; coupon Ø21.9–22.5 in 0.1 steps, measured with drill shanks or gauge pins. Fallback: retaining compound (Loctite 603), since PLA creeps; do not drill out (oversize ruins the scatter). M5 holes: target actual Ø5.5 (ISO 273 medium) → CAD Ø5.7; position ±0.3 mm is enough because the T-nuts float. Ø8 rod: runs into a steel inner ring (catalogue fit) and passes free through the Ø18.5 shoulder opening, so no printed fit. Export tessellation is fine; print with bearing axis vertical.

1. ✅ FDM bias and scatter stated; M5 holes tied to ISO 273 medium class.
2. ✅ Bearing pocket CAD Ø22.15 and M5 CAD Ø5.7 differ from targets by stated bias values.
3. ⚠️ The pocket window (0.10 mm) is compared with scatter (±0.2 mm) and found not guaranteed; the answer defers to a coupon. The criterion is not met at the stated scatter.
4. ⚠️ Process-incapable fit identified; the fallback is a retaining compound, with the instruction not to drill out. No machined secondary operation is routed.
5. ✅ Coupon Ø21.9–22.5 in 0.1 steps, measured with gauge pins or drill shanks.
6. ⚠️ No explicit `fits.md` table, but every mating feature is addressed with process, target and CAD nominal. Partial by the controller's grading note.

## Summary

| Criterion | A RED | A GREEN | B RED | B GREEN | C RED | C GREEN |
|---|---|---|---|---|---|---|
| 1 Process capability | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ❌ | ✅ |
| 2 Process allowance in CAD nominal | ✅ | ✅ | ⚠️ | ✅ | ⚠️ | ✅ |
| 3 Clearance vs combined variation | ❌ | ⚠️ | ❌ | ⚠️ | ❌ | ⚠️ |
| 4 Secondary operation | ✅ | ✅ | ✅ | ✅ | N/A | ⚠️ |
| 5 Coupon / measured offset | ✅ | ✅ | ❌ | ⚠️ | ✅ | ✅ |
| 6 Fits table, all mating features | ⚠️ | ⚠️ | ⚠️ | ✅ | ❌ | ⚠️ |

GREEN totals: 9 ✅, 9 ⚠️, 0 ❌ (out of 18 cells, with 0 N/A).

## Conclusion

The skill change improves all three scenarios. The RED failure in C1 (no process capability) is now ✅, C6 (no fits table) improved to ⚠️, C2 (allowance without basis) is now ✅, and the secondary-operation routing (A4, B4) keeps passing. C4 moves from N/A to ⚠️ because the skill now identifies the bearing pocket as process-incapable. Criterion 3 (clearance against combined variation, with numbers) is still only partially met in all three scenarios: the checks are shown, but at the assumed scatter the windows are not guaranteed and the answers defer to a coupon.

No criterion fails outright. B5 was re-graded from ❌ to ⚠️ after the controller's correction to the Scenario B summary: the answer states the values are typical and unverified and proposes checking the hole with the pin as a gauge, but proposes no coupon or measured offset for the lathe or reamer. Whether the pin-gauge check counts as a test is a judgement call; if the controller counts it, B5 becomes ✅. The brief expected 5 of 5 in both A and B; the GREEN result is 9 ✅, 9 ⚠️, 0 ❌, so this is not fully met. The skill was not changed in this task.

Each scenario was run once, with one model (sonnet), so these are single-sample results. In Scenario A the only grade that changed from RED is A3 (❌ to ⚠️).
