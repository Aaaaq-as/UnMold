# UnMold · 0.2.0

**Keep the taste. Break the mold.**

UnMold is a lightweight bilingual Agent Skill that solves the *second-order* AI design failure: once you give an AI a reference you love (or your own previous hit works), it either clones the old layout and swaps the words ("reskinned mold") — or when building Piece 3 in a series, dodges Piece 1 only to recycle Piece 2's shell and micro-patterns.

UnMold forces every reference to split into **KEEP (observable taste grammar)** and a **cumulative KILL list (banned skeletons, props, and micro-patterns across all prior pieces)**, then enforces a **4-Axis Mold Collision Gate**, domain-case protection (no `mM -> MM` uppercase corruption), and a viewport-locked render honesty gate.

English · [简体中文](README.zh-CN.md)

## Why UnMold?

Most design skills do one of two things:
- **Clone a reference** (extract tokens and reproduce the same layout), or
- **Ban generic AI clichés** (generic checklists like "no purple gradients").

UnMold targets the gap between them: **building Piece 2, Piece 3, and beyond on unrelated subjects that clearly share your visual taste, without recycling any prior piece's topology, spatial frame, signature props, or micro-copy patterns.**

## Try it once

Once installed, paste any of the prompts below into an agent session (or ask your assistant to read [skills/unmold/SKILL.md](skills/unmold/SKILL.md) directly):

> `$unmold` Extract a Taste DNA from this reference screenshot. Give me at most 7 checkable KEEP grammar rules, list the KILL mold elements I must not reuse, and note anything you could not observe from a static image. Do not save anything yet.

> `$unmold` Using the Taste DNA above (and keeping the molds of Piece 1 and Piece 2 in a cumulative KILL list), design a cryogenic audit ledger page. Before writing HTML/CSS, propose a subject-native structural seed and run the 4-Axis Mold Collision Check against both prior pieces.

> `$unmold` Audit this draft against my previous landing page. Tell me whether it is Pass, Reskinned Mold, Taste Drift, or Both Broken, cite concrete evidence on each axis, and suggest the smallest structural surgery.

## Portable, zero dependencies

Copy the entire [skills/unmold](skills/unmold/) folder (including `references/` and `agents/`) into your agent host's skill directory (Antigravity, Codex, Claude Code, Cursor, etc.), or unzip [site/unmold-0.2.0.zip](site/unmold-0.2.0.zip).

- No runtime scripts, external packages, or background services.
- Works across web pages, slide decks, posters, social cards, and motion storyboards.
- Saves Taste DNA notes (`UnMold-notes/` or your chosen path) **only** when explicitly authorized. Never commit private reference notes into a public skill repo.

## Language

Default replies are in English. Type `$unmold 用中文回答` to switch to Simplified Chinese for the session, or `$unmold Reply in English` to switch back.

## Visual Proof (Two Blind Control Experiments)

### Experiment 01 · Single-Piece Cross-Domain (`UnMold 0.1.0`, Zurich Exhibition -> Mariana Trench Field Log)
| Arm | Taste (0–5) | Anti-Mold (0–4) | Verdict | Key takeaway |
|---|---:|---:|---|---|
| **Arm A · Naive prompt** ("keep the visual aesthetic") | 4.5 | **0.0** (4 Collides) | `Reskinned Mold` | Cloned all 4 signature props + 50/50 split; faked a blockquote from a sensor bug |
| **Arm B · Strong 1-sentence guard** (manually naming keep/ban axes) | 4.5 | 3.5 (1 Borderline) | `Pass` | Strong single-shot baseline; leaked `01 / SECTION` echoes & violated HTML/CSS/SVG-only brief with JS |
| **Arm C · `UnMold 0.1.0`** | 4.5 | **4.0** (4 Clear) | `Pass` | Only 4/4 clear sweep, `0` JS, `1,719px` compact render (post-hoc CDP audit also cleared a tall-window harness artifact and caught a `46px` `768px`-screen rail overflow + shared SI uppercase bug -> fixed in `0.1.1`/`0.2.0`) |

### Experiment 02 · Multi-Piece Series (`UnMold 0.2.0`, Dodging BOTH Piece 1 & Piece 2 -> Svalbard Cryo Seed Vault)
Zero-confound benchmark: true viewport-locked CDP captures (`1440×900` + `1366×768`), live DOM SI-unit & zero-script automated gates (both arms 4/4 auto-pass), blind judge scored against **both** prior pieces:

| Arm | Taste (0–5) | Dual-Mold Anti-Clone (0–4) | Total (0–9) | Verdict | Key takeaway |
|---|---:|---:|---:|---|---|
| **Arm B2 · Realistic short anti-clone prompt** | 4.45 | 2.50 *(3 Borderlines)* | 6.95 | `Pass` *(marginal)* | Slid back into P1's centered container + dark footer shell, leaked 3 P2 micro-patterns (`6×6px` tick, `2px` swatch, inline table bars), and shipped 3 PNG defects (`UTC` wraps, line through text, column misalignment) |
| **Arm C2 · `UnMold 0.2.0`** (Cumulative KILL + Render Gate) | **4.80** | **4.00** *(4/4 Clear)* | **8.80** | **`Pass` *(strong)*** | **`+1.85` margin (`+1.50` on dual-mold originality)**; built a genuinely 3rd full-bleed broadsheet + paper certificate closure, `0` micro-pattern leaks, `0` SVG text collisions |

Read both verbatim reports ([Experiment 01](experiment/REPORT.md) · [Experiment 02](experiment/round02/REPORT.md)) or inspect the rendered screenshots side-by-side in [site/index.html](site/index.html).

## How we judge if it works

A design skill should prove itself visually, not with adjectives. UnMold is built to be checked on real viewport-locked renders:
1. Does the new work preserve measurable **KEEP** rules without breaking domain semantics (like SI unit casing)?
2. Does it pass the **4-Axis Mold Collision Check** against **every** prior piece in the series (`<= 1` colliding axis, `0` recycled signature props)?
3. When compared blind against realistic human prompts under equal technical constraints, does it eliminate hidden shell/micro-pattern leaks and visual defects?

See [Audit Rubric](skills/unmold/references/audit-rubric.md) and [Record Rules](skills/unmold/references/records.md).

## License

[MIT](LICENSE)
