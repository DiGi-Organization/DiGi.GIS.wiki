# Benchmark

Performance and correctness measurements for **DiGi.GIS**.

All measurements live as `[Fact]` tests in the `DiGi.GIS.xUnit` test project
(`DiGi.Test/DiGi.GIS.xUnit/Facts/`), so they can be re-run and re-verified at any time rather
than treated as a one-off snapshot.

---

## Test machine spec

| Component | Specification |
|---|---|
| CPU | AMD Ryzen 9 9950X, 16 cores / 32 threads (`Environment.ProcessorCount = 32`) |
| RAM | 61 GB |
| OS | Windows 11 Pro (10.0.26300) |
| .NET SDK | 11.0.100 |
| Build config | Debug (the test suite's configuration) |

Numbers are machine-specific — re-run the benchmarks on your own hardware before drawing conclusions
for a different environment.

---

## Building shape solver accuracy — `BuildingShapeSolver_Accuracy`

**File:** `Facts/BuildingShapeSolver_Accuracy.cs`

**Methods compared:**
- `DiGi.GIS.Classes.BuildingShapeSolver.Solve()` with the default thresholds (`thinnessRatio = 0.9`,
  `scoreFactor = 0.7`, `areaFactor = 0.5`, `aspectRatioFactor = 0.3`,
  `rectangleThinnessRatioFactor = 0.2`) — the **solver** prediction.
- The **manual label** of annotator A1 from the blind `/buildingshape` campaign — the reference.

Description: 500 footprints stratified by solver class from the county parts 55417, 53477, 46769 and
49654 (sample `gis12-2026`, seed 12), labelled blind — the page never shows the solver class. The
fact re-solves every footprint from the committed fixture (solver-drift guard), recomputes
`DiGi.GIS.Query.ConfusionMatrix`, `Accuracy`, `Precision`, `Recall` and `CohenKappa`, and asserts
them against the values recorded in `files/BuildingShapeSample/gis12-2026.json`. Items labelled
`Undefined` are excluded and counted — there were none. One annotator labelled the whole sample, so
no inter-annotator kappa is reported. Fact runtime 0.7 s (Debug).

Editable knobs: the `BuildingShapeSolver` constructor thresholds; the sample itself is drawn by
`POST gis/buildingshape/sample` with `size` and `seed`.

### Results (Debug build)

- **Accuracy: 0.5140** (257 of 500)
- **Cohen's kappa: 0.4694**

Confusion matrix (rows = manual label, columns = solver prediction):

| A1 \ solver | Square | Rectangular | Circural | L | H | U | O | E | F | T | X | Other | Total |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Square | 37 | 1 | 0 | 0 | 2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 41 |
| Rectangular | 5 | 40 | 0 | 1 | 16 | 4 | 12 | 4 | 3 | 2 | 0 | 6 | 93 |
| Circural | 0 | 0 | 39 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 40 |
| L | 0 | 3 | 0 | 21 | 0 | 2 | 4 | 0 | 1 | 0 | 2 | 3 | 36 |
| H | 0 | 0 | 0 | 0 | 5 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 5 |
| U | 0 | 0 | 0 | 2 | 1 | 18 | 0 | 0 | 1 | 0 | 0 | 0 | 22 |
| O | 0 | 0 | 1 | 0 | 1 | 0 | 8 | 0 | 0 | 0 | 0 | 0 | 10 |
| E | 0 | 0 | 0 | 0 | 0 | 3 | 0 | 20 | 1 | 0 | 0 | 0 | 24 |
| F | 0 | 0 | 0 | 0 | 0 | 2 | 0 | 0 | 13 | 0 | 0 | 0 | 15 |
| T | 0 | 1 | 0 | 3 | 0 | 0 | 5 | 0 | 0 | 25 | 0 | 0 | 34 |
| X | 0 | 0 | 0 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1 | 2 | 4 |
| Other | 0 | 0 | 1 | 16 | 15 | 11 | 11 | 17 | 22 | 15 | 38 | 30 | 176 |
| **Total** | 42 | 45 | 41 | 43 | 41 | 41 | 41 | 41 | 41 | 42 | 41 | 41 | 500 |

Per-class precision and recall:

| Class | Reference support | Precision | Recall |
|---|---:|---:|---:|
| Square | 41 | 0.8810 | 0.9024 |
| Rectangular | 93 | 0.8889 | 0.4301 |
| Circural | 40 | 0.9512 | 0.9750 |
| L | 36 | 0.4884 | 0.5833 |
| H | 5 | 0.1220 | 1.0000 |
| U | 22 | 0.4390 | 0.8182 |
| O | 10 | 0.1951 | 0.8000 |
| E | 24 | 0.4878 | 0.8333 |
| F | 15 | 0.3171 | 0.8667 |
| T | 34 | 0.5952 | 0.7353 |
| X | 4 | 0.0244 | 0.2500 |
| Other | 176 | 0.7317 | 0.1705 |

### Analysis

- The three well-separated geometric classes carry the correct calls: Circural (0.9512 / 0.9750),
  Square (0.8810 / 0.9024) and Rectangular precision 0.8889.
- Recall splits the letter classes: H (1.0000), F (0.8667) and E (0.8333) are recovered but
  over-predicted by the solver — H precision is 0.1220 — while X (0.2500) and Other (0.1705) are
  mostly missed.
- The largest single confusion is labelled **Other solved as X** (38 items), which makes X the
  solver's least trustworthy class (precision 0.0244); labelled Rectangular solved as H (16) and
  labelled Other solved as F (22) follow.

---

## Building shape threshold sensitivity — `BuildingShapeSolver_Sensitivity`

**File:** `Facts/BuildingShapeSolver_Sensitivity.cs`

**Sweep:** `DiGi.GIS.Classes.BuildingShapeSolver..ctor(double offset, double thinnessRatio, double microTolerance, double macroTolerance, double areaFactor, double aspectRatioFactor, double rectangleThinnessRatioFactor, double scoreFactor)` over `thinnessRatio` {0.85, 0.90, 0.95} × `scoreFactor` {0.60, 0.70, 0.80} — nine cells over the same 500 footprints, against the labels of A1.

Note: `thinnessRatio` also sets the notch aspect and rectangularity filter (`1 − thinnessRatio`), so
each sweep row moves the circularity/square gate and the notch filter together;
`areaFactor`, `aspectRatioFactor` and `rectangleThinnessRatioFactor` stay fixed. The default cell
(0.90 / 0.70) is asserted against the accuracy recorded in the fixture, which ties this sweep to
`BuildingShapeSolver_Accuracy`. Fact runtime 2.4 s (Debug).

### Results — accuracy and kappa per cell (Debug build)

| thinnessRatio | scoreFactor | Evaluated | Undefined | Accuracy | Cohen's kappa |
|---:|---:|---:|---:|---:|---:|
| 0.90 | 0.70 (default) | 500 | 0 | 0.5140 | 0.4694 |
| 0.85 | 0.60 | 500 | 0 | 0.5000 | 0.4320 |
| 0.85 | 0.70 | 500 | 0 | 0.4940 | 0.4285 |
| 0.85 | 0.80 | 500 | 0 | 0.4600 | 0.3936 |
| 0.90 | 0.60 | 500 | 0 | 0.5200 | 0.4730 |
| 0.90 | 0.80 | 500 | 0 | 0.4700 | 0.4242 |
| 0.95 | 0.60 | 500 | 0 | 0.4700 | 0.4147 |
| 0.95 | 0.70 | 500 | 0 | 0.4640 | 0.4115 |
| 0.95 | 0.80 | 500 | 0 | 0.4200 | 0.3663 |

### Results — class-share change against the default (percentage points)

**Default** is the absolute solver share at 0.90 / 0.70; every other column is the change against it.

| Class | Default | Δ(0.85/0.60) | Δ(0.85/0.70) | Δ(0.85/0.80) | Δ(0.90/0.60) | Δ(0.90/0.80) | Δ(0.95/0.60) | Δ(0.95/0.70) | Δ(0.95/0.80) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Square | 8.4% | +1.6 | +1.6 | +1.6 | 0.0 | 0.0 | -4.2 | -4.2 | -4.2 |
| Rectangular | 9.0% | +21.2 | +21.2 | +21.2 | 0.0 | 0.0 | +2.4 | +2.4 | +2.4 |
| Circural | 8.2% | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 | -2.8 | -2.8 | -2.8 |
| L | 8.6% | -2.0 | -1.4 | +2.4 | -0.8 | +5.8 | +1.0 | +1.8 | +7.6 |
| H | 8.2% | -3.2 | -2.4 | -3.0 | -0.8 | -0.6 | -0.8 | 0.0 | -0.6 |
| U | 8.2% | -4.0 | -3.2 | -1.0 | -0.8 | +2.4 | -0.8 | 0.0 | +2.4 |
| O | 8.2% | -5.4 | -5.4 | -5.4 | 0.0 | 0.0 | -0.4 | -0.4 | -0.4 |
| E | 8.2% | -2.4 | -2.0 | -2.8 | -0.4 | -0.8 | -0.4 | 0.0 | -0.8 |
| F | 8.2% | -3.2 | -2.8 | -4.2 | -0.4 | -1.6 | -0.4 | 0.0 | -1.6 |
| T | 8.4% | -2.6 | -3.6 | -2.6 | +1.2 | -0.2 | +1.4 | +0.2 | 0.0 |
| X | 8.2% | -1.0 | -1.4 | -3.2 | +0.4 | -2.6 | +2.0 | +1.6 | -1.0 |
| Other | 8.2% | +1.0 | -0.6 | -3.0 | +1.6 | -2.4 | +3.0 | +1.4 | -1.0 |

### Analysis

- Accuracy stays within 0.42–0.52 across the sweep: best 0.5200 at 0.90/0.60, worst 0.4200 at
  0.95/0.80, default 0.5140 — no cell rescues the rule set, and kappa moves in step
  (best 0.4730, default 0.4694, worst 0.3663).
- Within one `thinnessRatio`, `scoreFactor` never moves the Square, Rectangular, Circural or O
  shares (their Δ columns are identical across the three score cells); all of the scoreFactor effect
  lands on the notch-letter classes — L, T, F and X — while `thinnessRatio` moves the coarse gates
  (Rectangular +21.2 pp at 0.85, Square −4.2 pp at 0.95).
- The largest class-share change of the whole sweep is Rectangular **+21.2 pp** at 0.85/0.60;
  every cell keeps all 500 footprints classified (no Undefined).

---

## Adding a new benchmark

- `[Fact]` under `Facts/` of the project under test, duration class measured, not guessed.
- Sweep sizes as `const`/`static readonly` so the knobs are editable in one place.
- One warm-up before timing; assert agreement between the implementations before comparing them.
- Measure isolated: `dotnet test <project> -c Release --filter "FullyQualifiedName~<TestName>"`,
  three runs, capture the machine spec — in-suite figures are not comparable.
- Write the report to `user files/reports/` (git-ignored); publish the figures here.
- Update this page, link it from `Home.md`, commit and push the wiki's `master`.
