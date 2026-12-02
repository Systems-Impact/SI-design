# Systems Impact design system

> Source: Drive, Communication > Brand & UI > brand-kit > 07-design-system
> (`DESIGN-SYSTEM.md`, `tokens.json`, `tokens.css`, 27 Nov 2026). The brand kit
> holds the fonts, logos, Office templates and per-component notes.

Consulting and engineering firm: strategy, data and AI, custom systems. The identity is near-black and white with **one violet accent**, a serif display face against a quiet sans, and a hexagon motif that comes from the six layers of the Systems Impact Model. It must read as an established firm, never as a startup.

## Content fundamentals

- Write in the reader's language (the site is English and French). Address the client as "you"; Systems Impact is "we".
- **Sentence case** for every title, label and button: "Four ways to work together", "Quatre façons de travailler ensemble". Labels are uppercased by style only (`eyebrow`).
- **Never use em dashes.** Use a colon or a new sentence.
- Short, plain sentences. Lead with the result. Example from the site: "We start from your strategy and your teams, then build robust systems, with AI where it is useful."
- **No invented facts.** No figure, client, testimonial or certification that is not true. The figures in use: 20+ years in transformation and complex projects, 11+ years in data and AI, 20+ groups and institutions in the founders' track record, 6 layers.
- Never say the firm is small. Never mention products from other ventures (Sapian, HelloDesk, EMBRACE:AI).
- No emoji, no decorative icons.
- Offer names stay as they are in both languages: Sparring, Clarity, Transformation; Training is "Formation" in French.

## Visual foundations

### Colour

| Brand token | Hex | Role |
|---|---|---|
| `ink` | `#0b0b0e` | Headings, body, dark sections |
| `ink-2` | `#2a2a33` | Secondary dark |
| `text-2` | `#4a4a57` | Leads and secondary text |
| `muted` | `#6b6b78` | Eyebrows and tags only |
| `line` | `#e3e3e7` | Hairlines |
| `paper` | `#ffffff` | Page background |
| `paper-2` | `#f4f4f6` | Alternate sections |
| `accent` | `#6b3df5` | The only hue |
| `accent-d` | `#5a2ee0` | Small violet text, primary button hover |
| `accent-l` | `#a891ff` | The accent on `ink` |
| `accent-tint` | `#efeafe` | Halo, divider slide, callout box |
| `on-dark` | `#c9c9ce` | Body text on `ink` |
| `line-dark` | `#ffffff29` | Hairlines on `ink` |

- Pages sit on `paper`, alternating with `paper-2` sections; one or two `ink` sections per page (dark card, CTA band, footer).
- Text: `ink` for headings and body, `text-2` for leads and secondary text, `muted` for eyebrows and tags only.
- `accent` is the only hue. It **marks** (eyebrow hexagons, arrows, the focus ring, hover states) and **fills** only the primary button and one shape per hero. Never two violet fills competing on one screen.
- On `ink` the accent becomes `accent-l` (`accent` is 3.4:1 there). Body text on ink is `on-dark`, hairlines `line-dark`.
- `accent-d` for small violet text and the primary button hover.
- `accent-tint` for a halo, a divider slide or a callout box; never as a page background.
- Focus ring: 2px solid `accent`, 3px offset.

### Type

- **Fraunces** (`display`) 700 for `h1`, `h2`, figures and quotes; 600 for the wordmark weight. Tight tracking (-0.025em), tight leading.
- **Public Sans** (`sans`) for everything people read: `body` 16px / 1.65, `lead` 20px, `h3` 19px 600.
- `eyebrow`: 11.5px, 600, 0.14em tracking, uppercase, `muted`, led by a 12px `accent` hexagon.
- Both faces are on Google Fonts (and in Google Docs and Slides). For Word and PowerPoint, install the static files from the brand kit.

| Style | Face | Size / leading | Weight | Tracking |
|---|---|---|---|---|
| `h1` | Fraunces | 72px / 0.99 | 700 | -0.025em |
| `h2` | Fraunces | 52px / 1.04 | 700 | -0.025em |
| `figure` | Fraunces | 60px / 1 | 700 | -0.03em |
| `quote` | Fraunces | 30px / 1.25 | 600 | |
| `h3` | Public Sans | 19px / 1.3 | 600 | -0.01em |
| `lead` | Public Sans | 20px / 1.5 | 400 | |
| `body` | Public Sans | 16px / 1.65 | 400 | |
| `small` | Public Sans | 15px / 1.6 | 400 | |
| `button` | Public Sans | 14.4px / 1.2 | 600 | |
| `eyebrow` | Public Sans | 11.5px / 1.2 | 600 | 0.14em |

### Layout

- Container `wrap` 1180px with a `space-3` gutter. Sections `section` 84px top and bottom. Section heads left-aligned, max 780px, `space-6` above the content.
- Homepage hero centred, every other heading left-aligned.
- Grids of 2, 3 or 4 cards with a `space-2` gap; they stack to one column under 720px.
- Spacing: `space-1` 8px, `space-2` 16px, `space-3` 24px, `space-4` 28px, `space-6` 48px. Radii: `radius-sm` 4px, `radius-card` 20px, `radius-pill` 999px.

### Shapes and depth

- **Hexagons are the motif** (flat top: `polygon(25% 0, 75% 0, 100% 50%, 75% 100%, 25% 100%, 0 50%)`): photo frames, portraits, the eyebrow marker, number badges, the diagram hub. Never circles or capsules for photos.
- Cards: 1px `line` border, `radius-card` on the **top corners only**, no shadow at rest; on hover the border turns `accent` with a soft violet shadow.
- Buttons are pills (`radius-pill`) with an arrow that slides 4px on hover.
- Steps are a **pipeline**: a 1px ink line through hollow dots, numbered only when the order is real.
- A soft violet glow behind heroes. No gradients elsewhere, no grid or checkerboard grounds, no coloured stripe on a card edge, no underline below a title.

### Imagery

- Public-domain photos only (technology, logistics, the city, people at work), always inside hexagons, under a light violet veil.
- Client logos come from the client's own files, in a hairline grid, greyscale until hover. Never redraw a client logo.

## The logo

- The mark is six stacked hexagonal plates seen in perspective, the six layers of the model: the top plate is `accent` (`accent-l` on ink), the five below fade out.
- The wordmark is drawn, not typed: Fraunces 650 with 60° cuts on the terminals and a shortened capital I under an accent hexagon. Never retype it in a font, never stretch it, never recolour it.
- Use the files in **Logos**: horizontal on light or dark, vertical, mark alone, wordmark alone. Keep clear space of at least half the mark's height around it. The mark alone stands in for the logo under 24px.
- This package ships the horizontal logo and the mark for light and dark grounds, and the favicon, in `src/assets/` (exported as `@systems-impact/ui/assets/*`).

## Office and Google documents

- **Templates** holds PDF previews of the PowerPoint and Word templates. The `.pptx` and `.docx` files are kept in the team's brand kit.
- Slides: 16:9 wide. Cover and closing on `ink`, section dividers on `accent-tint`, content on `paper` or `paper-2`. Eyebrow at the top left, title in Fraunces 32pt one line, body in Public Sans 14 to 16pt, footer "Systems Impact · Confidentiel" with the mark and the page number.
- Documents: A4, Fraunces headings, Public Sans 10.5pt body in `text-2`, the logo in the header, "Systems Impact · systems-impact.com" and the page number in the footer.

## In code (`src/tokens.css`)

shadcn already owns the names `accent` (a hover background) and `muted` (a background), so two brand tokens take other names in code:

| Brand name | CSS variable | Tailwind |
|---|---|---|
| `accent` | `--brand` | `bg-brand`, `text-brand` |
| `accent-d` | `--brand-d` | `text-brand-d` |
| `accent-l` | `--brand-l` | `text-brand-l` |
| `accent-tint` | `--brand-tint` | `bg-brand-tint` |
| `muted` | `--subtle` | `text-subtle` |
| the rest | same name | `bg-paper-2`, `text-text-2`, `text-on-dark`, `border-line-dark` |

- shadcn mapping: `primary` is the violet (the primary button, switches), `secondary`, `muted` and `accent` are `paper-2`, `ring` is the violet, `muted-foreground` is `muted`.
- Fonts: `--font-sans` is Public Sans, `--font-serif`, `--font-heading` and `--font-display` are Fraunces. The app loads the faces: a Next app sets `--font-public-sans` and `--font-fraunces` with `next/font`; a Vite app self-hosts families named "Public Sans" and "Fraunces". `--font-mono` is a system monospace stack, for code only: no label is set in mono any more.
- Classes: `.eyebrow` (with its hexagon), `.lead`, `.emph` (a heading word in `accent-d`), `.hex` (clips to the hexagon; also `var(--hex)`), `.card-si` (the brand card with its hover).
- Colours used in code beyond the brand table: white `#ffffff` as text on the violet button; `destructive` `#b42318` for errors only; chart greys `#8f8f90` and `#c4c4c5` (the logo's plates); the card hover shadow, the violet at 35%. A badge fills `ink`, not violet, so the primary button stays the only violet fill.
- Deprecated v0.1 names still resolve, to be removed in v0.3: `paper-warm` → `paper-2`, `clay` → `brand`, `clay-dark` → `brand-d`, `forest` → `brand-d`, `forest-2` → `brand`, `glow` → `brand-tint`, `line-2` (kept as a stronger input hairline).
