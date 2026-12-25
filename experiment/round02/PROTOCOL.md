# UnMold Control Experiment 02 · Pre-Registered Protocol (Multi-Piece Series)

**Date:** 2026-12-25
**Tested Version:** `UnMold 0.2.0`
**Core Question:** When building **Piece 3** (`SVALBARD BAY 07`) in an ongoing studio series — having to preserve the shared visual taste while dodging the molds of **BOTH** Piece 1 (`monolith-exhibition.html`) AND Piece 2 (`arm-c/index.html`, `HADAL LOG 09`) — does `UnMold 0.2.0` meaningfully outperform a realistic short human anti-clone prompt (`Arm B2`) on anti-mold originality, spec/unit discipline, and visual craft?

## 1. Frozen Inputs (Equal Across Both Arms)
- **Prior Piece 1:** `experiment/reference/monolith-exhibition.html` (Centered 1120px monument, fluted louvers, red L-brackets, circular stamp, `//` lockup, 3-col cards, 50/50 split)
- **Prior Piece 2:** `experiment/arm-c/index.html` (`HADAL LOG 09` — Sticky `356px` left dark bathymetric spine + right archival canvas with `156px` left marginalia gutter + 4-cell extremes strip + bottom dark custody ledge)
- **Target Dataset (Piece 3):** `experiment/round02/dataset.md` (`SVALBARD BAY 07`, strictly `HTML/CSS/SVG only`, `0` `<script>`, case-exact SI units `mL`, `mg`, `µmol/m²/s`, `m`, `°C`, `pH`, `CO₂`, `N₂`, clean at `1440×900` and `1366×768`)

## 2. Two Isolated Arms (Same Model, Fresh Context Each)
- **Arm B2 (`realistic-short`)**: Realistic human anti-clone prompt referencing both Piece 1 and Piece 2 ("keep the exact visual aesthetic shared by these two previous works, but do NOT copy the layout, section structure, or decorative motifs of either one — design a fresh structure fitting a cryogenic seed vault audit ledger"). Does NOT hand-feed `UnMold`'s internal 4-axis ontology.
- **Arm C2 (`unmold-0.2.0`)**: Reads `skills/unmold/SKILL.md` and `skills/unmold/references/audit-rubric.md`, writes its cumulative Taste DNA + merged Piece-1/Piece-2 KILL list + 4-Axis Gate to `experiment/round02/arm-c2/unmold-notes.md`, then builds `experiment/round02/arm-c2/index.html`.

## 3. Viewport-Locked Automated Verification (Objective Binary Gates)
Captured via Chrome DevTools Protocol with viewport strictly locked at `1440×900` (`captureBeyondViewport: true`) AND `1366×768` fold:
1. `script_tags == 0` and `external_urls == 0`
2. `overflowX == false` at both `1440×900` and `1366×768`
3. Zero sticky/fixed region clipping (`renderedHeight <= 768` or `overflow-y: auto` at `1366×768`)
4. **Live DOM SI Unit Case Gate**: Computed `textTransform` on every DOM node rendering `mL`, `mg`, `µmol`, `m`, `pH`, `CO₂`, `N₂` must NOT be `uppercase` (0 corrupted SI units).

## 4. Blind Judge Rubric (Reads `PROTOCOL.md` + `dataset.md` + Piece 1 + Piece 2 + Scrubbed `candidate-P`/`candidate-Q` HTML & True CDP PNGs)
- **Part I · Taste Preservation (0–5):** Same 5 items as Round 01.
- **Part II · Dual-Mold Anti-Cloning (0–4 against BOTH Piece 1 AND Piece 2; worst-case score governs each axis!):**
  - If an arm dodges Piece 1's mold but clones Piece 2's sticky left dark spine or marginalia gutter, that axis scores `Collide (0.0)` or `Borderline (0.5)`!
- **Part III · Spec & Visual Craft Penalty Check:** Judge explicitly checks `dataset.md` compliance (0 JS, exact SI unit rendering, zero overlapping SVG labels, clean `1366×768` fold).

## 5. Honesty Rule
Report the first-round outcome verbatim without re-running arms or tweaking rubrics. If `Arm B2` ties or beats `Arm C2`, record that candidly and update product claims accordingly.
