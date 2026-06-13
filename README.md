# portfolio
# DESIGN SYSTEM PROMPT — PinkfongCompany Deck (16:9)

## Output Format
- Aspect ratio: 16:9 ONLY (10" x 5.625")
- All content must stay strictly within slide bounds — no element may extend past the
  slide edge or be cut off. Verify every text box and shape fits before finalizing.

## Background — Soft Spray Gradient on Light Gray
- Background base color is light gray `#F6F6F6` (NOT pure white).
- Blend a soft, diffused spray-gradient wash from this gray base: a faint pink tint
  (`~#FAE6F0`) blooming from the bottom-left corner, with a subtle cool blue undertone
  (`~#E4ECF6`) layered beneath it, both dissolving back into the `#F6F6F6` gray toward
  the top-right — like a soft airbrush effect, not a hard linear gradient.
- Apply this as a full-bleed background image on every slide.

## Color Palette — Pink as ACCENT ONLY
- Derived from The Pinkfong Company brand (Navy `0D104D`, Pink `F279C4`), rebalanced
  so pink reads as a single accent moment, not a dominant color.
- **Navy** (`0D104D`): primary text color for titles, headers, large stat numbers,
  and the dominant chart color — carries 60-70% of the visual weight.
- **Pink** (`F279C4`): accent only — numbered badges (1, 2, 3...) and ONE highlighted
  data point/bar in any chart. Do not use pink for section labels, card headers,
  borders, or large fills.
- **Ink** (`222222`) for body text, **Muted gray** (`6A6A6A`) for secondary labels and
  captions.
- Content cards use **pure white** (`#FFFFFF`) fill — this creates clean contrast
  against the gray-pink gradient background, similar to a card floating on a tinted
  canvas.
- Supporting chart/data colors: navy, pink (one accent only), indigo (`5C6AC4`), and
  light blue-gray (`A9B4D6`) for a cohesive cool-toned secondary palette.

## Typography — STRICT
- Font family: **Pretendard ONLY** (Black, ExtraBold, Bold, Medium, Regular, Light, ExtraLight)
- Weight hierarchy for readability and contrast (modest display weights — let layout,
  color, and whitespace carry hierarchy rather than oversized type):
  - Main slide title (hero) → Pretendard Black, navy
  - Card/section headers (e.g. "AWARDS & ACTIVITIES", "활동 카테고리 분포") →
    Pretendard ExtraBold, navy
  - Item titles / sub-labels → Pretendard Bold, navy
  - Body text, descriptions → Pretendard Regular or Medium, ink/muted
  - Captions, footnotes, photo captions → Pretendard Light, muted gray
- No generic decorative subtitle line under the title — every text element must carry
  real information.

## Branding — Logo
- Use **The Pinkfong Company** logo (pink wordmark, transparent background)
- Logo placement: small, top-left corner, consistent across all slides (~24px margin)
- Logo size: compact — frees vertical space for title and content above the midline

## Layout Consistency — Page Template Grid
Every slide follows a fixed positional grid:
- **Chapter/Section label** (e.g. "APPLICANT PORTFOLIO"): fixed top-left, small
  uppercase tracked label, Pretendard Bold, MUTED gray
- **Title**: fixed primary position directly below the chapter label, large scale,
  Pretendard Black, navy
- **Top-right label** (persistent context tag): fixed top-right corner, small, muted color
- **Page number**: fixed bottom-right corner
- Reuse these exact anchor points across all slides for a unified system.

## Content Density & Whitespace
- No empty lower-thirds, but maintain generous breathing room around each content
  block — professional margins (≥0.4" from slide edges, ≥0.15" gaps between elements).
- Fill remaining space with supporting infographic elements: numbered strength rows
  with pink-accent icon badges, certification/keyword chips (white fill, thin gray
  border), tool icon rows, stat callout cards (large navy number + label), horizontal
  bar-chart breakdowns (navy/indigo/blue-gray bars with ONE pink accent bar), bulleted
  highlight lists, and a profile photo with a thin neutral ring (not pink).
- Supporting elements use smaller type and lighter weights so they read as texture,
  not competing hierarchy.

## Components
- Rounded info cards: pure white fill, no border, subtle soft drop shadow (low
  opacity, navy-tinted) for gentle elevation against the tinted background
- Pill-shaped chips for certifications/keywords (white fill, thin gray outline)
- Numbered circular badges: pink fill, white number — the primary brand-accent moment
- Horizontal progress-style bars for category breakdowns: navy as dominant, one pink
  accent bar, indigo/blue-gray for remaining series
- Circular profile photo with thin neutral gray ring border
