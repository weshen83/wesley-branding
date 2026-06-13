# Direction A — Swiss Modernist: Design Constitution

**Design Philosophy:** International Typographic Style applied to a FinTech association. Not "corporate Swiss" — the real movement that shaped modern graphic design. Asymmetric grid. Typography as the primary visual element. Photography, not illustration. Every element must justify its existence through function, not decoration. Clarity is the highest form of beauty. The information IS the design.

**Core Belief:** If the grid is right, nothing else matters. The content structures the page — the designer's job is to reveal that structure, not impose one.

---

## MUST Rules

1. **Asymmetric layouts only.** No centered text blocks. No symmetrical grids. If it looks balanced, it's wrong. The grid creates tension — wide column + narrow column, large type + small type, full-bleed image + contained text.

2. **Typography drives all hierarchy.** Size, weight, and spatial position — never color, never decoration. One typeface family for everything. Helvetica or a direct descendant (Neue Haas Grotesk, Unica, Aktiv Grotesk). Multiple weights from Light to Black.

3. **Photography only — no illustration, no icon sets, no generative patterns.** Black and white architectural/geometric photography. Images must feel structural, not emotional. No people photography. No stock photos of handshakes or offices.

## MUST NOT Rules

1. **No centered text.** No centered headlines, no centered CTAs, no centered section titles. Everything aligns to the grid.

2. **No drop shadows, no gradients, no glow effects, no blur.** The design works in pure flat color. Depth comes from spatial arrangement, not visual effects.

3. **No border-radius > 2px.** Sharp corners everywhere. This is precision, not comfort.

4. **No filled buttons as primary.** Primary actions are text with an underline or arrow. If a filled element appears, it's for the single most important action on the page — and it appears once.

---

## Typography Logic

**Primary typeface:** Neue Haas Grotesk (via Google Fonts: Inter as the closest available alternative — Inter Display for headlines, Inter for body)

**Weight scale:** Light (300), Regular (400), Medium (500), SemiBold (600), Bold (700), Black (900)

**Size scale (desktop):**
- Hero headline: 80px / Black / -0.03em / 1.0 line-height
- Section title: 48px / Bold / -0.02em / 1.1
- Body: 16px / Regular / 0 / 1.6
- Label: 11px / Medium / +0.08em / uppercase
- Nav: 13px / Medium / +0.02em

**One typeface. That's it.** No serif. No monospace. No display font for special moments. The variation comes from weight, size, and position on the grid.

## 5 Font Pairings (within the Modernist constraint)

Since we use ONE typeface, the "pairings" are about weight combinations and spacing:

1. **Classic Swiss** — Inter Display Bold (headlines) + Inter Regular (body). Tight letter-spacing. Classic.
2. **Light Architecture** — Inter Light (headlines, large size) + Inter Regular (body). Airy, structural.
3. **Bold Journal** — Inter Black (headlines, tight) + Inter Medium (body). Authoritative, dense.
4. **Technical Report** — Inter SemiBold (headlines, wider tracking) + Inter Regular (body, 1.7 line-height). Information-dense.
5. **Poster Mode** — Inter Black (headlines, massive, -0.05em) + Inter Light (body). Maximum contrast.

---

## Color Logic

Black, white, and ONE accent color. That's the palette. No secondary palette. No "surface" variations. No tint scale.

**Why:** Swiss Modernism doesn't use color for decoration. One accent is enough to direct attention.

### 5 Pre-Defined Palettes

| Palette | Background | Text | Accent |
|---|---|---|---|
| **1. Zurich Black** | #fafaf8 | #111111 | #e63946 (signal red) |
| **2. Basel Blue** | #f7f8fa | #0f172a | #2563eb (precision blue) |
| **3. Bern Stone** | #f5f4f0 | #1c1916 | #b85c38 (warm copper) |
| **4. Geneva Green** | #f8faf8 | #111c16 | #2d6a4f (alpine green) |
| **5. Lugano Graphite** | #f6f6f4 | #1a1a1a | #6366f1 (electric indigo) |

**Custom color mode:** User can pick any color for the accent slot. Background stays near-white. Text stays near-black. These are non-negotiable — Swiss Modernism requires light backgrounds and dark text.

---

## Layout Logic

### Grid System
- 4-column asymmetric: 2fr / 1fr / 1fr / 2fr
- 12px baseline grid
- Sections separated by 120px of whitespace
- No horizontal rules, no section dividers — space IS the divider

### Section Layouts (MUST differ from other directions)

| Section | Layout |
|---|---|
| **Nav** | Logo left, nav items right. 1px bottom border. No background blur — flat white. Sticky but disappears on scroll down, reappears on scroll up. |
| **Hero** | Headline spans columns 1-3 (left-aligned). Subheadline in column 1 only. CTA in column 1. Large B&W architectural photo bleeds into column 4, extending beyond the grid to the right edge. |
| **Value Props** | 4 sections stacked vertically, not in a grid. Each is a horizontal row: number (column 1) + heading (column 2) + body (columns 3-4). Like a structured list, not cards. |
| **Ecosystem/Members** | Large numbers with labels. No cards. A data table aesthetic: member categories in rows, numbers in columns. Clean typographic layout. |
| **Events** | Timeline-style. Date on left, event details on right. Alternating alignment? No — asymmetric means consistently left-aligned. Vertical list. No cards. |
| **Articles** | Full-bleed image (B&W architectural/abstract) with headline overlaid in white. 3 articles stacked. Each is image + headline + date. No containers. |
| **Testimonials** | Large pull-quote style. Quote in columns 1-3, attribution in column 4. Generous. No cards. No quotation mark icons — the typography is the quote. |
| **CTA** | Simple. Headline in columns 1-2 + text link in column 3. No banner. No color block. Just typography on the grid. |
| **Footer** | Grid of links in columns 1-3, logo + copyright in column 4. Minimal. No background color change — same as page background. 1px top border. |

### Key Layout Anti-Patterns for This Direction
- No cards with borders and padding
- No grid of equal-sized boxes
- No centered section headers
- No alternating left/right layouts
- No full-width colored bands

---

## Component DNA

### Buttons

**Primary action:** Text + thin underline. On hover, underline thickens. Example: `Become a Member →`
**Secondary action:** Text + arrow. No underline. On hover, arrow moves right. Example: `Explore the Ecosystem →`
**CTA button (once per page):** White text on black background. Sharp corners (0px radius). Padding: 16px horizontal, 12px vertical. Text: 13px Medium, uppercase, +0.06em tracking.

### Cards

There are no cards in this direction. Content sits directly on the grid. If information needs grouping, use spatial proximity and typographic hierarchy — not containers.

### Navigation

- Flat. No backdrop-blur. No shadow. White background (#fafaf8).
- 1px bottom border in #e0e0dc.
- Logo: SVG mark + "Swiss FinTech Association" in Inter Medium 14px.
- Nav items: Inter Medium 13px, +0.02em tracking. Color: #666. Hover: #111.
- CTA in nav: Text only. No button treatment. "Join →"
- Hides on scroll down, shows on scroll up. This is functional — more reading space.

### Icons

NO decorative icons. Typographic symbols only:
- Arrows: → ← ↑ ↓ (HTML entities or simple SVG paths)
- Plus/Minus: + −
- Menu: ☰ (or 3-line SVG)
- Close: ×

All symbols are text-sized and match the font weight of surrounding text. No icon fonts. No SVG icon libraries.

---

## 5 Logo Concepts (Direction A — Swiss Modernist)

Each logo is an SVG rendered inline in the navbar. All share the Modernist DNA: geometric, typographic, minimal, sharp corners.

1. **Grid Mark + Wordmark** — A 3×3 dot grid (Swiss grid in miniature) next to "Swiss FinTech Association" in Inter Bold. The dots are #111 at 3px each with 8px spacing. Precision in miniature.

2. **Cross Geometry** — The Swiss cross abstracted into geometric form — four rectangles meeting at a center point, but with a 2px gap between them (not touching). Wordmark in Inter Light — maximum contrast between mark weight and text weight.

3. **Monogram SFTA** — "SFTA" in Inter Black, tightly tracked (-0.04em). The letters touch slightly. No mark. Just the letters as architecture. This is a typographic logo.

4. **Circle + Cross** — A 2px stroke circle containing a simplified Swiss cross (also 2px stroke). Geometric, precise, mathematical. Wordmark in Inter Medium to the right.

5. **Pure Wordmark** — "Swiss FinTech Association" on two lines, left-aligned, in Inter Bold (line 1) and Inter Light (line 2). No mark. No symbol. Typography is the logo. The ultimate Modernist statement.

---

## 2 Component Modes

### Mode A — Classic Modernist
- All rules above apply at full strength
- No borders anywhere except nav bottom
- Content directly on the grid
- Buttons are text-only
- Photography is B&W architectural
- Maximum whitespace

### Mode B — Constructivist Edge
- 1px borders allowed on key elements (like Constructivist posters)
- Slightly tighter spacing (100px between sections instead of 120px)
- One additional accent use allowed: a 2px accent rule under the active nav item
- Photography can use duotone (B&W with accent color overlay at 15% opacity)
- Headlines can use Black weight at larger sizes
- Still no cards. Still no shadows. Still no rounded corners. These are non-negotiable.

---

## Animation Logic

- No animation by default. Content appears instantly.
- The only allowed animation: a subtle fade-up on scroll (opacity 0→1, translateY 16px→0, 400ms, no easing curve — linear). This is subtle enough to feel like content naturally appearing, not an "effect."
- `prefers-reduced-motion`: ALL animation disabled. Content appears instantly.

---

## Visual References

1. Josef Müller-Brockmann — "Der Film" poster (grid, alignment, color restraint)
2. Zürich Tonhalle — concert program posters (typographic hierarchy, single accent)
3. Norm (Zurich design studio) — print work for museums and galleries
4. Helvetica (2007 documentary) — title sequence and poster
5. Swiss Federal Railways (SBB) — timetable design, signage system
6. Armin Hofmann — poster work (B&W photography, typographic contrast)
7. Emil Ruder — typography experiments (weight, scale, spatial tension)
8. Lars Müller Publishers — book design (grid, photography, minimal color)
9. Vitra Design Museum — early identity and signage (before the current colorful era)

---

## Pre-Build Checklist

Before writing any HTML for Direction A:

- [ ] Constitution written and reviewed (this document)
- [ ] 5 logo SVGs designed
- [ ] Core icon set defined (arrows and symbols as SVG paths)
- [ ] 5 color palettes specified (with custom color support)
- [ ] 5 font "pairings" (weight combinations) specified
- [ ] Section layouts defined for all 9 sections
- [ ] 2 component modes defined (A: Classic, B: Constructivist)
- [ ] Divergence guardrails noted (what makes this different from B/C/D/E)

---

*This constitution is binding. Any deviation during the build must be justified against the design philosophy. If the justification is weak, revert to the constitution.*
