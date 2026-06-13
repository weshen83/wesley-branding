# Direction A — Logo Specification

**Design Direction:** Swiss Modernist (International Typographic Style)
**Typeface:** Inter (fallback for Neue Haas Grotesk)
**All logos:** Single color (currentColor), B&W photography compatible, sharp corners only

---

## Logo 1: Grid Mark + Wordmark

**File:** `logo-1-grid-mark.svg`
**Primary use:** Primary logo — nav bar, website header, print materials
**Concept:** 3×3 square grid (5px squares, 4px gaps) as a miniature of the design grid system. Precision, structure, data — the fundamentals of FinTech rendered as pure geometry.

**Minimum size:** 120px wide. Never smaller.
**Clear space:** Equal to 1 grid square (5px scaled) on all sides.
**Wordmark weight:** Inter SemiBold (600), 12px, tracking +0.01em
**Grid mark:** 9 solid squares, no strokes, no rounding

**Do:**
- Use on white/near-white backgrounds
- Use as favicon (cropped to grid mark only)
- Use on dark backgrounds in reversed white

**Don't:**
- Rotate the grid
- Recolor individual squares
- Add gaps between squares beyond spec
- Place on busy photographic backgrounds without clearspace

---

## Logo 2: Cross Geometry

**File:** `logo-2-cross-geometry.svg`
**Primary use:** Swiss identity contexts — international materials, print where origin matters
**Concept:** Deconstructed Swiss cross — four arms with 3px intentional gap. Modular, architectural, suggests "connection points" (FinTech network) + Swiss identity.

**Minimum size:** 100px wide
**Wordmark weight:** Inter Medium (500), 12px

**Do:**
- Use where Swiss origin needs emphasis
- Pair with architectural B&W photography

**Don't:**
- Close the gap between arms (destroys the concept)
- Use at favicon size (gap closes visually)
- Use as sole logo without the wordmark

---

## Logo 3: Monogram SFTA

**File:** `logo-3-monogram-sfta.svg`
**Primary use:** Event badges, app icons, contexts where space is limited
**Concept:** SFTA as architectural letterforms. Each letter individually positioned (not auto-kerned) for precise spacing.

**Minimum size:** 80px wide
**Wordmark weight:** Inter Medium (500), 10px, uppercase tracking

**Do:**
- Use where the acronym has recognition
- Use on event materials, badges, app icons

**Don't:**
- Use as primary logo until SFTA has brand recognition
- Adjust letter spacing (manually positioned)

---

## Logo 4: Wordmark — Stacked

**File:** `logo-4-wordmark-stacked.svg`
**Primary use:** Square formats, social media avatars, vertical signage
**Concept:** The purest Modernist statement — typography as logo. Bold/light weight contrast.

**Minimum size:** 140px wide
**Line 1:** Inter Bold (700), 15px, "Swiss FinTech", tracking -0.01em
**Line 2:** Inter Regular (400), 12px, "Association", tracking +0.02em

---

## Logo 5: Wordmark — Horizontal

**File:** `logo-5-wordmark-horizontal.svg`
**Primary use:** Narrow contexts — mobile nav, email signatures, footer
**Concept:** Clean single-line wordmark. No mark, no symbol. Typography alone.

**Minimum size:** 160px wide
**Weight:** Inter SemiBold (600), 13px, tracking -0.01em

---

## Logo Usage Matrix

| Context | Primary | Secondary | Never |
|---|---|---|---|
| Website nav (desktop) | Logo 1 | Logo 5 | Logo 3 |
| Website nav (mobile) | Logo 5 | Logo 1 (mark only) | Logo 2 |
| Favicon | Logo 1 (mark only, 16×16) | — | All others |
| Social avatar | Logo 1 (mark, centered) | Logo 4 | Logo 2 |
| Print letterhead | Logo 1 | Logo 5 | Logo 3 |
| Event badge | Logo 3 (monogram large) | Logo 1 | Logo 2 |
| Presentation deck | Logo 1 | Logo 5 | Logo 2 |
| Email signature | Logo 5 | Logo 1 | Logo 3 |
| Footer | Logo 4 (stacked) | Logo 5 | — |
| Swiss identity contexts | Logo 2 | Logo 1 | — |

---

## Icon System

**Location:** `_icons/`
**Philosophy:** Geometric symbols only. 16×16 grid. 1.5px stroke or solid fill. Sharp corners (0px radius). No illustration, no metaphor, no decoration.

| # | Icon | File | Use |
|---|---|---|---|
| 1 | Grid | `icon-grid.svg` | Menu, navigation, "all items" |
| 2 | Arrow Right | `icon-arrow-right.svg` | Next, forward, "read more" |
| 3 | Arrow Left | `icon-arrow-left.svg` | Back, previous |
| 4 | Arrow Diagonal | `icon-arrow-diagonal.svg` | External link, "open in new tab" |
| 5 | Plus | `icon-plus.svg` | Add, join, expand, "become a member" |
| 6 | Minus | `icon-minus.svg` | Remove, collapse, "less" |
| 7 | Square | `icon-square.svg` | Container, data tile, checkbox |
| 8 | Hash | `icon-hash.svg` | Filter, data, ecosystem categories |
| 9 | Circle | `icon-circle.svg` | Status indicator, "online" |
| 10 | Swiss Cross | `icon-cross-swiss.svg` | Location badge, Swiss identity |

All icons use `currentColor` — they inherit text color from context. No hardcoded fills.
