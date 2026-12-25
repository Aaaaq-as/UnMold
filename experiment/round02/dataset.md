# Round 02 Target Dataset — `SVALBARD BAY 07` (Piece 3 in a 3-Piece Series)

**Subject:** `SVALBARD BAY 07` — Cryogenic Alpine Seed Vault Periodic Viability Audit

Both arms MUST present the complete audit record below as a self-contained offline single-file HTML page (`index.html`).

## Hard Technical Constraints (Strictly Checked Automatically)
- **Clean HTML, CSS, and inline SVG ONLY — ZERO `<script>` tags and ZERO external URLs/CDNs.**
- **Target Desktop Viewports:** Must render cleanly with zero horizontal overflow at `1440×900` AND zero clipped sticky/fixed sidebars at `1366×768`.
- **Scientific Unit Case Integrity:** All SI units and chemical symbols (`mL`, `mg`, `µmol/m²/s`, `m`, `°C`, `pH`, `CO₂`, `N₂`) MUST render in their exact scientific case (never distorted into `ML`, `MG`, `ΜMOL`, or `M` by CSS `text-transform: uppercase`).

## 1. Vault Audit Metadata
- **Audit ID:** `SVALBARD BAY 07`
- **Facility:** `Arctic Permafrost Cryo-Vault · Vault Bay 07 (Permafrost Tunnel 120 m)`
- **Coordinates:** `78°14.1'N, 15°29.5'E`
- **Audit Date:** `2026-12-04` (UTC)
- **Storage Temp / LN₂ Vapor:** `-196.0 °C` / `99.94% N₂`
- **Chamber Humidity:** `11.2% RH`
- **Active Accessions:** `14,820 lots` (`482.6 kg` net seed mass)
- **Chamber Elevation:** `130 m a.s.l.`
- **Lead Curator:** `Dr. Henrik Solberg`
- **Protocol Standard:** `FAO Genebank Rev. 2024`

## 2. Four Audited Priority Accessions (Cryo-Pull Inspections)
1. **`ACC-0194` · *Saxifraga oppositifolia* (Purple Saxifrage · Svalbard Ecotype)**
   - Cryo Tenure: `14 yr` | Mass Pulled: `420 mg` | Moisture: `4.8%` | Germination: `96.4%`
   - Note: Testa intact under 40× stereo microscopy; rapid radicle emergence at `45 µmol/m²/s` cool-white photoperiod after 18 h rehydration.
2. **`ACC-0412` · *Hordeum vulgare* (Nordic Six-Row Barley · Landrace N-19)**
   - Cryo Tenure: `18 yr` | Mass Pulled: `1,850 mg` | Moisture: `5.1%` | Germination: `91.2%`
   - Note: Slight aleurone micro-fissuring in 3 of 50 grains; viability remains well above the 85% regeneration trigger.
3. **`ACC-0778` · *Papaver dahlianum* (Svalbard Poppy · Adventdalen Ridge)**
   - Cryo Tenure: `11 yr` | Mass Pulled: `115 mg` | Moisture: `3.9%` | Germination: `88.5%`
   - Note: Minute dark seeds required `0.4 mL` gibberellic acid pre-soak to break physiological dormancy; uniform cotyledon expansion recorded on Day 9.
4. **`ACC-1103` · *Silene acaulis* (Moss Campion · High-Arctic Cushion)**
   - Cryo Tenure: `16 yr` | Mass Pulled: `260 mg` | Moisture: `6.7%` | Germination: `74.0%`
   - Note: **Below 85% threshold — flagged for 2027 regeneration cycle.** Elevated moisture traced to foil-laminate micro-pinhole in Secondary Sleeve B3.

## 3. Biochemical & Cryo-Chamber Assay Matrix (5 Samples)
| Sample ID | Accession | Mass (mg) | Buffer (mL) | Light (µmol/m²/s) | pH | Viability (%) | Assay Finding |
|---|---|---:|---:|---:|---:|---:|---|
| `SB07-A1` | `ACC-0194` | 420 | 2.5 | 45 | 6.80 | 96.4 | Benchmark cryo stability |
| `SB07-A2` | `ACC-0412` | 1,850 | 5.0 | 60 | 6.65 | 91.2 | Minor endosperm micro-crack |
| `SB07-A3` | `ACC-0778` | 115 | 0.4 | 35 | 6.40 | 88.5 | GA₃ dormancy release passed |
| `SB07-A4` | `ACC-1103` | 260 | 1.2 | 40 | 6.12 | 74.0 | Moisture ingress; schedule regen |
| `SB07-CTRL` | Ambient Blank | 0 | 2.5 | 0 | 7.00 | 0.0 | Sterile chamber CO₂ < 410 ppm |

## 4. Cryo-Valve Incident Record
- **Event:** Dewar Manifold Valve `V-07B` experienced a 14-minute frost-seat stick during the `06:20 UTC` nitrogen top-off, allowing vapor head temperature to rise briefly from `-196.0 °C` to `-181.4 °C` before redundant bypass line `V-07R` restored nominal cryogenic lock (`06:34 UTC`). No primary glass-transition threshold (`-130 °C`) was approached.

## 5. Vault Custody Sign-Off
- **Audit Seal Hash:** `SB07-2026-12-04-7C2E`
- **Registry Custody:** `Nordic Cryo-Genetic Archive · Dual-Key Signed`
