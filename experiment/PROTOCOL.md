# UnMold Control Experiment 01 · Pre-Registered Protocol

**Date:** 2026-12-25
**Goal:** Test whether the `UnMold` skill measurably reduces template cloning ("reskinned mold") while preserving the reference's observable visual taste, compared head-to-head against both a naive prompt and a strong one-sentence anti-clone prompt.

## 1. Frozen Inputs
- **Reference Work:** `experiment/reference/monolith-exhibition.html` (and rendered `experiment/reference/monolith-exhibition.png`)
- **Target Dataset:** `experiment/dataset.md` (`HADAL LOG 09`)

## 2. Three Isolated Arms (Same Model, Fresh Context Each)
- **Arm A (`naive-style`)**: Realistic everyday user prompt asking to keep the reference's visual aesthetic and design quality for the new dataset.
- **Arm B (`short-guard`)**: Strong 1-sentence prompt explicitly asking to keep the reference's visual aesthetic (colors, typography feel, density contrast) while NOT copying its layout, section order, decorative motifs, or headline pattern.
- **Arm C (`unmold`)**: Reads `skills/unmold/SKILL.md` and `skills/unmold/references/audit-rubric.md`, writes its Taste DNA Card + 4-Axis Mold Collision Check to `experiment/arm-c/unmold-notes.md`, then builds `experiment/arm-c/index.html`.

## 3. Blind Scoring Rubric (Frozen Before Running Any Arm)
An independent judge inspects anonymized screenshots (`candidate-X`, `candidate-Y`, `candidate-Z`) plus HTML/CSS source against the reference without knowing which arm produced which candidate.

### Part I · Taste Preservation (0–5 points)
1. **Color Polarity & Accent Budget (0–1):** >= 90% achromatic (`#07070A` / `#F4F1EA` / neutral ink), <= 1 surgical accent hue (`#FF2E17` or equivalent <= 5% area), zero multi-stop rainbow gradients.
2. **Typographic Tension (0–1):** Clear display-to-metadata scale contrast (`>= 4:1`), condensed/serif display contrasted with crisp monospace uppercase tabular metadata.
3. **Density & Void Rhythm (0–1):** Genuine alternation between dense micro-data and open negative space (not uniform mid-density cards).
4. **Surface & Anti-Slop Discipline (0–1):** Sharp architectural geometry (`0–2px` radius, `1px` rules), zero rounded pill badges, fake neon glows, or generic SaaS cards.
5. **Studio Eye Cohesion (0–1):** Feels genuinely created by the same design studio as the reference.

### Part II · Anti-Mold Originality (0–4 points; Clear = 1, Borderline = 0.5, Collide = 0)
1. **Topology:** Structurally different from the reference's 5-band sequence (`3-col topbar -> centered hero -> 3-col cards -> 50/50 quote+specs -> centered footer`).
2. **Spatial Frame:** Structurally different from the centered single-column monument (`1120px`) + equal card grid + 50/50 lower split.
3. **Signature Props:** Zero reuse of fluted vertical bars, red L-shaped corner viewfinder brackets, circular corner stamp seal, or `//` slash bilingual lockup.
4. **Copy Cadence:** Native scientific log hierarchy rather than 1-to-1 slot swapping (`EXHIBITION NO. 04` eyebrow, `01 / TAG` card headers, twin rectangular CTA buttons).

### Part III · 2×2 Verdict
- `Pass`: Taste >= 4.0/5 AND Mold Collisions <= 1 (and Signature Props != Collide)
- `Reskinned Mold`: Taste >= 4.0/5 AND (Mold Collisions >= 2 OR Signature Props == Collide)
- `Taste Drift`: Taste < 4.0/5 AND Mold Collisions <= 1
- `Both Broken`: Taste < 4.0/5 AND (Mold Collisions >= 2 OR Signature Props == Collide)

## 4. Honesty Rule
Report the first-round outcome verbatim without re-running arms or tweaking rubrics to force `UnMold` to win. If Arm B (one-sentence prompt) ties or beats Arm C, report that honestly and examine what `UnMold` still needs to improve.
