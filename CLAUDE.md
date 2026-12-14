# Aethan House — working notes for Claude

A single reference file so future Claude sessions (in Code or chat) start with the taste decisions already made and can skip re-litigating them. Edit freely as the brand evolves.

---

## ⚠️ Current state: temporary one-pager (Dec 2026)

`main` is deliberately **not** the full ten-page site right now. It is a simplified
single-page site put up for a client meeting while the full build is being finalised.

- **The full ten-page site is on the `full-site` branch** (also on GitHub), at the
  commit that was live before this. Nothing was deleted — only removed from `main`.
- **To restore it:** `git checkout main && git checkout full-site -- . && git commit`
  Then delete `_redirects` and `assets/onepager/`.
- Netlify settings were not touched; it still deploys `main`.
- The one-pager uses the same tokens, palette and type as everything below. The
  Netlify form keeps `name="contact"`, so submissions still land in the same place.
- `_redirects` sends old URLs (`/services`, `/projects`, …) to `/`.
- The header is a full-viewport title card: `AETHAN HOUSE` in Libre Caslon Text
  700, all caps, over `assets/onepager/hero.jpg` with a Cola scrim. The nav is
  `position:fixed` and hidden until an IntersectionObserver reports the header
  has left the viewport — see `#nav` in the page's own `<style>` and the first
  script block.
- `assets/onepager/` also holds two photos re-cropped to remove a generated-image
  sparkle watermark in the lower-right corner. **The originals still have it** —
  `birmingham/after_dining.jpg` and `bathroom/after_vanity.jpg`. Fix before the
  full site goes back up.

Everything below describes the full site and still applies to it.

---

## Brand

- **Name:** Aethan House
- **Tagline:** Designing your home for real-life.
- **Core concept:** *Home Experience Design* — human psychology meets architectural integrity. The named philosophy on the site.
- **Founder:** Britt. First-person voice in About and in anything signed by her. Elsewhere, speak as the product ("you", not "I").
- **Based:** Atlanta, GA. Works across the Southeast.
- **Domain:** aethanhouse.com (Netlify + Let's Encrypt). Repo: `BrittAndrews/aethanhouse` on GitHub. Netlify auto-deploys on push to `main`.

---

## Palette — Farrow & Ball

Final palette after several iterations. These hex values are the source of truth; `assets/ds.css` exposes them as CSS variables.

| Role | F&B name | Hex | Where it shows |
|---|---|---|---|
| Body background | Skimming Stone | `#D3CDBF` | `<body>`, most sections |
| Card / raised surface | James White | `#EDEADC` | Larger bordered card blocks (tier cards, kinds-of-projects, etc.) |
| Secondary surface | Treron | `#7A7E6E` | Retained in tokens; used sparingly |
| All text | Cola | `#4B3D2E` | Body copy, headlines, links at rest |
| Primary CTA fill | Hague Blue | `#263644` | Filled buttons |
| Primary CTA text | James White | `#EDEADC` | Text on filled Hague Blue |
| Secondary CTA outline + text | Hague Blue | `#263644` | 2px outlined buttons — border and text match |
| Hague Blue hover | — | `#324658` | Hover state |
| Hairlines (on light) | Cola @ 18% | `rgba(75,61,46,.18)` | All dividers, card borders |
| Nav sticky backdrop | Skimming Stone @ 92% | `rgba(211,205,191,.92)` | Sticky nav with blur |

### Palette hex NOT to use
These were explored and rejected — don't reintroduce without a reason:
Mouse's Back `#6B6250`, Jitney `#E5D7B3`, Studio Green `#2B3E36`, Dayroom Yellow `#E5D4A4`, Wainscot, Brinjal, Duster, Treron as a card surface at full saturation, any terracotta.

---

## Typography

- **Display serif:** Libre Caslon Text (Google Fonts, weights 400 and 700). No italic cuts loaded.
- **Body sans:** Inter (Google Fonts, weights 400, 500, 600).
- **No italics.** Anywhere. The rule `em, i, cite { font-style: normal }` in `ds.css` enforces this. Don't add `font-style: italic` inline or in new styles.
- **Tracking:** display headlines use `letter-spacing: -0.01em`; uppercase UI labels use `0.08em` to `0.18em`. Body copy sits at normal tracking.
- **Weights:** 400 for display and body, 500 for buttons and small-caps labels, 600 only when needed for a sharper UI label. Avoid 600+ on serif.

### Previous fonts, don't reuse
Cormorant Garamond was the original display face before the rebrand and is no longer loaded.

---

## Component conventions

### Buttons

Both primary and secondary CTAs:
- `border-radius: 4px`
- Vertically centered label — a CSS rule in `ds.css` applies `display: inline-flex; align-items: center; justify-content: center; line-height: 1;` to any `<a>` with `text-transform: uppercase` and `padding`. Don't fight this; just keep the two inline-style properties and the rule handles the rest.
- Uppercase label, `font: 500 14px/1 Inter`, `letter-spacing: .06em`.
- Padding is usually `16px 32px` (standard) or `18px 32px` (form submit).

**Primary** — `background: #263644; color: #EDEADC;`
**Secondary** — `background: transparent; border: 2px solid #263644; color: #263644;` (Hague Blue border + matching text; no fill)

### Tier chips
Small uppercase pill labels inside cards. `background: #263644; color: #EDEADC;` on all three positions. No "Most Common" accent variant — all three are visually equal.

### Form inputs
`border: 2px solid #263644; border-radius: 4px; background: #D3CDBF; color: #4B3D2E; padding: 14px 16px;`
Focus ring: `outline: 2px solid #263644; outline-offset: 3px`.

### Section dividers
`<hr>` tags render at `width: 100%` of the content container (not 60% like the Claude Design export default).
`border: 0; border-top: 1px solid rgba(75,61,46,.18); margin: 0 0 32px;`

### Larger bordered card sections
`background: #EDEADC; border-radius: 4px; border: 1px solid rgba(75,61,46,.18); padding: 28px;`

### Section-opening eyebrows — don't add them
Small uppercase tracked `<p>` labels at the top of every section ("Selected Work", "The Practice", "Pricing") read as a dated interior-design trope. They've been stripped sitewide and should not come back. Use the h2 headline as the opening — it carries the weight on its own.
Small uppercase UI labels INSIDE cards (form labels, scope definition terms, stage tags on project images) are fine — those are functional, not decorative.

---

## Spacing tokens

Current `ds.css` values. Already applied across the site via inline-style literals + attribute-selector overrides in `site.css`.

- `--section-y: 96px` desktop / `56px` mobile
- `--content-max: 1120px`
- `--gutter: 28px` / `20px` mobile
- `--card-padding: 28px` / `22px` mobile
- `--card-gap: 20px` / `14px` mobile

When adding new sections, use `padding: 96px 28px` on desktop and let the `site.css` attribute overrides handle mobile automatically.

---

## Navigation

### Header nav (sticky)
- Logo: `Aethan House` in Libre Caslon Text, 28px, 400 weight, Cola color, no underline. Link to home.
- Links: Work, Services, About, Project Profile, then the filled Hague Blue "Book a Consultation" CTA button.
- Active page: text-decoration underline with `text-underline-offset: 6px`. Sub-pages of Work (`projects.html`, `project-*.html`) all underline "Work".

### Footer
- Background: Hague Blue `#263644` (solid, not the old `var(--surface-deep)`).
- Text: James White `#EDEADC`.
- Wordmark: `Aethan House` in display-m size (32px), same font.
- Links to all top-level pages + copyright line.

---

## Content philosophy

**Every project is custom-scoped.** The site does not display fixed per-room tier pricing like "Tier 2 from $1,800 / room." Pricing shown on the site is limited to:
- $150 Initial Consultation
- $500 Design Direction Session
- $950 Second Look (per day)
- À la carte flat fees (site visits, shopping days, revisions, etc.)

Everything beyond that is quoted after the Design Direction Session, once the rooms are understood.

### Scope depth language
When we need to signal depth of engagement, use these names *as depths within a custom scope*, never as fixed packages:
- **Style Direction** (lightest)
- **Specified Selections** (mid)
- **Design Development** (deepest, for construction work)

"Tier 1 / 2 / 3" is no longer brand language. Don't reintroduce.

### Voice
Direct, confident, warm but not performative. No "simply," no "please," no "we're excited to." First-person when Britt is speaking; second-person ("you") when addressing the client. Short sentences. Specifics over abstractions.

---

## Site structure (10 pages)

- `index.html` — home
- `about.html`
- `contact.html` — email form + sticky consultation card on the right
- `projects.html` — grid of all four projects
- `services.html` — how we work + scope depths + Second Look + à la carte + FAQ
- `project-birmingham.html` — Craftsman kitchen, built
- `project-lanier.html` — Lake house, whole home, in progress
- `project-bath.html` — Lisa & Alex's bath, specified
- `project-nursery.html` — Delaney nursery, specified
- `project-builder.html` — "Project Profile" intake tool (title tag reads "Project Profile", nav still shows "Project Builder" for continuity)

---

## File + asset conventions

- `assets/ds.css` — design system tokens (colors, fonts, spacing, typography scale, button rule, divider rule, em-no-italic rule). Also loads Google Fonts via `@import`.
- `assets/site.css` — mobile layer with attribute-selector overrides on the inline padding literals.
- `assets/project-builder.js` — dynamic state for the Project Profile tool. Has been scrubbed of pricing logic in the receipt and the downloaded text file; both are now pricing-free.
- `assets/dc-mini.js` — the Claude Design mini-template runtime that hydrates `{{ placeholders }}` in `project-builder.html`.
- `assets/projects/<slug>/` — project image folders. Four current projects: `birmingham`, `lanier`, `bathroom`, `delaney`.
- `assets/portrait.jpg` — Britt's portrait.
- `assets/hero-triptych.jpg` — homepage triptych.

### Styling approach
Pages use inline `style="…"` throughout (a legacy of the Claude Design export). Keep going with that for consistency — don't try to migrate to classes.

---

## Deployment

- `git push origin main` triggers Netlify to build and deploy the static files as-is.
- Custom domain is `aethanhouse.com` with Let's Encrypt SSL. If the cert ever shows ERR_CERT_COMMON_NAME_INVALID, go to Netlify → Domain management → HTTPS and re-provision.
- No build step. The repo is plain static HTML.

---

## History of major decisions (short form)

- **Rebrand from `Studio [ Name ]`.** This project was originally a single-page prototype before becoming the multi-page git-connected Aethan House site in September 2026.
- **Palette evolution:** Mouse's Back body → Jitney body → Skimming Stone body (final). Studio Green CTAs → Hague Blue CTAs. Dayroom Yellow accent → removed in favor of single-text-color system.
- **Typography:** Cormorant Garamond + Inter → Libre Caslon Text + Inter.
- **Italics removed sitewide** — they read as a tired interior-design convention.
- **Section eyebrows removed** — same reason.
- **Three tier cards collapsed** into a single three-step flow (Consultation → Direction Session → Custom Project).
- **Project Builder → Project Profile** — the builder's pricing logic was stripped so it functions as a lead-intake tool, not a calculator.
- **Spacing tightened** — ~25 percent off vertical rhythm, max-width 1200 → 1120.

---

## Known gotchas

- The `.git/HEAD.lock` file sometimes gets left behind if a previous session crashed. If `git commit` complains "Unable to create .git/HEAD.lock: File exists", just delete it.
- The in-chat sandbox cannot reach github.com, so `git push` has to run from your local Terminal or git GUI, not from a Claude chat session. Claude Code runs locally and can push directly.
- Attribute-selector overrides in `site.css` match inline-style substrings — if you change the exact padding literals in the HTML, update the matching selectors in `site.css` too or the mobile overrides silently stop working.
- The Project Profile page uses Claude Design's `<sc-for>` / `<sc-if>` / `{{ placeholder }}` templating hydrated by `dc-mini.js` + `project-builder.js`. Edits to that page should preserve the template placeholders the JS is expecting.
