# Brand implementation notes

How the printed identity in *Manual de identidad — May & May Law Firm* is
carried into this website, and where to change it.

## Colour

The manual specifies four colours. All four are used, and nothing outside
this family appears anywhere on the site.

| Manual | Hex | Token | Where it appears |
|---|---|---|---|
| Burgundy | `#702732` | `--c-burgundy-700` | Hero and masthead grounds, headings, primary buttons, the wordmark |
| Crimson | `#A3222F` | `--c-crimson-500` | The logo ampersand, "LAW FIRM", accent buttons, rules, eyebrow labels |
| Stone | `#EFEBE6` | `--c-stone-200` | Alternating section grounds, payment callout, credential pills |
| Cream | `#FCF7F2` | `--c-cream` | The page ground, and reversed-out text on burgundy |

Interfaces need a few values a print palette does not: a hover shade, a
hairline, a body-copy grey. Every one of those in `assets/css/brand.css` is a
tint or shade of the four above, and each is commented as such.

Two **role tokens** sit on top of the palette:

- `--c-accent-text` — accent *text* (eyebrow labels, numerals, small marks)
- `--c-link` — inline links

Dark sections re-point just those two to the light crimson tint
`--c-crimson-200`, which is why the accent *fills* stay true crimson on a
burgundy ground while the accent *text* stays readable. Change them in the
one block in `site.css` marked "Dark grounds re-point the muted/accent
tokens".

All text on the site clears WCAG AA contrast (4.5:1 for body, 3:1 for large
headings) on every ground it appears on, in both languages.

**The one deliberate exception to the palette** is the WhatsApp bubble, which
uses WhatsApp's own `#25D366`. A third-party affordance is recognised by its
platform colour, and losing that recognition costs more than the consistency
gains; the manual's palette rule is about the firm's own mark, which the
bubble does not carry. Its text is the brand's dark ink, which also keeps it
at 8:1.

## Typography

The manual names Garet, Slate Pro and Californian FB. None is licensed for
web delivery, so each is substituted with its closest open equivalent:

| Manual | Substitute | Token | Role |
|---|---|---|---|
| Garet regular | **Jost** | `--font-display` | Headings, the wordmark, letterspaced caps |
| Slate Pro | **Source Sans 3** | `--font-sans` | Body copy and interface |
| Californian FB | **Sorts Mill Goudy** | `--font-serif` | The tagline and editorial accents |

Sorts Mill Goudy is drawn from Goudy's Californian, so it is a close relative
rather than a lookalike. The fonts are self-hosted in `assets/fonts/` — no
third-party font CDN, so nothing about a visitor is disclosed to another
company and the pages still set correctly if an outside host is unreachable.

**If the firm licenses Garet, Slate Pro or Californian FB for web use:** drop
the `.woff2` files into `assets/fonts/`, add matching `@font-face` rules to
`assets/fonts/fonts.css`, and put the real family names first in the three
stacks in `brand.css`. Nothing else has to change.

## Logo

The site uses the firm's own logo files, exactly as supplied. Every asset
below is a crop, background knockout or resize of those files — nothing is
redrawn or recolored.

| File | Source | Use |
|---|---|---|
| `logo-lockup.png` | Primary isologotipo | Site header, on light grounds |
| `og-card.png` | Primary isologotipo on white, 1200×630 | Link previews (og:image) and the structured data |
| `favicon-512.png`, `favicon-192.png`, `apple-touch-icon.png` | The mark, cropped from the primary lockup | Browser tab and home-screen icons |
| `logo-mark-reverse.png` | Reverse isotipo (cream square, crimson M) | Site footer, on burgundy |
| `social-avatar-crimson.webp`, `social-avatar-burgundy.webp` | Supplied as-is | Social profile avatars; not used on the pages |
| `mark-watermark.svg` | The mark's geometry, traced, at 3% opacity | The hero and masthead watermark, per the business card in the manual |
| `badge-aila-2026.webp` | Supplied as-is | AILA 2026 membership badge, home page. The year is part of the mark: replace or remove it when 2026 membership lapses |
| `badge-mdtla.webp` | Supplied as-is | Miami-Dade Trial Lawyers Association, home page |
| `photo-doral.webp` | Supplied photograph | Contact page, above the offices |
| `photo-uscis-miami.webp` | Supplied photograph | Firm page, under "Where we appear" |
| `photo-workforce.webp` | Supplied photograph | Immigration page, under the practice grid |

One gap in the supplied set: the reverse **lockup** (white wordmark for dark
grounds) was exported on a white canvas, so its white type cannot be
recovered from the file. The footer therefore pairs the reverse isotipo with
the firm name set live in the brand faces. If you can export that variant on
a transparent or dark canvas, drop it in and the footer can carry the full
official lockup too.

The manual's four prohibitions are observed throughout: the mark is never
recolored outside the palette, never given a shadow or effect, never
rotated, and never placed over a busy image.

## Imagery

Photographs are shown through the `.photo-frame` component, which desaturates
them and washes them with the brand burgundy — the manual's "muted,
monochromatic tones complemented by the palette." Association badges are never
filtered or recolored; they appear exactly as issued.

### Original guidance

The manual asks for photography that connotes experience, commitment,
seriousness and humanity, in muted monochrome tones with palette accents.

This build ships **no photographs of people**. The two illustrations —
`doc-petition.svg` (a federal habeas corpus petition) and `doc-casefile.svg`
(a labour certification case file) — are document artwork drawn in the brand
palette. They carry no agency seal, form number or filled-in personal data,
so they read as illustration rather than as a reproduction of a real record.

If the firm later adds photography, follow the manual: muted monochrome,
palette accents, and only images the firm holds the rights to.
