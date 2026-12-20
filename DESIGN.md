# DESIGN.md — Anti-Slop Design Rules for Web & Slide Decks

Drop this file into any repo or pass it to Codex / Gemini before generating UI screens, web pages, or presentation slides.

---

## 1. Hard Bans (Zero AI Slop)

Never use any of the following unless explicitly requested by the user:
- Purple/blue/neon gradients, glowing text, glassmorphism blobs, or pulsing/breathing icons
- Eyebrow labels above headings (e.g., `OUR FEATURES`, `WHY CHOOSE US`)
- Redundant section names, decorative section dividers, or generic 3-column feature cards
- Emojis as UI icons, middle dots (`·`) as decorative separators, or arrow symbols (`→`) in prose
- Scroll-reveal gimmicks, abrupt transitions, or layout shifts during load/interaction
- Mixing serif and sans-serif inside a product UI or data slide
- Default generic Lucide icons when a cohesive alternative icon set is available
- Fake placeholder names (e.g., "Sarah Chen", "Marcus Chen"), fake hero dashboards, or Lorem Ipsum
- Poetic color token names (`ink`, `paper`, `ember`) — always name tokens by semantic role

---

## 2. Typography & Visual Hierarchy

- **One typeface** across the entire product or deck (clean sans-serif; monospace only for code/data/IDs).
- **Three core sizes only**:
  - Web UI: `20px` (page/section title), `16px` (primary body / card figure), `14px` (secondary label / metadata). Use `12px` sparingly for table headers or footnotes only.
  - Slide Decks (16:9): Fixed 3-tier scale — e.g., `28–32pt` (takeaway title), `18–20pt` (section/chart header), `13–15pt` (body/annotations).
- **Weight discipline**: Default to `Regular (400)` or `Medium (500)`; cap at `Semibold (600)`. Avoid `Bold (700+)` for routine emphasis.
- **Hierarchy via color, not weight**: Separate primary, secondary, and muted text using contrast levels (e.g., `#111827` → `#4B5563` → `#9CA3AF`) rather than bolding everything.

---

## 3. Color, Spacing & Iconography

- **90%+ neutrals**: Clean white/off-white canvas, subtle neutral borders (`1px`), dark neutral text.
- **One restrained accent color** for the single highest-priority action, active state, or key data highlight.
- **Strict spacing scale**: Every margin, padding, and gap must come from a 4px/8px scale (`4, 8, 12, 16, 24, 32, 48, 64`). No arbitrary pixel values.
- **Semantic design tokens only**: Name tokens by function — `bg-canvas`, `bg-surface`, `border-subtle`, `text-primary`, `text-secondary`, `text-muted`, `accent-primary`.
- **Single icon set & stroke weight**: Use one cohesive icon pack and consistent stroke width across every screen or slide.

---

## 4. Content & Copy Discipline

- **Delete excess text**: Cut copy by 40–50% on every pass.
- **No full sentences inside cards or metric tiles**: Use one number/value + one short label; move explanations to hover, tooltips, or footnotes.
- **Real data only**: Design with actual datasets, real metrics, real labels, and real edge-case strings — never tidy fabricated numbers.

---

## 5. Surface-Specific Rules

### Web Pages & Apps
1. **Map every state before styling**: Design `default`, `empty`, `loading`, `error`, and `overflow` states for every view.
2. **Stress-test before finishing**: Test with unusually long titles, missing fields, zero-row tables, and narrow viewports; eliminate every layout shift.
3. **Motion with purpose**: Keep animations fast (`150–200ms`), subtle, and functional (confirming state change or feedback), never decorative.

### PPT & Slide Decks (Especially Scientific / Technical)
1. **One takeaway per slide**: Put the single conclusion directly in the slide title — never a generic label like "Results" or "Overview".
2. **35–40% minimum whitespace**: Split dense slides into two rather than shrinking font sizes or cramming boxes.
3. **Flat, clean data visuals**: Remove heavy drop shadows, multi-layer card borders, and 3D effects. Match chart colors to the deck's neutral palette + single accent color to highlight the key series.

---

## 6. Agent Execution Workflow (For Codex / Gemini)

Never ship a first draft. Follow this 4-step loop:
1. **Map & Constrain**: List all screens/slides and states first; lock down tokens in `DESIGN.md` before writing layout code.
2. **Diverge (3–5+ drafts)**: For each key screen or master slide, generate 3–5 distinct layout options (or 10+ for flagship views) referencing strong real-world benchmarks.
3. **Select & Merge**: Pick one clean structural base, pull in the strongest elements from other options, and discard the rest.
4. **Two Subtraction Passes**:
   - **Pass 1 (Cut)**: Delete half the text, all eyebrow labels, decorative dividers, redundant boxes, and visual noise.
   - **Pass 2 (Align)**: Audit spacing scale, alignment, text contrast hierarchy, icon consistency, and edge-case states.

### Ready-to-Use Follow-Up Prompt (Paste After Draft 1)
> Review the current layout against `DESIGN.md`. Do a subtraction-only pass: remove at least 40% of the text, delete all eyebrow labels, redundant section headers, decorative dividers, bold overuse, and generic accent gradients. Enforce the 3-size type scale, color-based hierarchy, 4/8px spacing grid, and real data/edge states. Do not add new widgets.
