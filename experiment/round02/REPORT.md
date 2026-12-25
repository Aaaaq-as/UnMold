# UnMold · Control Experiment 02 Report (Multi-Piece Series)

**Date:** 2026-12-25 · **Tested Skill Version:** `UnMold 0.2.0` · **Status:** First-round verbatim workflow comparison (true CDP viewport-locked captures; historical scores preserved verbatim, post-review appendix added in `v0.2.1`)

## Why Round 02?

In Round 01 (single-piece task), a strong one-sentence prompt that manually spelled out keep/ban axes came within `0.5` points of `UnMold 0.1.0` (`8.0` vs `8.5`). Round 02 tested the harder, real-world scenario where creative series actually break down: **building Piece 3 (`SVALBARD BAY 07`, cryogenic seed vault audit) while keeping the shared visual taste AND simultaneously dodging the molds of BOTH Piece 1 (`monolith-exhibition.html`) AND Piece 2 (`HADAL LOG 09`)** — under strict zero-script, case-exact SI unit (`mL`, `mg`, `µmol/m²/s`, `m`, `pH`, `CO₂`, `N₂`), and dual-viewport (`1440×900` + `1366×768`) automated gates.

## Key Finding

**Both arms passed every automated binary gate (`0` scripts, `0` external URLs, `0` SI unit uppercase distortions, `0` overflow at `1440×900` and `1366×768`). Under blind dual-mold visual audit on this single-run sample, the full `UnMold 0.2.0` workflow (`Arm C2`, which included UnMold's pre-delivery render self-check) scored `8.80 / 9.0` vs `6.95 / 9.0` for a single-pass realistic short anti-clone prompt (`Arm B2`, no self-render pass) — a `+1.85` workflow margin (`+1.50` on Dual-Mold Anti-Cloning, `+0.35` on Taste/Render Craft).**

## Unblinded Scorecard

Both arms were captured via Chrome DevTools Protocol locked at exact `1440×900` (`captureBeyondViewport: true`) and `1366×768`, scrubbed of identifying comments, anonymized (`P = Arm C2`, `Q = Arm B2`), and audited blind against BOTH Piece 1 and Piece 2 per [PROTOCOL.md](PROTOCOL.md).

| Arm | Blind ID | Taste (0–5) | Dual-Mold Anti-Clone (0–4) | Total (0–9) | Natural Height (`1440`) | Auto Gates | Verdict |
|---|---|---:|---:|---:|---:|---|---|
| **Arm B2 · Realistic Short Guard** | `candidate-Q` | 4.45 | 2.50 *(3 Borderlines)* | 6.95 | `2,969px` | 4/4 Pass | `Pass` *(marginal)* |
| **Arm C2 · `UnMold 0.2.0`** (Cumulative KILL + Render Gate) | `candidate-P` | **4.80** | **4.00** *(4/4 Clear)* | **8.80** | **`2,338px`** | 4/4 Pass | **`Pass` *(strong)*** |

### Dual-Mold Axis Breakdown (Worst Case Against Piece 1 or Piece 2 Governs)

| Axis | Arm B2 (`Q`) | Arm C2 (`P`) | Concrete Blind Evidence |
|---|---:|---:|---|
| **1. Macro Spatial Frame** | 0.5 *(Borderline vs P1)* | **1.0 *(Clear)*** | B2 slid back into P1's centered `max-width` column + full-width top bar + bottom dark colophon; C2 built a third full-bleed architectural broadsheet grid |
| **2. Polarity Cadence** | 0.5 *(Borderline vs P1 & P2)* | **1.0 *(Clear)*** | B2 appended a third consecutive full-width `#07070a` dark footer (`footer.colophon`); C2 closed on warm paper with a double-ruled certificate and compact dark seal block |
| **3. Section Archetypes** | 1.0 *(Clear)* | **1.0 *(Clear)*** | Both escaped P1's monument/3-col cards and P2's sticky rail; C2 added a 2D `Viability × Moisture` scatter quadrant |
| **4. Signature Motifs & Micro-Patterns** | 0.5 *(Borderline vs P2)* | **1.0 *(Clear)*** | B2 quietly leaked **3 Piece-2 micro-patterns**: `6×6px` vermilion square tick (`.square-tick`), `2px` `.swatch-vermilion` legend line, and inline `2px` table bars; C2 had `0` leaks |

### Visual Render Craft Comparison (True CDP PNGs)
- **Arm C2 (`UnMold 0.2.0`, self-rendered before finishing per `v0.2.0` Render Gate):** Zero SVG text overlaps or line-through collisions across all 3 diagrams, aligned assay columns, clean `1440×900` & `1366×768` folds, zero redundant field printing. Honest minor flaws noted by judge: ~110px blank paper space below the Band 4 left table (taller right scatter panel), ~45px dark gap above `FIG. 02`, and a minor `120 m)` wrap at `1366×768`.
- **Arm B2 (No self-render gate):** Three visible PNG defects — double `UTC` orphan wraps in the above-the-fold dark slate on BOTH `1440` and `768`, SVG 2 horizontal grey rail cutting directly through red `DEFICIT -11.0 pp` text, and `SB07-A4` shifted `12px` right misaligning column 1; also printed `CRYO TENURE` twice in every specimen cell.

## Honest Limitations & Post-Review Notes (Added in `v0.2.1`)

- **Workflow scope vs. prompt-only isolation:** Single 3-piece web lineage on one model family, one run per arm. Crucially, `Arm C2` executed a pre-delivery headless-Chrome render self-check as part of the `UnMold 0.2.0` workflow while `Arm B2` did not; therefore `8.80 vs 6.95` reflects the **full end-to-end UnMold workflow on this sample**, not a pure prompt-only controlled delta. A planned Round 03 (`B3` with equal render self-check + equal tool/revision budget vs `C3`, plus a legitimate-reuse counterexample) will isolate the prompt/gate effect directly.
- **Data Honesty Counterexample (Motivated `v0.2.1` Guardrail):** Independent review noted that [dataset.md](dataset.md) supplied the valve incident start (`06:20 UTC`), recovery (`06:34 UTC`), and temperature excursion (`-196.0 °C` to `-181.4 °C`), but **did not specify the exact peak timestamp or intermediate curve points**. Both `Arm B2` and `Arm C2` drew an unlabeled temperature peak around `~06:30 UTC` with interpolated curves. This finding directly motivated adding the four-rule **Data Honesty Guardrail** in `UnMold v0.2.1`.
- **Natural Domain Convergence:** Both arms converged independently on similar high-level content sections (paper+dark split opener -> 2×2 specimen grid -> mid-page dark thermal band -> assay table -> certificate), showing that domain semantics naturally narrow macro narrative order; the clearest observed differences were macro shell escape, Piece-2 micro-pattern containment, and self-rendered visual craft.
- **Untested Media:** Slides, posters, and motion storyboards remain untested and are targeted for `v0.3.0`.

## Appendix · Formal 4-Axis Mapping & Reproducibility Trail (Historical Scores Untouched)

To preserve full audit integrity, the Round 02 scorecard above is **not retroactively re-scored**. Because the Round 02 blind judge used four shorthand headings that differed from UnMold's formal four axes — and cited `Arm B2`'s `#07070a` dark footer (`footer.colophon`) under both Axis 1 and Axis 2 (creating a single-element double-count risk) — the table below records the exact mapping onto the formal four axes for transparent verification:

| Formal `UnMold` Axis | Round 02 Judge Heading(s) | Single-Count Alignment Note (`Arm B2` vs `Arm C2`) |
|---|---|---|
| **1. Topology** | `3. Section Archetypes` + dark-footer closure from `2. Polarity Cadence` | Both arms escaped P1's 3-col cards and P2's sticky rail; B2 retained P1's classic header -> body -> full-width dark footer bookend closure, whereas C2 closed on a warm-paper certificate. |
| **2. Spatial Frame** | `1. Macro Spatial Frame` (count B2's dark footer once here or under Topology, not twice) | B2 reverted to P1's centered `max-width` column + full-width top bar + full-width dark footer shell; C2 built a third full-bleed architectural broadsheet grid. |
| **3. Signature Props** | `4. Signature Motifs & Micro-Patterns` | Neither cloned P1's 4 marquee props; B2 recycled P2's `6×6px` vermilion square tick (`.square-tick`), `2px` legend swatch, and inline `2px` table bars; C2 had `0` prop leaks. |
| **4. Copy & Micro-Pattern Cadence** | `4. Signature Motifs & Micro-Patterns` | B2 echoed P2's micro-legend and inline bar-row cadence (and duplicated `CRYO TENURE` in specimen cells); C2 switched to stacked two-line unit headers and a 2D quadrant scatter plot. |

### Exact Artifacts & Experimental Conditions
- **Inputs & Protocol:** [PROTOCOL.md](PROTOCOL.md) · [dataset.md](dataset.md) · Prior Piece 1: [monolith-exhibition.html](../reference/monolith-exhibition.html) · Prior Piece 2: [arm-c/index.html](../arm-c/index.html)
- **Raw Arms & Notes:** `Arm B2` ([arm-b2/index.html](arm-b2/index.html)) · `Arm C2` ([arm-c2/index.html](arm-c2/index.html), [arm-c2/unmold-notes.md](arm-c2/unmold-notes.md))
- **Anonymized Blind Captures (Full & Fold):**
  - `candidate-P` (`Arm C2`): [fold 1440](blind/candidate-P-fold-1440.png) · [fold 768](blind/candidate-P-fold-768.png) · [full 1440](blind/candidate-P-full-1440.png)
  - `candidate-Q` (`Arm B2`): [fold 1440](blind/candidate-Q-fold-1440.png) · [fold 768](blind/candidate-Q-fold-768.png) · [full 1440](blind/candidate-Q-full-1440.png)
- **Conditions Summary:** Both arms ran in fresh isolated contexts on the same flagship Gemini model family on `2026-12-25` (1 run per arm). Exact arm prompts are summarized in [PROTOCOL.md](PROTOCOL.md#L12-L14); tool asymmetry: `Arm C2` ran headless Chrome self-render inspection before delivery per UnMold's workflow while `Arm B2` delivered single-pass HTML without self-render inspection. Future Round 03 will pre-register verbatim prompt files, exact model/tool/time budgets, and equal render self-checks across arms.
