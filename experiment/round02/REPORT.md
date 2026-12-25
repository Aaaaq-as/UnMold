# UnMold · Control Experiment 02 Report (Multi-Piece Series)

**Date:** 2026-12-25 · **Tested Skill Version:** `UnMold 0.2.0` · **Status:** First-round verbatim result (zero confounds, true CDP viewport-locked captures)

## Why Round 02?

In Round 01 (single-piece task), a strong one-sentence prompt that manually spelled out keep/ban axes came within `0.5` points of `UnMold 0.1.0` (`8.0` vs `8.5`). Round 02 tested the harder, real-world scenario where creative series actually break down: **building Piece 3 (`SVALBARD BAY 07`, cryogenic seed vault audit) while keeping the shared visual taste AND simultaneously dodging the molds of BOTH Piece 1 (`monolith-exhibition.html`) AND Piece 2 (`HADAL LOG 09`)** — under strict zero-script, case-exact SI unit (`mL`, `mg`, `µmol/m²/s`, `m`, `pH`, `CO₂`, `N₂`), and dual-viewport (`1440×900` + `1366×768`) automated gates.

## Key Finding

**Both arms passed every automated binary gate (`0` scripts, `0` external URLs, `0` SI unit uppercase distortions, `0` overflow at `1440×900` and `1366×768`). Under blind dual-mold visual audit, `UnMold 0.2.0` (`Arm C2`) decisively outperformed the realistic short anti-clone prompt (`Arm B2`) by `+1.85` points (`8.80 / 9.0` vs `6.95 / 9.0`), driven primarily by a `+1.50` margin on Dual-Mold Anti-Cloning (`4.00/4` vs `2.50/4`).**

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

## Honest Limitations

- Single 3-piece web lineage on one model family, one run per arm.
- Both arms converged independently on similar high-level content sections (paper+dark split opener -> 2×2 specimen grid -> mid-page dark thermal band -> assay table -> certificate), showing that even with strong anti-mold gates, domain semantics naturally narrow structural choices — the real differentiation showed up sharply in macro shell escape, Piece-2 micro-pattern containment (`+1.50`), and self-rendered visual craft (`+0.35`).
- Slides, posters, and motion storyboards remain untested and are planned next.
