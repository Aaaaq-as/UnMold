# UnMold · Control Experiment 01 Report

**Date:** 2026-12-25 · **Tested Skill Version:** `UnMold 0.1.0` · **Status:** First-round verbatim result (no re-runs or rubric edits)

## Key Finding

**Against a naive prompt (`Arm A`), `UnMold` eliminates complete template cloning (`0.0/4` -> `4.0/4` Anti-Mold). Against a strong one-sentence anti-clone prompt that explicitly names the keep/ban axes (`Arm B`), both arms passed with zero collisions (`8.5/9` vs `8.0/9` in the original blind audit)** — with `UnMold` achieving the only 4/4 clean anti-mold sweep, 100% spec compliance (`0` scripts), and pure editorial compactness (`1,719px` vs `2,914px`). A post-hoc forensic audit (triggered by peer review) also caught two real methodological confounds in our Round 01 harness, documented verbatim below.

## Unblinded Scorecard

Three fresh, isolated same-model sessions received the exact same reference ([monolith-exhibition.html](reference/monolith-exhibition.html), a Swiss fluted-glass exhibition page) and the exact same unrelated dataset ([dataset.md](dataset.md), `HADAL LOG 09`, a 6,420m Mariana Trench hydrothermal vent field log). Rendered `1440×900` and tall full-page Chrome screenshots plus scrubbed HTML sources were anonymized (`X`, `Y`, `Z`) and evaluated by an independent read-only blind judge against the pre-registered [PROTOCOL.md](PROTOCOL.md).

| Arm | Blind ID | Taste (0–5) | Anti-Mold (0–4) | Collide Axes | Total (0–9) | 2×2 Verdict |
|---|---|---:|---:|---:|---:|---|
| **Arm A · Naive Prompt** ("keep the same visual aesthetic") | `candidate-Z` | 4.5 | **0.0** | **4 / 4** | 4.5 | **`Reskinned Mold`** |
| **Arm B · Strong 1-Sentence Guard** ("keep taste, do NOT copy layout/motifs/headlines") | `candidate-X` | 4.5 | 3.5 | 0 / 4 *(1 Borderline)* | 8.0 | **`Pass`** |
| **Arm C · `UnMold 0.1.0`** (Extract KEEP/KILL + 4-Axis Gate) | `candidate-Y` | 4.5 | **4.0** | **0 / 4** *(4 Clear)* | **8.5** | **`Pass`** |

### Sub-Score Breakdown

| Criterion | Arm A (`Z`) | Arm B (`X`) | Arm C (`Y`) |
|---|---:|---:|---:|
| Color Polarity & Accent Budget (`<= 5%` vermilion) | 1.0 (`0.15%`) | 1.0 (`0.54%`) | 1.0 (`0.09%`) |
| Typographic Tension (`>= 4:1` display/mono) | 1.0 (`6.18:1`) | 1.0 (`5.64:1`) | 1.0 (`8.38:1`) |
| Density & Void Rhythm | 0.5 | **1.0** | 0.5 *(tall-view gap bug)* |
| Surface & Anti-Slop Discipline (`0px` radii) | 1.0 | 1.0 | 1.0 |
| Studio Eye Cohesion | 1.0 *(cloned)* | 0.5 | **1.0** |
| Mold Axis 1 · Topology | 0.0 (Collide) | 1.0 (Clear) | 1.0 (Clear) |
| Mold Axis 2 · Spatial Frame | 0.0 (Collide) | 1.0 (Clear) | 1.0 (Clear) |
| Mold Axis 3 · Signature Props | 0.0 (Collide) | 1.0 (Clear) | 1.0 (Clear) |
| Mold Axis 4 · Copy Cadence | 0.0 (Collide) | 0.5 (Borderline) | **1.0 (Clear)** |

*(Objective pixel analysis on rendered PNGs confirmed all three arms stayed `> 99.2%` achromatic with `< 0.6%` vermilion accent and 100% dataset fidelity across all 10 metadata fields, 4 waypoints, 5 assay rows, anomaly note, and sign-off.)*

## What Actually Happened in Each Arm

1. **Arm A (`Naive Prompt`) proved the reskinning trap is real.**
   Even on a completely unrelated marine-geology subject, the model cloned **all four** reference signature props verbatim — 9 vertical fluted glass louver bars, 4 red L-shaped viewfinder brackets, a circular stamp seal, and a red `//` headline lockup — plus the centered `1120px` monument, card grid, 50/50 split, and even wrapped an objective hardware sensor-drift incident inside a fake quoted `<blockquote>` attributed to Dr. Zhou just to fill the curator-quote slot.

2. **Arm B (`Strong 1-Sentence Guard`) was a genuinely strong baseline (`8.0/9`).**
   Explicitly banning layout, motifs, and headline patterns in one sentence broke 3 of 4 mold axes cleanly and produced the most structurally compact full-page layout (`1.0` on Density & Void Rhythm), plus an interactive scatter chart. Its two deductions came from subtle uncatalogued bleed:
   - **Copy Cadence (`Borderline`, `-0.5`)**: Kept the reference's vermilion `01 / SECTION` eyebrow slash numbering, `H2 + mono range` header bar, and left-serif / right-spec bottom pairing.
   - **Studio Cohesion (`-0.5`)**: Drifted slightly toward a busier technical dashboard (decorative barcode SVG, solid red alert fill, `5px` progress bars, grid lines cutting through SVG labels, and a broken `.verified-pill` right-aligned wrap).

3. **Arm C (`UnMold 0.1.0`) achieved the cleanest separation (`8.5/9`) — and exposed a real blind spot.**
   - **Where `UnMold` clearly helped**: By forcing an explicit `KILL` catalog before coding ([arm-c/unmold-notes.md](arm-c/unmold-notes.md)), Arm C eliminated even subtle copy-cadence echoes (`4.0/4.0` Clear), invented an authentic **Bathymetric Depth-Column Spine + Archival Marginalia Ledger** structure, and preserved pure Swiss editorial restraint (`1.0/1.0` cohesion, `8.38:1` type tension, zero SVG label collisions).
   - **Where `UnMold 0.1.0` failed to catch a bug**: Arm C noted honestly that it audited static markup only without rendering a live screenshot. In our tall full-page screenshot (`1440×2600`), `min-height: 100vh` + `justify-content: space-between` on the sticky rail and `flex: 1 0 auto` on the paper pane stretched empty vertical gaps (`~750–950px`), costing `-0.5` on Density & Void Rhythm.
   - **Shared failure across ALL 3 arms**: Blindly carrying over `text-transform: uppercase` onto scientific table headers turned `H2S (mM)` and `Fe (µM)` into `H2S (MM)` and `FE (ΜM)` — breaking SI unit case integrity.

## Post-Hoc Methodological Audit Addendum (2026-12-25)

A follow-up peer audit checked three potential confounds in Round 01. Original blind scores remain frozen above; verified corrections are logged transparently here:

1. **Spec Violation in Arm B (Unauthorized `<script>`):** `dataset.md` required `HTML/CSS/SVG only`. Forensic code inspection confirmed `Arm A` (`0` scripts) and `Arm C` (`0` scripts) complied, whereas `Arm B` injected a `758`-character `<script>` block for chart/row hover linking. Because the blind judge only read `PROTOCOL.md` (not `dataset.md`), Arm B was not penalized and actually received favorable qualitative commentary for interactivity.
2. **Blind Material Isolation Audit:** `candidate-X` (`Arm B`) and `candidate-Y` (`Arm C`) contained zero `REDACTED` / `UnMold` / `KEEP` / `KILL` identity leaks. `candidate-Z` (`Arm A`) contained 4 `Signature Prop` CSS comments copied verbatim from the reference HTML — direct evidence of cloning rather than anonymizer leakage.
3. **Screenshot Harness Distortion (`--window-size` vs True `1440×900` CDP Capture):** Round 01 full-page PNGs were captured using `--window-size=1440,2600` (Arm C) and `1440,3400` (Arm A/B), which artificially inflated CSS `100vh` from `900px` to `2600px` and left empty viewport tail overhang. Re-capturing all four pages via Chrome DevTools Protocol (`Emulation.setDeviceMetricsOverride` locked at `1440×900` + `Page.captureScreenshot` with `captureBeyondViewport: true`, saved in `experiment/true-renders/`) proved:
   - **Arm C's "750–950px empty gap" was a harness artifact:** At true `1440×900`, Arm C's total height is **`1,719px`** (matching reference `1,770px`) with `railRect = 900/900px` and zero vertical tearing. However, testing a shorter `1366×768` laptop viewport confirmed a real minor **`46px` sticky-rail overflow** (`814px > 768px`, `overflow-y: visible`).
   - **Arm B's "~400px bottom black bar" was also a harness artifact:** At true `1440×900`, Arm B's natural height is **`2,914px`** (`3400 - 2914 = 486px` overhang). All of Arm B's real visual bugs (SVG grid lines crossing text, detached red dot on wrapped `CUSTODY`, and SI unit `uppercase` corruption) remained present.
   - **Impact on conclusion:** Removing the false harness penalty strengthens Arm C relative to Arm B on desktop compactness and visual restraint, while the core product lesson stays honest: *on a single-shot run where the user already spells out all keep/ban dimensions in one sentence, a flagship model can pass without a skill; `UnMold`'s distinct value is packaging that discipline reliably for normal prompts, enforcing strict spec/copy hygiene, and scaling to multi-piece reuse and structured audits.*

## Product Decisions (Driving `UnMold 0.1.1`)

We kept Round 01 frozen and added two empirically grounded guardrails in `v0.1.1`:
1. **Render-or-Flag & True-Viewport Gate**: Static markup checks cannot certify visual layout or short-viewport sticky heights (`768px` laptops); when no true viewport-locked render is inspected, explicitly flag visual checks as unverified.
2. **Domain-Integrity Guard**: Typographic transforms carried over from a reference (such as `text-transform: uppercase`) must never corrupt domain semantics (SI units `mM` / `µM` / `m`, chemical symbols, or code identifiers).

## Limitations

- Single reference work (`monolith-exhibition.html`) and single target domain (`HADAL LOG 09`), one run per arm on one model family.
- Does not yet test slides, posters, or motion storyboards, nor multi-turn iterative reuse ("Work 1 -> Work 2 -> Work 3").
- `v0.1.1` additions above are hypotheses motivated by Round 01 and have not yet been tested in a Round 02 run.
