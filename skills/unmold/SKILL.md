---
name: unmold
description: "Extract visual taste grammar from references and create fresh work without cloning old layouts, shots, or motifs—even across multi-piece series. Use to distill a Taste DNA, apply an aesthetic to a new subject without reskinning any prior piece, or audit a draft for template cloning or generic AI drift. 适用于提取审美语法、跨题材及多部曲连续复用风格而不套旧骨架、以及排查草稿是否换字套壳或走味。Skip when an exact template fill or pixel-identical clone is requested."
---

# UnMold

**Keep the taste. Break the mold.**

## Language

Default to English for replies. Honor an explicit language request or active user preference. “用中文回答” switches to Simplified Chinese for this conversation and “Reply in English” switches back. A one-reply override expires after that reply. Keep the deliverable in the language requested by the user and preserve source text unless asked to translate it.

For Chinese, the equivalent [中文流程](references/workflow.zh-CN.md), [撞壳评审标尺](references/audit-rubric.zh-CN.md), and [档案约定](references/records.zh-CN.md) are available. Use the rules below if reference files are unavailable.

## Core rule: split Grammar from Mold

Reusing taste is **not** reusing a skeleton. Separate every reference into two explicit lists before designing anything:

| Layer | What belongs here | Rule |
|---|---|---|
| **KEEP · Taste Grammar** | Color polarity & accent budget, typographic tension, density/void rhythm, observed optical/material/motion physics, explicit anti-slop bans | Keep and state as observable, checkable constraints (never vague adjectives like "premium" or "clean"). |
| **KILL · Old Mold** | Section/shot topology, spatial frame & container geometry, signature props/motifs, copy & micro-pattern cadence | Ban from reuse. When building Piece 2, 3, ... in a series, **merge every prior piece's mold into one cumulative KILL list** so Piece N never clones Piece N−1. |

## Choose the entry mode

Deliver what the user asked for first; stay within authorized scope.

- **Extract (Distill Taste DNA).** Inspect 1–3 user-provided references (images, URLs, video frames, slides, or code). Output a compact **Taste DNA Card** containing: (1) **KEEP** — at most 7 testable grammar rules; (2) **KILL** — the cumulative mold elements from every inspected piece that must not be cloned; (3) **Evidence Limits** — traits not observable in the provided input (for example, do not invent motion cadence from a static screenshot).
- **Create (Same Taste, New Bones).** Apply an existing Taste DNA (or extract one first) to a **new subject** (webpage, poster, slide deck, social card, or motion storyboard). Before writing final code, copy, or shot lists, pass the **Anti-Mold Gate** below.
- **Audit (Detect Reskinning or Drift).** Compare a draft against one or more prior pieces or a Taste DNA using the [Audit Rubric](references/audit-rubric.md). Classify into one of four verdicts (`Pass`, `Reskinned Mold`, `Taste Drift`, `Both Broken`), cite concrete evidence, and give minimal surgical fixes. If asked only for an audit, report findings and stop.

## Anti-Mold Gate (mandatory before creating)

1. **Merge Cumulative KILL List.** List the banned topology, spatial frame, signature props, and micro-copy patterns from *all* referenced prior pieces (not just the first one).
2. **Derive a Subject-Native Seed.** Choose the primary layout, reading flow, or shot progression from what the *new subject* actually is (e.g., specimen matrix, calibration certificate, telemetry strip, contact sheet, ledger, split bench) — never by cloning any prior piece's frame or section arc.
3. **Run the 4-Axis Mold Collision Check** against the cumulative **KILL** list (see [Audit Rubric](references/audit-rubric.md)):
   - **Topology**: Is the section, slide, or shot sequence structurally different from every prior piece?
   - **Spatial Frame**: Are the primary composition axis, column split, and container geometry new?
   - **Signature Props**: Are recurring visual motifs, icons, frames, or geometric props from every prior piece absent?
   - **Copy & Micro-Pattern Cadence**: Did you avoid 1-to-1 title/eyebrow numbering (`01 / TAG`), section header formulas, and bottom-band pairings?
4. **Stop-and-Redraw.** If **2 or more axes collide** with *any* prior piece — or if a signature prop is recycled literally — stop and redesign the structural seed before generating the final artifact.
5. **Build and Recheck.** Obey all **KEEP** grammar rules and brief constraints. Run a brief post-build check and name the axis closest to failing.

## Spec discipline, evidence, and memory

- **Brief constraints beat cleverness.** Strictly obey technical boundaries in the brief (e.g., `HTML/CSS/SVG only` means `0` `<script>` tags). Never inject unrequested decorative gadgets (fake barcodes, extra badges, synthetic shadows) absent from the reference grammar.
- **Protect domain integrity over typography tricks.** Never let carried-over styling rules (such as `text-transform: uppercase`) corrupt case-sensitive domain semantics like SI units (`mM`, `µM`, `mL`, `mg`, `m`, `µmol`), chemical formulas (`H₂S`, `Fe`, `CO₂`), or code identifiers.
- **Verify what you actually saw.** Never claim visual pass or layout-rhythm pass if you only read markup without viewing a real viewport-locked render (such as `captureBeyondViewport` at the target viewport, plus a short-viewport check like `768px` height for sticky/fixed regions). State inspection gaps plainly.
- **Do not flatten user exceptions.** If the user explicitly asks to keep one specific motif or layout element, record it as an intentional exception and break the mold on the remaining axes.
- **Save only with authorization.** Follow [Record Rules](references/records.md) before writing Taste DNA files (`UnMold-notes/` or user-specified path). Never bundle private reference archives into a shared skill. Never alter global instructions, install dependencies, start background services, or publish by default.
