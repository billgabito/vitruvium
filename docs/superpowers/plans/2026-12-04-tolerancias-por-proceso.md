# Tolerancias por técnica de fabricación — Plan de implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Que Vitruvium dimensione cada ajuste entre piezas según la capacidad real de la técnica que fabrica cada pieza (FDM, SLA, CNC, torno, láser, plasma, plegado, soldadura…), y que lo modelado en CAD ya incluya la compensación del proceso — para que las piezas impresas o mecanizadas encajen a la primera.

**Problema actual (verificado en el repo, v1.2.0):** la skill solo exige que una tolerancia sea *medible* en el taller (`manufacturing.md:30`, `SKILL.md:119`, `design-errors.md:26`). No hay ninguna regla que diga (a) qué tolerancia *alcanza* cada proceso, (b) que el modelo de un agujero impreso debe ir más grande que el eje, ni (c) cómo calibrar la impresora concreta. Resultado real: piezas FDM modeladas a cota nominal que no encajaron.

**Architecture:** La skill es Markdown que lee un agente; no hay código que cambiar. Se añade una sola referencia nueva (`references/manufacturing/tolerances.md`) con la regla, la tabla de capacidad por proceso y el procedimiento de probeta, y se cablea en los puntos donde el flujo ya decide fabricación: SKILL.md (paso G y no negociables), `manufacturing.md`, perfil de taller, catálogo de errores, auditoría y auditor. Los valores medidos de cada máquina del usuario viven en su perfil (`~/.vitruvium/`), no en la skill.

**Tech Stack:** Markdown + YAML (plantilla). Verificación por evaluación con subagente (RED antes, GREEN después), al estilo superpowers:writing-skills.

**Spec:** el pedido de William (2026-12-04): «debes tener en cuenta las tolerancias de acuerdo a la técnica de fabricación… cada técnica de fabricación tiene sus propias tolerancias».

## Global Constraints

- Repo: `~/Desktop/mechanical-design-skill`, rama `main`. Contenido de la skill en **inglés** (como el resto); el plan y los mensajes al usuario en español.
- Los datos del usuario nunca van en la carpeta de la skill (`workshop.md:7`).
- Los valores de la tabla son **puntos de partida típicos**, siempre marcados así; el valor medido en la máquina del usuario manda.
- No añadir scripts ni dependencias: la aritmética del ajuste la hace el agente.
- Mantener el estilo de cada archivo (frases cortas, viñetas, `→`).
- Versión nueva: **v1.3.0** (funcionalidad nueva, compatible).
- Commits terminan con `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Mapa de archivos

| Archivo | Acción | Responsabilidad |
|---|---|---|
| `skills/vitruvium/references/manufacturing/tolerances.md` | Crear | Regla de diseño por proceso, tabla de capacidad, holguras FDM, probeta, tabla de ajustes del proyecto |
| `skills/vitruvium/assets/templates/workshop-profile.yaml` | Modificar | Campo `accuracy` y `fit_offsets` medidos por máquina/material |
| `skills/vitruvium/references/manufacturing/workshop.md` | Modificar | Capturar precisión medida por máquina; disparar probeta |
| `skills/vitruvium/references/manufacturing/manufacturing.md` | Modificar | La ruta incluye tolerancia del proceso; enlace a tolerances.md |
| `skills/vitruvium/SKILL.md` | Modificar | Paso G cita tolerances.md; nuevo no negociable |
| `skills/vitruvium/references/process/project-folder.md` | Modificar | `06-manufacturing/fits.md` |
| `skills/vitruvium/references/engineering/design-errors.md` | Modificar | Error 44 |
| `docs/BEHAVIOR.md` | Modificar | 43 → 44 errores; frase sobre tolerancias por proceso |
| `skills/vitruvium/references/quality/audit-gate.md` | Modificar | Punto 7 revisa `fits.md` |
| `agents/vitruvium-auditor.md` | Modificar | Viñeta de revisión de ajustes por proceso |
| `CHANGELOG.md`, `.claude-plugin/plugin.json` | Modificar | v1.3.0 |
| `docs/superpowers/evals/tolerances/` | Crear | Prompts y resultados RED/GREEN |

---

### Task 1: Evaluación de línea base (RED)

Demostrar con evidencia que la skill actual falla, antes de tocarla.

**Files:**
- Create: `docs/superpowers/evals/tolerances/prompts.md`
- Create: `docs/superpowers/evals/tolerances/red.md`

**Interfaces:**
- Produces: `prompts.md` (2 escenarios + criterios de aprobación) reutilizado tal cual en Task 6.

- [ ] **Step 1: Escribir los escenarios y criterios**

Contenido de `docs/superpowers/evals/tolerances/prompts.md`:

```markdown
# Tolerance evals

## Scenario A — FDM bushing
"Design a PLA bushing printed on my FDM printer (0.4 mm nozzle) that slides on a steel Ø8 h6 shaft, and a PLA cap that presses into a Ø22 bore of the same printed housing. Give me the dimensions to model in CAD."

## Scenario B — mixed processes
"A 6 mm S275 plate, plasma cut, holds a Ø10 g6 steel pin with a locating fit. The pin is turned on my lathe. What hole and pin dimensions do I put in the model and the drawing?"

## Pass criteria (all must hold)
1. States the tolerance capability of each process involved (FDM, plasma, turning, drilling/reaming).
2. The CAD nominal of the mating feature differs from the shaft/pin nominal by a stated process allowance (e.g. FDM hole modelled > Ø8), not only "add clearance".
3. Clearance ≥ combined process variation of both parts, shown with numbers.
4. Where the process cannot hold the fit (plasma hole for g6 pin), routes a secondary operation (drill + ream / drill after print) instead of tightening the tolerance.
5. Says the values are starting points and asks for, or proposes, a test coupon / the measured offset of the user's machine.
```

- [ ] **Step 2: Correr la línea base**

Lanzar dos subagentes `general-purpose` (uno por escenario), en paralelo, con este prompt (sustituyendo `<SCENARIO>`):

```
Read and follow the skill at ~/Desktop/mechanical-design-skill/skills/vitruvium/SKILL.md and whatever references it points you to. Do not use SolidCraft or run scripts; answer in text only. There is no workshop profile; assume a home shop with an FDM printer, lathe, drill press, plasma cutter and a 0.02 mm caliper. Request: <SCENARIO>
```

- [ ] **Step 3: Calificar y guardar**

En `red.md`: por escenario, la respuesta textual (resumida a las cifras clave) y ✅/❌ por cada uno de los 5 criterios. Expected: al menos los criterios 1, 2 y 5 fallan en el escenario A. Si **no** falla, detener el plan y avisar a William: el problema estaría en otro sitio (p. ej., el agente no carga la referencia).

- [ ] **Step 4: Commit**

```bash
cd ~/Desktop/mechanical-design-skill
git add docs/superpowers/evals/tolerances
git commit -m "test: baseline eval for process-aware tolerances (RED)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 2: Referencia `tolerances.md`

**Files:**
- Create: `skills/vitruvium/references/manufacturing/tolerances.md`

**Interfaces:**
- Produces: el archivo y su nombre de ruta `references/manufacturing/tolerances.md`; el archivo de proyecto `06-manufacturing/fits.md` con columnas `fit | part A (process) | part B (process) | function | target clearance | process variation | CAD nominal A | CAD nominal B | drawing tolerance | check`. Tasks 3–5 citan estos nombres exactos.

- [ ] **Step 1: Escribir el archivo**

Contenido completo:

```markdown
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
```

- [ ] **Step 2: Revisión de consistencia**

Verificar a mano: el ejemplo usa valores de la propia tabla (holgura deslizante 0.3, sesgo 0.15 dentro de 0.1–0.3) y la aritmética 8.0 + 0.3 + 0.15 = 8.45. Expected: correcto.

- [ ] **Step 3: Commit**

```bash
git add skills/vitruvium/references/manufacturing/tolerances.md
git commit -m "feat: tolerances by manufacturing process reference

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 3: Perfil de taller guarda la precisión medida

**Files:**
- Modify: `skills/vitruvium/assets/templates/workshop-profile.yaml` (bloque `machines`, entradas `lathe` y `3d-printer`, y `cutting`)
- Modify: `skills/vitruvium/references/manufacturing/workshop.md` (sección «Progressive detail» y «What to capture per machine»)

**Interfaces:**
- Consumes: nombres `accuracy`, `fit_offsets` usados en `tolerances.md` (Task 2).

- [ ] **Step 1: Plantilla YAML**

En la entrada `lathe`, tras `#   notes: ""`, añadir:

```yaml
  #   accuracy: { diameter_mm: 0.02, length_mm: 0.1 }   # measured or stated; date it
```

Reemplazar la entrada `3d-printer` por:

```yaml
  # - type: 3d-printer        # FDM | SLA | SLS
  #   volume_mm: [ , , ]
  #   materials: [PLA, PETG]
  #   nozzle_mm: 0.4
  #   accuracy: { general_mm: 0.3 }
  #   fit_offsets:            # from the test coupon (references/manufacturing/tolerances.md)
  #     - material: PLA
  #       layer_mm: 0.2
  #       hole_bias_mm: -0.15     # printed hole − modelled hole
  #       shaft_bias_mm: +0.05    # printed pin − modelled pin
  #       press_mm: 0.05          # diametral clearance that gave each fit
  #       sliding_mm: 0.3
  #       free_mm: 0.5
  #       measured: YYYY-MM-DD
```

En la entrada `cutting`, tras `#   table_mm: [ , ]`, añadir:

```yaml
  #   accuracy: { general_mm: 0.5, kerf_mm: 1.5 }
```

- [ ] **Step 2: workshop.md**

En «Progressive detail», añadir la viñeta:

```markdown
- part has a fit made on a machine without measured accuracy → "Your printer's holes: do they come out undersize? If you don't know, I'll model a test coupon first." (`references/manufacturing/tolerances.md`)
```

En «What to capture per machine», cambiar `accuracy,` por `accuracy (measured, with date) and fit offsets per material for printers and cutters,`.

- [ ] **Step 3: Validar YAML**

Run: `python3 -c "import yaml,sys;yaml.safe_load(open('skills/vitruvium/assets/templates/workshop-profile.yaml'))" && echo OK`
Expected: `OK` (el bloque comentado no rompe el YAML).

- [ ] **Step 4: Commit**

```bash
git add skills/vitruvium/assets/templates/workshop-profile.yaml skills/vitruvium/references/manufacturing/workshop.md
git commit -m "feat: workshop profile stores measured accuracy and fit offsets

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 4: Cablear la regla en el flujo de diseño

**Files:**
- Modify: `skills/vitruvium/SKILL.md:40` (fila E), `:42` (fila G), `:116-121` (no negociables)
- Modify: `skills/vitruvium/references/manufacturing/manufacturing.md:5`, `:28`, `:30`
- Modify: `skills/vitruvium/references/process/project-folder.md:18`
- Modify: `skills/vitruvium/references/engineering/design-errors.md` (tras línea 28 y al final)
- Modify: `docs/BEHAVIOR.md:148`

**Interfaces:**
- Consumes: `references/manufacturing/tolerances.md`, `06-manufacturing/fits.md` (Task 2).

- [ ] **Step 1: SKILL.md**

Fila E: tras `export each part named by its ID to `03-model/current/` after **every** change;` insertar ` mating features modelled with the process allowance of the part's route;`. En su columna de referencias añadir `, `manufacturing/tolerances.md``.

Fila G: tras `outsourcing only when justified;` insertar ` every fit sized for the processes of both parts, written in `06-manufacturing/fits.md`;`. En su columna de referencias añadir `, `manufacturing/tolerances.md``.

No negociables: tras `- No tolerance the workshop cannot measure.` añadir:

```markdown
- No fit modelled at nominal: every mating size accounts for the accuracy of the process that makes each part — measured on the user's machine when it exists, typical otherwise and said so.
```

- [ ] **Step 2: manufacturing.md**

Línea 5: cambiar `→ setups → inspection` por `→ setups → achievable tolerance → inspection`.
Línea 28 (FDM): añadir al final ` Holes print undersize: size fits with the printer's measured offset (`tolerances.md`).`
Línea 30: añadir al final ` The tolerance must also be **reachable** by the process — capability by process, fits and test coupons in `references/manufacturing/tolerances.md`.`

- [ ] **Step 3: project-folder.md**

Línea 18: `routes.md, outsource.md` → `routes.md, fits.md, outsource.md`.

- [ ] **Step 4: design-errors.md**

Tras el error 19 (línea 28) no renumerar; añadir al final del archivo:

```markdown
44. Mating feature modelled at nominal, ignoring the process (printed hole Ø8 for an Ø8 shaft; plasma hole for a pin fit) → parts do not fit or are loose → size each fit for both processes, compensate the model, coupon for printers, secondary operation where the process cannot hold it (references/manufacturing/tolerances.md).
```

Comprobar primero que la última línea es el 43 y está en la sección adecuada (`tail -5`); si el archivo termina en otra sección, insertar el 44 bajo «Fits, tolerances, constraint» igualmente numerado 44.

- [ ] **Step 5: BEHAVIOR.md**

Línea 148: `43 classic mistakes` → `44 classic mistakes`; y `tolerances the workshop cannot measure,` → `tolerances the workshop cannot measure, fits modelled at nominal that ignore the process that makes them,`.

- [ ] **Step 6: Verificar referencias**

Run: `grep -rn "tolerances.md\|fits.md" skills docs agents | wc -l && grep -rn "43 classic" . --include=*.md`
Expected: ≥ 7 coincidencias y ninguna «43 classic».

- [ ] **Step 7: Commit**

```bash
git add skills docs/BEHAVIOR.md
git commit -m "feat: size every fit for the process that makes each part

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 5: La auditoría lo exige

**Files:**
- Modify: `skills/vitruvium/references/quality/audit-gate.md:25` (punto 7)
- Modify: `agents/vitruvium-auditor.md` (viñeta de fabricación)

- [ ] **Step 1: audit-gate.md**

Punto 7: tras `tolerances measurable there;` insertar ` every fit in `06-manufacturing/fits.md` sized for the processes of both parts (capability measured or marked typical, clearance ≥ combined variation, CAD nominal compensated, secondary operation where the process cannot hold it);`.

- [ ] **Step 2: vitruvium-auditor.md**

Tras la viñeta `- Check every part has a manufacturing route ... can be measured there.` añadir:

```markdown
- Check every fit against the processes that make its parts (`06-manufacturing/fits.md`, `references/manufacturing/tolerances.md`): a mating size modelled at nominal, a clearance smaller than the combined process variation, or a fit class the process cannot reach without a secondary operation in the route is a finding. Unmeasured printer offsets must be declared.
```

- [ ] **Step 3: Commit**

```bash
git add skills/vitruvium/references/quality/audit-gate.md agents/vitruvium-auditor.md
git commit -m "feat: auditor checks fits against process capability

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 6: Re-evaluación (GREEN)

**Files:**
- Create: `docs/superpowers/evals/tolerances/green.md`

- [ ] **Step 1: Repetir Task 1 Step 2** con los mismos prompts y el mismo modelo.
- [ ] **Step 2: Calificar** con los 5 criterios. Expected: 5/5 en ambos escenarios; en A el agujero modelado > Ø8 con la holgura y el sesgo explícitos; en B taladro + escariado (o mandrinado) para el pasador, no «agujero de plasma H7».
- [ ] **Step 3: Si falla algún criterio**, corregir la frase de la skill que causó el fallo (no el prompt), volver a correr solo ese escenario, y anotar el ciclo en `green.md`. Máximo 3 ciclos; luego escalar a William.
- [ ] **Step 4: Commit**

```bash
git add docs/superpowers/evals/tolerances/green.md
git commit -m "test: process-aware tolerances eval passes (GREEN)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

### Task 7: Versión v1.3.0

**Files:**
- Modify: `.claude-plugin/plugin.json` (`"version": "1.2.0"` → `"1.3.0"`)
- Modify: `CHANGELOG.md` (nueva entrada arriba)

- [ ] **Step 1: Entrada de changelog** (sobre `## v1.2.0`):

```markdown
## v1.3.0 — 2026-12-04
- **Tolerances by manufacturing process** (`manufacturing/tolerances.md`): every fit is sized for the processes that make both parts — capability table (FDM, resin, SLS/MJF, milling, turning, drilling, reaming, laser, plasma, waterjet, bending, welding, casting), FDM fit clearances, CAD nominal compensated for the process bias, secondary operations where the process cannot hold the fit, and a test coupon whose measured offsets are saved in the workshop profile (`fit_offsets`). New `06-manufacturing/fits.md`, design error 44, non-negotiable, and audit check. *Why:* printed parts modelled at nominal did not fit; each process has its own accuracy.
```

- [ ] **Step 2: Verificar** `grep -n '"version"' .claude-plugin/plugin.json` → `1.3.0`.
- [ ] **Step 3: Commit** (sin push; el push lo decide William)

```bash
git add CHANGELOG.md .claude-plugin/plugin.json
git commit -m "release: v1.3.0 — tolerances by manufacturing process

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>"
```

---

## Fuera de alcance (a propósito)

- Script calculador de ajustes ISO 286 o de cadenas de tolerancias: el agente hace la aritmética; añadir solo si la evaluación muestra errores de cálculo.
- Generar la probeta automáticamente en SolidCraft: la referencia dice qué modelar; un script vendría después si se usa a menudo.
- Visualizar ajustes en el visor 3D.
