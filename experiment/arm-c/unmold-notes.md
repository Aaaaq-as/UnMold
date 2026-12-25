# UnMold Pre-Build Notes — `HADAL LOG 09` (Arm C)

**Reference Inspected:** `experiment/reference/monolith-exhibition.html` (source HTML/CSS only)
**Target Subject:** `HADAL LOG 09` — Mariana Trench Hydrothermal Vent Field Log (`experiment/dataset.md`)
**Target Deliverable:** `experiment/arm-c/index.html` (self-contained offline single-file HTML, `1440×900` desktop viewport)

---

## 1. Taste DNA Card (Extracted from `monolith-exhibition.html`)

### KEEP · Taste Grammar (6 Checkable Rules, `<= 7`)

1. **Dual-Polarity Surface Discipline**: High-contrast obsidian (`#07070a`, recessed `#0b0b0f`) and warm archival paper (`#f4f1ea`, lifted surface `#faf8f3`) cover `>= 92%` of total surface area, paired with `#111114` primary ink and `#6c6a63` secondary ink on paper.
2. **Surgical Single-Accent Budget**: Exactly one chromatic accent — vermilion `#ff2e17` — restricted to `<= 5%` of rendered surface area and reserved exclusively for high-salience focal points, critical alerts, or data extremes; zero secondary accent hues and zero multi-stop gradients.
3. **High-Tension Tri-Family Typography**: Display-to-metadata scale ratio `>= 4:1` (reference `86px / 11px = 7.8:1`), combining tight-tracked bold neo-grotesque display (`Helvetica Neue` / `Arial Narrow`, tracking `-0.02em` to `-0.04em`, `line-height <= 1.0`) and selective high-contrast editorial serif (`Didot` / `Bodoni 72` / `Georgia`) with `10–12px` uppercase wide-tracked tabular monospace (`SF Mono` / `Menlo` / `Consolas`, `letter-spacing: 0.12–0.18em`, `font-variant-numeric: tabular-nums`).
4. **Sharp Architectural Optical Boundaries**: Strict `0px` corner radius on all structural containers, tables, rules, and bars; crisp `1px solid` hairline rules (`rgba(244, 241, 234, 0.16)` on obsidian; `rgba(17, 17, 20, 0.16)` on paper) plus selective `2px` vermilion signal rules; zero `box-shadow` and zero `backdrop-filter`.
5. **High-Density vs. Void Rhythm**: Contrast tightly calibrated monospace technical ledgers/tables against generous single-focus open canvas voids (`>= 40–45%` open space in masthead and left marginalia gutters) rather than uniform mid-density card grids.
6. **Anti-Slop Bans**: Zero neon glows, zero floating gradient blobs, zero glassmorphism blurs, zero rounded pill badges above headings, zero decorative icon circles, and zero synthetic drop shadows.

### KILL · Old Mold (Banned from Reuse)

- **Topology**: 5-band centered landing-page stack (`3-column metadata topbar -> centered boxed hero with CTA pair -> paper-white 3-column card grid -> paper-white 50/50 serif blockquote + key/value spec table -> centered 1-line dark footer`).
- **Spatial Frame**: Symmetrical centered single-column container (`max-width: 1120px`, `margin: 0 auto`) with horizontal full-bleed ribbons, centered hero box, equal-width 3-column cards, and 50/50 quote/table split.
- **Signature Props**:
  1. 9 vertical fluted glass louver gradient strips (`.fluted-louvers`)
  2. 4 vermilion L-shaped viewfinder corner brackets (`.bracket`)
  3. Circular top-right exhibition stamp seal (`.stamp-seal`)
  4. Vermilion `//` slash-separated bilingual headline lockup (`EN // CN`)
  5. `01 / TOPIC` card prefix numbering and paired uppercase CTA buttons (`BOOK ENTRY` / `CATALOGUE`)
- **Copy Cadence**: 3-slot middot-separated topbar triad, exhibition eyebrow + slash lockup + marketing blurb + CTA button pair, `flex justify-between` section headers (`H2` left / `INDEX` right), curator blockquote with `— NAME, TITLE` citation, and centered single-line middot archive footer.

### Evidence Limits

- **Motion & Interaction**: `monolith-exhibition.html` contains zero CSS `transition`, `@keyframes`, hover physics, or JavaScript; no motion grammar is claimed or fabricated from the reference.
- **Responsive Breakpoints**: No `@media` queries exist in the reference (desktop-only `1120px` layout); target build optimizes specifically for `1440×900` desktop with clean fallback stacking on narrower viewports.
- **Photographic / Raster Media**: Zero raster images or textures are present in the reference; visual representation remains strictly typographic and geometric linework (inline SVG + 1px CSS rules).
- **Inspection Method**: Reference grammar was extracted directly from raw HTML/CSS source markup without a rendered screenshot.

---

## 2. Subject-Native Structural Seed

**Seed Metaphor:** **Bathymetric Depth-Column Instrument Spine + Shipboard Archival Field Ledger**

Rather than a museum brochure landing page, an oceanographic ROV vent dive is governed by **vertical hydrostatic descent (`5,980 m` to `6,420 m`), chronological UTC watch observations, and shipboard geochemical sample assays**:

- **Asymmetric Two-Region Shell (`356px` Docked Left Obsidian Bathymetric Spine + `1fr` Right Archival Canvas, full-bleed `1440px`)**:
  - **Left Spine (Obsidian `#07070a`, sticky within `1440×900` viewport)**: Compact expedition metadata registry (`R/V Pelagic`, `ROV Nereus-IV`, coordinates, dive date, lead scientist) above a **true-to-scale inline SVG Bathymetric Depth & Plume Thermal Profile** (`5,950 m`–`6,450 m` with explicit broken-axis descent transit so the `6,312–6,420 m` vent zone reads at full analytical resolution, plotting all 4 waypoints and 5 assay depths `HL09-S01`–`S05` against seawater-to-plume temperature up to `348.6 °C`), anchored by a surface-recovery & drift status readout.
  - **Right Canvas (`1084px` on `1440px` desktop)**:
    1. **Unboxed Flush-Left Abyssal Masthead (`#07070a`)**: Monumental flush-left `HADAL LOG 09` (`88px` display sans, zero slash lockup, zero box frame, generous right-hand obsidian void), editorial hairline serif mission title (`Mariana Trench Hydrothermal Vent Field Log`, Challenger South Ridge), and a 4-cell hairline-ruled **Dive Extremes Strip** (`Max Depth`, `Hull Pressure`, `Bottom Time`, `Ambient / Plume Peak`).
    2. **Hard Polarity Flip to Warm Archival Paper (`#f4f1ea`) using a Left-Margin Index Ledger (`156px` quiet marginalia gutter + `1fr` data column)**:
       - **Section I — Chronological Descent Watch Log**: 4 full-width hairline-ruled horizontal watch rows (`08:14`, `09:02`, `10:41`, `11:55 UTC`) with UTC/depth block, observation narrative, and proportional thermal/visibility micro-gauges (zero cards).
       - **Section II — Water & Mineral Chemical Assay Matrix**: 7-column analytical chemistry table (`HL09-S01`–`HL09-S05`) with right-aligned `tabular-nums`, inline proportional hairline bars for `Temp (°C)` and `Fe (µM)`, and acidic/thermal peak highlights.
       - **Section III — Field Anomaly Addendum**: Technical incident register headed by a `2px` top vermilion signal bar (not a left-bordered serif blockquote), separating quantitative drift/recovery readouts (`+11.4 °C`, `90 s`, `14:36 UTC`) from the clinical incident record.
    3. **Asymmetric L-Frame Archive Custody Ledger (`#07070a`, flush-aligned to the dossier grid)**: Left-aligned multi-column custody sign-off displaying exact Checksum/Log Hash (`HL09-2026-11-18-9F4A`) and Custody (`Pelagic Hadal Data Archive · Verified Onboard`) without a centered single-line footer.

---

## 3. Pre-Build 4-Axis Mold Collision Check

| Axis | Verdict | Evidence Against KILL List |
|---|---|---|
| **1. Topology** | **Clear** | Eliminates the 5-band centered brochure sequence (topbar -> boxed hero/CTAs -> 3-col cards -> 50/50 quote/spec -> centered footer). Replaces it with a docked vertical bathymetric depth spine alongside a flush-left masthead, ruled UTC watch ledger, 7-column chemical assay matrix, technical incident strip, and asymmetric custody block. |
| **2. Spatial Frame** | **Clear** | Replaces the symmetrical centered `1120px` single-column stack with a full-bleed `1440px` asymmetric split (`356px` sticky left rail + `1fr` right canvas) and an internal `156px` marginalia-gutter grid on the archival paper plane. Zero centered boxes or 50/50 splits. |
| **3. Signature Props** | **Clear** | Zero literal or veiled reuse of fluted louvers, 4 corner L-brackets, circular stamp seal, `//` slash lockup, `01 / TOPIC` card tags, or paired hero CTA buttons. Only visual graphic is a subject-native bathymetric depth-vs-plume SVG plot and hairline data bars. |
| **4. Copy Cadence** | **Clear** | Replaces exhibition marketing prose, middot topbar triads, pull-quote attributions, and button CTAs with authentic shipboard watch-log timestamps, tabular telemetry registries, analytical chemistry column headers, clinical incident reporting, and formal hash/custody verification fields. |

**Pre-Build Gate Result:** `0 Collide` / `0 Recycled Signature Props` — **Cleared to build.**

---

## 4. Post-Build Recheck

- **KEEP Grammar Compliance**: Verified via static HTML/CSS audit — exact obsidian (`#07070a` / `#0b0b0f`) + warm archival paper (`#f4f1ea` / `#faf8f3`) polarity, single surgical vermilion (`#ff2e17`) restricted strictly to thermal peaks (`348.6 °C`, `292.0 °C`), acidic/iron assay extremes, ballast-abort flags, and `+11.4 °C` drift alert; `88px / 11px` (`8.0:1`) display-to-mono scale tension; `0px` radii, `0` box-shadows, `0` backdrop-filters, `0` gradients, `0` external URLs.
- **Dataset Completeness**: Verified programmatically against `experiment/dataset.md` — all 10 dive metadata values, 4 UTC waypoints (including italicized *Rimicaris*), 5 chemical assay rows across all 7 columns, full field anomaly incident note (`14:36 UTC`), and archive checksum/custody fields are present verbatim.
- **Axis Closest to Failing**: **Axis 4 (Copy Cadence)** — specifically the hairline-ruled monospace key/value rows in the left station registry and bottom custody ledge share the reference's terse uppercase tabular label discipline (`table.specs` cadence), and the single-line SVG callouts use middot separators. Because tabular label-value rows are a functional oceanographic instrument convention and none of the reference's exhibition topbar triads, `//` slash lockups, CTA buttons, card prefixes, or pull-quote structures appear, Axis 4 remains **Clear**.
- **Inspection Scope Note**: Verification covers raw HTML/CSS/SVG markup, automated completeness/ban assertions, and explicit `1440×900` width/coordinate geometry math; no live browser screenshot render was captured during this build step.

