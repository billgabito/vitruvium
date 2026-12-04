# Design in context: the neighbours and the system simulation (steps A, D, E, F, H)

A part never works alone. What comes before it and after it sets its loads, speeds, angles, disturbances and space. A part designed alone can be correct on paper and fail in the machine. Example: a guide between a supply reel and a take-up reel, designed only for the short piece of cable between them, ignores how the cable angle sweeps as each reel empties or fills, the tension jerks at start and stop, and the oscillation the reels inject. Design the requested part, but always **inside its system**, with the neighbours present and simulated.

## 1. Context map (phase A, before concepts)

From the user's first information (messages, photos, video, drawings), list every element that **acts directly on the part or is acted on by it**:

- **Upstream**: what feeds it (material, force, motion, flow) — supply reel, motor, conveyor, previous station.
- **Downstream**: what it feeds or drives — take-up reel, next station, load.
- **Around**: what supports it, limits its space or disturbs it — frame, guards, operator, heat, dust, vibration.

An element is **in** when it changes a load, motion, position, speed, temperature or geometric limit of the part anywhere in its operating range. It is **out** when removing it changes nothing in the part's behaviour; say why in one line.

For each element in, write in `01-requirements/context.md`:

| Element | Relation | What it imposes on the part | How it varies over operation | Source |
|---|---|---|---|---|
| Supply reel Ø300–500 | upstream | cable angle, back tension, oscillation across the reel width | angle sweeps as the reel empties; tension jumps at start/stop | user video (assumed values marked) |

Add a context sketch (SVG, one view per plane that matters) and show it to the user with the black box. Missing data about a neighbour is a question — one at a time, only if it changes the design; otherwise an assumption, marked, with a range wide enough to cover it.

## 2. Neighbours in the model (phase E)

Model each neighbour in the context map as a **context body**: simplified, but with true geometry where it interacts (reel flange and core, its minimum and maximum winding diameter, its position and axis; the spider arms; the frame rails). It is not fabricated and not in the BOM.

- ID code `CX` (context element), `type: "context"`, `source: "existing"` in `parts.json`, with `function` = what it imposes on the part, and `requirements` it drives. The viewer shows them in their own group, which can be hidden.
- Its moving joints (reel rotation, diameter change, arm swing) go in `motion.json` like any other part, so the animation and the collision check include them.

## 3. System simulation (phase F, and again after every change)

Simulate the part **with its neighbours**, starting from the user's data in the context map. Choose the simplest simulation that answers the question; go further only when it does not:

| Question | Simulation | Tool |
|---|---|---|
| Does geometry hold over the whole range? (angles, clearances, wrap, reach) | kinematic sweep: each varying neighbour from its min to its max, every combination of extremes | SolidCraft motion study; viewer full-range check; or a short script in `05-simulation/system/` |
| What loads reach the part? | quasi-static balance at each corner of the operating envelope (tension, friction, weight, spring forces) | hand calc or script; loads then go to `scripts/fea.py` |
| What happens in transients? (start, stop, jerk, oscillation, slack, impact) | lumped-parameter time simulation (masses, springs, dampers, friction, motor torque curve), plain Python time stepping | script in `05-simulation/system/` |
| Does it resonate? | natural frequencies of the part and its supports vs the excitation from the neighbours (speeds, pulses) | hand calc or `fea.py` modal |
| Is the part strong and stiff under those loads? | FEA with the loads from the system, not invented ones | `scripts/fea.py` |

Rules:

- **Inputs are traceable**: every input of the simulation comes from `context.md` (user data, measurement, catalog) or is a marked assumption. Assumed inputs get a sensitivity run (low/high); if the result changes the design, ask the user for that value.
- **Scenarios**: normal operation at both ends of every range, start, stop, and the foreseeable faults (empty reel, slack cable, jam, sensor lost).
- **Outputs**: `05-simulation/system/<version>/` with the script or study, `inputs.json`, `results.json` and a short `summary.md` (what was simulated, scenarios, key numbers, what was not simulated). Put the key numbers in the changelog entry.
- **Show it**: the neighbours move in the viewer; for transients, a plot (PNG) of the key signal over time.

## 4. Simulation drives the decisions

- **Alternatives (D)**: each concept is simulated in the same system and scenarios; the decision matrix uses those numbers.
- **Optimizations**: a change is accepted only if the system simulation, re-run, shows it is better and breaks nothing elsewhere in the system.
- **Reviews (H)**: the system reviewer and the auditor judge the design from the simulation results, not from the designer's explanations.

Depth follows destiny (`process/interview.md`): a concept prototype needs the context map and the kinematic sweep; a functional prototype adds loads and the main transient; a final part adds every scenario and resonance.

## 5. The system reviewer

Before the concept is chosen (end of A) and before every audit (H), an independent **system reviewer** (`agents/vitruvium-system-reviewer.md`) works only from the files:

1. From the user's original information (`inputs/`, `01-requirements/black-box.md`, messages copied into the project), it builds its **own** list of neighbours, without reading `context.md` first.
2. It compares that list with `context.md`: a neighbour that acts on the part and is missing is a blocker.
3. It checks that every neighbour in the context map is in the model and in the simulation, that the scenarios cover the operating range and the faults, that every input is traced or marked as assumed with a sensitivity run, and that proposals and optimizations cite simulation results.

Its findings go into the same loop as the auditor's (`quality/audit-gate.md`).
