# UnMold · Audit Rubric

Use this rubric to write testable Taste DNA cards, run the pre-build **Anti-Mold Gate**, and issue an evidence-backed audit verdict.

## 1. Converting vague taste into checkable Grammar (KEEP)

A Taste DNA card should hold **at most 7 KEEP rules**, drawn only from traits you actually observed in the reference(s) or explicit user preferences.

| Grammar axis | Vague (do not write) | Checkable (write like this) |
|---|---|---|
| **Color polarity & accent** | "Clean minimalist dark palette" | "Pure black (`#07070A`) or warm paper (`#F4F1EA`) base covering >= 90% of viewport; at most 1 surgical accent hue (`<= 5%` surface area); zero multi-stop rainbow gradients." |
| **Typography tension** | "Editorial modern fonts" | "Display-to-metadata scale ratio `>= 4:1`; hairline serif or ultra-condensed display paired with `10–12px` uppercase tabular metadata." |
| **Density & void rhythm** | "Balanced whitespace" | "Alternate high-density technical blocks (micro-tables/specs) with single-focus negative space (`>= 45%` open canvas); avoid uniform mid-density card grids." |
| **Material / optical / motion** | "Smooth tactile feel" | "Crisp optical boundaries (`0–2px` radius or sharp 1px rules), fast ease-out snaps (`140–220ms`), hard cuts instead of slow crossfades." *(Omit motion if only static images were provided.)* |
| **Anti-slop bans** | "No AI feel" | "Ban floating neon blobs, generic 3-column icon cards, decorative badge pills above every heading, and unearned glassmorphism blurs." |

## 2. The 4-Axis Mold Collision Check (KILL)

Check every proposed structure or draft against the reference's **KILL** list. Mark each axis **Clear**, **Borderline**, or **Collide**.

| Axis | Web / UI | Slides / Posters / Cards | Motion / Video Storyboards |
|---|---|---|---|
| **1. Topology** | Same vertical section sequence (e.g., Hero -> 3 feature cards -> split demo -> quote -> footer) | Same slide deck arc or identical top-middle-bottom poster band order | Same shot-type progression or beat sequence (e.g., grid open -> white flash -> gate close) |
| **2. Spatial Frame** | Same primary grid split, hero alignment, or repeating container geometry | Same framing symmetry, margin cage, or focal anchor coordinates | Same camera angle family, Z-axis staging, or symmetry lock |
| **3. Signature Props** | Recycled icons, corner brackets, tilted floating cards, fluted blinds, wireframe globes | Recycled emblems, tape strips, barcode stickers, stamp seals, decorative frames | Recycled hero geometry, custom transitions, signature particles or overlays |
| **4. Copy & Micro-Pattern Cadence** | 1-to-1 swap of `"2-word EN // 4-word CN"`, numbered slash eyebrows (`01 / SECTION`), identical `H2 left + mono range right` section headers, paired CTAs, or matching bottom prose+table split | Same title/subhead/caption slot lengths, section-index prefixes, and punctuation gimmicks | Same on-screen title card rhythm, countdown syntax, or ending lockup formula |

### Pre-Build Gate Rule (Single or Multi-Piece Series)
- **Cumulative KILL rule**: When working from 2+ prior pieces, check collisions against **each** prior piece's mold; breaking Piece 1's mold only to clone Piece 2's spatial frame (e.g., sticky dark rail + marginalia ledger) still counts as a collision.
- **0–1 Collide** (and **0** literal signature-prop reuse against any prior piece): Proceed to build. State any `Borderline` axis explicitly.
- **>= 2 Collide** against any prior piece, or **any literal Signature Prop reuse** (unless explicitly requested as a user exception): **Stop and redraw** the structural seed before writing final code, layout, or shot list.
- **Domain & Spec Pre-Flight**: Confirm zero unauthorized `<script>` / external dependencies, zero unrequested decorative gadgets, and zero CSS `text-transform: uppercase` rules touching case-sensitive SI units (`mM`, `µM`, `mL`, `mg`, `m`, `µmol`) or chemical symbols.

## 3. Subject-Native Structural Seeds

When stuck, never fall back to the reference's layout. Pick a structural metaphor native to the *new subject* first:

- **Archive / Catalog**: numbered specimen index, marginalia ledger, contact sheet, fold-out datasheet
- **Process / Time**: horizontal field timeline, telemetry strip, changelog diff, before/after split bench
- **Physical Artifact**: lab label, shipping manifest, receipt slip, darkroom print sleeve, architectural blueprint title block
- **Argument / Analysis**: two-column proof & counter-evidence sheet, annotated diagram with callout rail, layered zoom narrative

## 4. Audit Verdict Matrix (2×2)

When auditing a draft against a reference or Taste DNA, assign exactly one verdict:

| | **New Bones (0–1 Mold Collisions)** | **Cloned Mold (>= 2 Collisions or Recycled Prop)** |
|---|---|---|
| **Taste Kept (KEEP rules satisfied)** | **`Pass`** — Consistent aesthetic signature with fresh structure. Note the closest edge case. | **`Reskinned Mold`** — Looks like a text-swap of the old piece. Keep palette/type rules; replace colliding topology, spatial frame, and recycled props first. |
| **Taste Drift (KEEP rules broken)** | **`Taste Drift`** — Fresh layout, but fell back to generic AI styling or broke user polarity/contrast/bans. Keep the new structure; enforce the violated KEEP numbers. | **`Both Broken`** — Generic template feel *and* wrong taste. Discard the draft's layout seed first, pick a Subject-Native Seed, then reapply KEEP grammar. |
