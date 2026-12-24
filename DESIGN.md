# DESIGN.md

An executable anti-slop design rulebook for AI coding and design agents building **Web UI** and **Slide Decks**.

**Core stance:** Reject templated visuals, meaningless decoration, text bloat, and fabricated data. Keep every surface deliberate, legible, and grounded in real content.

**Constraint levels:**
- **MUST / MUST NOT**: Non-negotiable requirement unless the user explicitly overrides it.
- **SHOULD / SHOULD NOT**: Default baseline; deviate only when an explicit exception applies.
- **MAY**: Optional refinement when it improves clarity.

**Overarching exception rule:** Numeric defaults in this document exist to prevent visual bloat, not to create rigid quotas. Agents **MUST NOT** sacrifice brand identity, usability, accessibility, or informational/scientific integrity to hit a numeric target.

---

## Core Rules

*Scope: All surfaces (Web UI and Slide Decks).*

### 1. Anti-Slop Bans
- Agents **MUST NOT** use generic AI visual clichés unless explicitly requested: purple/neon gradients, glowing text, glassmorphism blobs, pulsing/breathing status icons, or decorative 3-column feature cards.
- Agents **MUST NOT** add decorative clutter: uppercase eyebrow labels above headings (e.g., `OUR FEATURES`), redundant section dividers, emojis as UI icons, middle dots (`·`) as decorative separators, or arrow symbols (`→`) in running prose.
- Agents **MUST NOT** fabricate data, metrics, user personas (e.g., "Sarah Chen", "Marcus Chen"), fake hero dashboards, or Lorem Ipsum. Use real data, real schemas, or clearly labeled `[TBD: missing metric]` placeholders.

### 2. Accessibility & Contrast
- Normal body and UI text **MUST** achieve at least **WCAG AA 4.5:1** contrast against its background.
- Large text (`≥24px` regular or `≥18.67px` bold in web UI; `≥18pt` regular or `≥14pt` bold on slides) and essential UI controls or chart elements **MUST** achieve at least **3:1** contrast.
- Agents **MUST NOT** use low-contrast light grays such as `#9CA3AF` on white (`#FFFFFF`, ~2.5:1) for readable body, label, or metadata text. Use `#4B5563` or darker on white for secondary text; reserve lighter grays strictly for non-essential disabled states or subtle dividers.
- Visual hierarchy **MUST NOT** rely on color alone. Combine at least two cues—such as size, spacing, position, and restrained weight—so hierarchy remains clear for color-vision-deficient readers and grayscale prints.

### 3. Typography
- Surfaces **SHOULD** use one clean sans-serif typeface throughout (monospace **MAY** be used for code, identifiers, and tabular numbers). Avoid mixing serif and sans-serif inside a product UI or data slide unless an established brand system requires it.
- Surfaces **SHOULD** default to a **3-tier type scale** (see medium-specific baselines below). *Exception:* Add a fourth step only when genuine structural hierarchy (e.g., editorial display titles, dense data tables, or footnote attribution) requires it.
- Weight **SHOULD** default to Regular (`400`) or Medium (`500`), capping routine emphasis at Semibold (`600`). *Exception:* Bold (`700`) **MAY** be used sparingly where legibility, small-size contrast, or brand typography requires it.

### 4. Color, Spacing & Iconography
- Surfaces **SHOULD** default to **~90% neutrals** (clean canvas, dark neutral text, subtle `1px` borders) plus **one primary accent color** for the main action or key highlight. *Exception:* Expand the palette for established brand guidelines, semantic status colors (error, warning, success), or multi-series charts where distinct, colorblind-safe hues carry data meaning.
- Spacing **SHOULD** follow a strict **4px / 8px scale** (`4, 8, 12, 16, 24, 32, 48, 64`). Avoid arbitrary pixel offsets.
- Design tokens **MUST** be named by semantic role (`bg-canvas`, `bg-surface`, `border-subtle`, `text-primary`, `text-secondary`, `accent-primary`), never by poetic names (`ink`, `paper`, `ember`).
- Each surface **SHOULD** use a single cohesive icon set with uniform stroke weight. Avoid defaulting to generic Lucide icons when a cleaner or product-matched icon set is available.

### 5. Copy Discipline
- First-draft prose **SHOULD** be tightened by **~30–50%** to remove filler, hedging, and repetition.
- Metric tiles and compact cards **SHOULD NOT** contain full sentences; use one value plus one short label, moving secondary context to tooltips, hover states, or footnotes.
- *Exception:* **MUST NOT** delete text that carries essential usability guidance, accessibility labels, safety/legal disclaimers, or scientific evidence (see Slide Decks).

---

## Web UI

*Scope: Web applications, dashboards, marketing pages, and interactive components.*

- **Default type baseline:** `20px` (page/section title), `16px` (primary body/value), `14px` (secondary label/metadata), with `12px` permitted only for dense table headers or footnotes where contrast remains ≥4.5:1.
- **State completeness:** Agents **MUST** design and handle `default`, `empty`, `loading`, `error`, and `overflow` states for every interactive view—never only the ideal populated state.
- **Layout stability:** Components **MUST NOT** cause abrupt layout shifts on load, hover, or data updates. Reserve dimensions for dynamic content and async media.
- **Edge-case stress testing:** Before finalizing, agents **SHOULD** test layouts against long titles, missing fields, zero-row tables, and narrow viewports.
- **Motion:** Transitions **SHOULD** be fast (`150–200ms`), subtle, and functional (confirming state change or user feedback). Avoid scroll-reveal theatrics and continuous ambient animations.

---

## Slide Decks

*Scope: Presentation slides (HTML, PowerPoint, Keynote, Google Slides), with emphasis on scientific and technical decks.*

**Precedence:** [SLIDES.md](https://github.com/LyuWeiBio/slide-design-rules/blob/main/SLIDES.md) is authoritative for presentation-specific requirements, profile defaults, workflow, and scoped exceptions. Non-conflicting Core Rules remain applicable; do not weaken accessibility or evidence integrity.

- **Typography:** Follow the selected profile, type scale, and role-specific floors in SLIDES.md.
- **One takeaway per slide:** Each content slide **SHOULD** state its single conclusion directly in the title (e.g., "Treatment X cut off-target edits by 62% across 3 cell lines") rather than using generic labels like "Results" or "Overview".
- **Whitespace:** Follow the selected Talk or Report profile and slide-type exceptions in SLIDES.md; split overcrowded slides rather than shrinking below the applicable font floor.
- **Evidence integrity (Scientific & Technical Slides):** Visual simplification **MUST NOT** strip scientific rigor. Data and result slides **MUST** retain applicable key evidence: sample sizes (`n`), uncertainty measures (SD, SEM, 95% CI, or error bars), key boundary conditions or limitations, and essential method/assay context. Place secondary method details in a compact, readable footer (role-specific floor in SLIDES.md, ≥4.5:1 contrast) rather than deleting them.
- **Flat, aligned visuals:** Charts and diagrams **MUST NOT** use 3D effects, heavy drop shadows, or nested decorative boxes. Match chart styling to the deck's neutral base and use the accent color (or a restrained colorblind-safe palette for multi-series data) to direct attention to the key series.

---

## Agent Workflow

*Scope: Execution loop for AI coding and design agents.*

Agents **MUST NOT** treat the first draft as final. Match exploration depth to task scale and risk:

1. **Map & Constrain:** Enumerate all required screens/slides, data inputs, and edge states before generating layouts. Read `DESIGN.md` and lock semantic tokens first.
2. **Scale-Matched Exploration:**
   - *Small tweak / routine slide / single component:* **1–2** focused drafts.
   - *Key product screen / master slide template:* **3–5** structurally distinct layout options.
   - *Flagship page / brand-defining redesign:* **5–10** options (referencing strong real-world benchmarks where helpful).
3. **Select & Consolidate:** Choose the cleanest structural base, merge the strongest elements from other drafts, and discard the rest.
4. **Two Refinement Passes:**
   - **Pass 1 — Subtraction:** Cut filler text, remove eyebrow labels, decorative dividers, redundant boxes, and visual noise while verifying no required evidence or accessibility labels were lost.
   - **Pass 2 — Polish & Audit:** Verify WCAG AA contrast (`≥4.5:1` / `≥3:1`), non-color hierarchy cues, `4/8px` spacing alignment, icon consistency, and edge/error states.

### Subtraction-Pass Prompt (Use After Draft 1)
> Audit the current output against `DESIGN.md`. Run a subtraction-only pass: remove filler copy, eyebrow labels, decorative dividers, unnecessary boxes, and generic gradients. Verify WCAG AA contrast (no light gray text on white), ensure hierarchy uses size/spacing/position in addition to color, and confirm all required data, states, and scientific evidence (`n`, uncertainty, limitations, method notes) remain intact. Do not add new decorative widgets.

---

## Before / After Examples

### Example 1 — Scientific Result Slide (Noise Removed, Evidence Preserved)

**Before (AI slop):**
- Title: `KEY RESULTS` (with eyebrow `PHASE 2 BREAKTHROUGH` and purple gradient header bar)
- Layout: 3 shadowed rounded cards with rocket/sparkles emojis and full-sentence paragraphs praising "dramatic improvements"
- Missing: Sample size, variance, assay condition, and negative/null finding

**After (`DESIGN.md` applied):**
- **Title (`30pt`, Medium, `#111827`):** `Compound B reduced viral load by 1.8 log10 at 48 h, with no gain over control at 12 h`
- **Visual (60% width, flat chart):** Neutral gray bars for Vehicle and Compound A; single accent color (`#1D4ED8`) for Compound B; error bars showing 95% CI
- **Right summary column (30% width, generous whitespace):**
  - `−1.8 log10` / `48 h viral titer vs. vehicle (p = 0.004)`
  - `n = 6` / `biological replicates per group`
  - `Limitation:` `Single cell line (A549); in vivo PK not yet tested`
- **Footer (`12pt`, `#4B5563` on `#FFFFFF`, contrast 7.5:1):** `Assay: RT-qPCR normalized to GAPDH; two-sided Mann–Whitney U test.`

### Example 2 — Web UI Metric Card (Contrast & Copy Fixed)

**Before (AI slop):**
- Purple-bordered card with pulsing green dot, bold `99.4%`, eyebrow `SYSTEM PERFORMANCE`, sentence `"Our pipeline has achieved an extraordinary level of uptime across all regions this month!"`, and `#9CA3AF` timestamp on white.

**After (`DESIGN.md` applied):**
- Clean `1px` neutral border (`#E5E7EB`) on `#FFFFFF` surface, `16px` padding:
  - Label (`14px`, Medium, `#4B5563`): `Pipeline success rate (30d)`
  - Value (`20px`, Semibold, `#111827`): `99.4%` + plain delta badge (`+0.3%`, `#065F46` on `#ECFDF5`)
  - Metadata (`14px`, Regular, `#4B5563`, contrast ≥7:1): `1,248 / 1,255 runs (7 timeouts)` — full breakdown on click/hover
