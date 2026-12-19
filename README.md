# Acceleree Tech — Landing Page

A responsive, bilingual (Portuguese / English) landing page for **Acceleree Tech**, an IT consulting and AI-powered software development company. Built as plain static HTML, CSS, and JavaScript — no build step, no framework, no dependencies to install.

---

## Table of contents

- [Highlights](#highlights)
- [Quick start](#quick-start)
- [Project structure](#project-structure)
- [Page sections](#page-sections)
- [Customization](#customization)
  - [Content and translations](#content-and-translations)
  - [Colors and typography](#colors-and-typography)
  - [Logo and QR code](#logo-and-qr-code)
  - [Cookie consent](#cookie-consent)
  - [Contact links](#contact-links)
- [Interaction details](#interaction-details)
- [Accessibility](#accessibility)
- [SEO](#seo)
- [Browser support](#browser-support)
- [Performance notes](#performance-notes)
- [Deployment](#deployment)
- [Troubleshooting](#troubleshooting)
- [Possible next steps](#possible-next-steps)
- [License](#license)

---

## Highlights

- **Ultra-modern dark design** — gradient accents, glassmorphism, ambient blurred orbs, animated geometric hero, scrolling marquee, and subtle grid overlays.
- **Fully responsive** — three layout tiers: desktop, tablet (`<=900px`), and mobile (`<=640px`), with a collapsible mobile menu.
- **Two languages** — instant PT/EN switch that translates every string, placeholder, ARIA label, image `alt`, document title and SEO metadata. EN gets a shareable, crawlable `/?lang=en` URL; the choice is saved in `localStorage`.
- **Cookie consent** — banner plus preference modal with four categories, persisted locally, and reopenable from the footer.
- **Scroll animations** — reveal-on-scroll cards and animated metric counters, gated by `IntersectionObserver`.
- **Scannable QR block** — the supplied logo PNG also contains a QR code; a dedicated section renders it large enough for phone cameras.
- **Direct contact links** — the CTA heading opens WhatsApp (`+55 11 98167-1595`) and an email link points to `acceleree.tech@gmail.com`.
- **SEO-ready** — canonical and social metadata, JSON-LD structured data, visible FAQ, `robots.txt`, `sitemap.xml`, favicons and a 1200×630 share image.
- **Zero tooling** — open a static server and ship.

---

## Quick start

From the project root:

```bash
npx serve .
```

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

Alternative static servers also work (for example `npx serve .`). Opening `index.html` directly via `file://` works for layout, but a local HTTP server is recommended so relative asset paths and storage behave like production.

No install, compile, or environment variables are required.

---

## Project structure

```text
acceleree-lp/
├── index.html            # Semantic markup, SEO metadata, JSON-LD, cookie UI
├── styles.css            # Design system, layout, animations, responsive rules
├── script.js             # Translation dictionary + all client-side behavior
├── robots.txt            # Crawler directives and sitemap pointer
├── sitemap.xml           # Single-URL sitemap for the landing page
└── img/
    ├── horizontal-logo.jpg   # Header/footer brand
    ├── vertical-logo.jpg     # Alternate brand artwork
    ├── favicon.svg           # Browser tab icon
    ├── apple-touch-icon.png  # iOS home-screen icon (180×180)
    └── og-image.png          # Social share preview (1200×630)
```

| File | Responsibility |
| --- | --- |
| `index.html` | Structure, SEO metadata, structured data and translatable content. Portuguese is the default language in the markup. |
| `styles.css` | CSS variables, components, keyframes, media queries, reduced-motion overrides. |
| `script.js` | `translations` object, language switching, menu, counters, reveal effects, cookie consent. |
| `robots.txt` / `sitemap.xml` | Crawl and index hints for the single landing-page URL. |
| `img/horizontal-logo.jpg` | Brand image used in the header and footer. |
| `img/favicon.svg` / `img/apple-touch-icon.png` | Icons for browsers and iOS home screen. |
| `img/og-image.png` | Open Graph / Twitter Card preview image. |

---

## Page sections

| Order | Section | Anchor | Purpose |
| --- | --- | --- | --- |
| 1 | Navigation | `#home` | Sticky glass header, brand logo, anchors, language switch, CTA, mobile toggle. |
| 2 | Hero | `#home` | Headline, value proposition, CTA buttons, animated orb with floating chips. |
| 3 | Marquee | — | Uppercase capability strip: AI, engineering, consulting, cloud, data. |
| 4 | Services | `#services` | Four service cards: AI development, IT consulting, custom software, cloud & data. |
| 5 | About | `#about` | Metrics panel and three differentiators. |
| 6 | Process | `#process` | Four-step delivery approach. |
| 7 | Terceiro Setor | `#terceiro-setor` | Humanitarian actions supported by Acceleree (Ajude Moçambique campaign, Pix key and impact areas). |
| 8 | FAQ | `#faq` | Visible questions and answers that mirror the `FAQPage` structured data. |
| 9 | Contact CTA | `#contact` | Direct WhatsApp and email links. |
| 10 | Footer | — | Brand, copyright, links, "Cookie preferences" button. |
| 11 | Cookie UI | — | Consent banner and preference dialog rendered outside `<main>`. |

---

## Customization

### Content and translations

All visible copy lives in one of two places:

1. Default Portuguese text in `index.html`.
2. The `translations` object at the top of `script.js`, with `pt` and `en` dictionaries.

Use these attributes on any element that needs translation:

| Attribute | Sets | Example |
| --- | --- | --- |
| `data-i18n="key"` | `textContent` | Headings, paragraphs, links, button labels |
| `data-i18n-html="key"` | `innerHTML` | Headings containing `<span class="text-gradient">` |
| `data-i18n-placeholder="key"` | `placeholder` | Contact email input |
| `data-i18n-aria="key"` | `aria-label` | Close dialog button |
| `data-i18n-alt="key"` | `alt` | QR image |

Adding a new string means adding the **same key to both dictionaries**:

```js
"services.s5.title": "Data strategy",
"services.s5.desc": "Turn raw data into decisions."
```

The active language is persisted under the `acceleree-lang` key. Remove that value to reset to Portuguese.

> **Note:** `data-i18n-html` writes raw HTML. Only use it with controlled strings from the translation dictionary, never with user input.

### Colors and typography

Design tokens are defined in `:root` at the top of `styles.css`:

```css
--bg: #070a12;
--surface: rgba(255, 255, 255, 0.035);
--border: rgba(255, 255, 255, 0.08);
--text: #eef1f8;
--muted: #9ba6bd;
--mint: #7cf7d4;
--blue: #5b8cff;
--purple: #c4a7ff;
--grad: linear-gradient(100deg, var(--mint), var(--blue) 55%, var(--purple));
```

Fonts are loaded in the `<head>` of `index.html`:

- **Space Grotesk** for headings, brand, and numeric accents.
- **DM Sans** for body copy.

Change the `font-family` declarations and the `<link>` tags together if you replace them. For privacy-focused or offline deployments, self-host the font files.

### Logo and QR code

`img/logo-ms.png` is used in three different ways:

| Location | Treatment | Current size |
| --- | --- | --- |
| Header brand | `filter: invert(1) hue-rotate(180deg)` | `84px` height (`60px` on mobile) |
| Footer brand | Same filter | `58px` height |
| QR section | **No filter**, white card background | Flexible column up to ~730px desktop; `340px` square crop on mobile |

Why the inversion? The source PNG is dark artwork on a white background. Inverting maps white to transparent-looking black against the dark site, while `hue-rotate(180deg)` restores the original blue hue. The QR block deliberately skips this filter — scanners need dark modules on white.

On mobile, the QR card becomes a square and uses:

```css
.qr__image {
  object-fit: cover;
  object-position: left center;
}
```

This crops the artwork to the QR side of the image. If you replace the PNG, re-check this crop and keep a white quiet zone around the code.

### Cookie consent

Configuration lives at the bottom of `script.js` under `CONSENT_KEY`:

```js
const CONSENT_KEY = "acceleree-cookie-consent";
```

Categories:

| Category | Can be disabled? | Purpose |
| --- | --- | --- |
| Essential | No | Basic navigation and security |
| Analytics | Yes | Usage measurement |
| Preferences | Yes | Language and display choices |
| Marketing | Yes | Relevant content and communications |

Stored payload example:

```json
{
  "analytics": true,
  "preferences": true,
  "marketing": false,
  "essential": true,
  "savedAt": "2026-12-16T12:00:00.000Z"
}
```

Behavior:

- The banner appears ~700ms after load when no consent exists.
- Accept all, reject all, and per-category saving are supported.
- `Escape`, the close button, and backdrop clicks dismiss the modal.
- The footer button reopens preferences at any time.
- **No real trackers are loaded** — this is a consent UI only. Hook your analytics/management platform into `saveAndClose()` when needed.

To reset during development:

```js
localStorage.removeItem("acceleree-cookie-consent");
location.reload();
```

### Contact links

The CTA heading links directly to WhatsApp via `https://wa.me/5511981671595`, and an adjacent link uses `mailto:acceleree.tech@gmail.com`. Both work without JavaScript. The FAQ section repeats the same contact details as visible text, which helps search engines understand the business.

---

## Interaction details

- **Sticky navigation** gains a blurred background after `20px` of scroll.
- **Anchor offsets** use `scroll-padding-top: 140px` so headings are not hidden behind the enlarged logo.
- **Reveal animations** add `.is-visible` as cards enter the viewport, with a small stagger for grouped items.
- **Metric counters** animate to `100` and `10`; the infinity symbol is static.
- **Hero orb** uses independently rotating dashed/solid rings and floating chips.
- **Marquee** duplicates its content and translates by `-50%` for a seamless loop.
- **Language and consent** are the only persisted states; no cookies are written by the page itself.

---

## Accessibility

- Semantic landmarks: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`.
- `aria-label` on the brand links, menu toggle, and dialog close button.
- `aria-expanded` / `aria-controls` on the mobile menu toggle.
- `aria-modal`, `aria-labelledby`, and `role="dialog"` on the cookie preferences dialog.
- `role="status"` with `aria-live="polite"` for form feedback.
- Visible focus ring on custom checkboxes and standard keyboard operation of all controls.
- `prefers-reduced-motion: reduce` disables animations and reveals content immediately.

Potential improvement: add a focus trap inside the cookie dialog for full modal keyboard containment.

---

## SEO

Technical SEO is built into the static files — no plugin or build step required. Production domain: **https://acceleree.juscilan.com**.

| Item | Where | Notes |
| --- | --- | --- |
| Title, description, keywords, robots, canonical | `<head>` in `index.html` | Portuguese is the indexed default. The EN variant is crawlable at `/?lang=en`. |
| Hreflang | `<head>` and `sitemap.xml` | `pt-BR`, `en` and `x-default` avoid language duplicate-content issues. |
| Language-aware metadata | `script.js` | The PT/EN switch updates title, description, keywords, OG/Twitter tags, canonical and the URL. |
| Open Graph / Twitter Card | `<head>` in `index.html` | Uses `img/og-image.png` (1200×630). |
| Structured data | JSON-LD in `<head>` | `Organization` (with `slogan` and `OfferCatalog`), `WebSite`, `WebPage` (with `keywords`), four `Service` entries and `FAQPage`. FAQ answers match the visible `#faq` section. |
| Crawling / indexing | `robots.txt`, `sitemap.xml` | Two URLs (PT + EN), `changefreq=weekly`, explicit rules for search and AI crawlers. |
| Performance hints | `<head>` | `preconnect` for fonts, `preload` + `fetchpriority` for the header logo. |
| Favicons | `img/favicon.svg`, `img/apple-touch-icon.png` | Linked from `<head>`. |
| Content | `index.html` | One `<h1>`, descriptive headings and `alt` text, internal anchor links, and a visible FAQ targeting long-tail questions. |

### Keywords extracted from the site

Primary (pt-BR): `consultoria em TI`, `desenvolvimento de software com IA`, `inteligência artificial`, `software sob medida`, `São Paulo`.

Secondary (pt-BR): `cloud`, `dados`, `web`, `mobile`, `copilotos`, `agentes autônomos`, `arquitetura de software`, `roadmap tecnológico`, `migração para nuvem`, `engenharia de dados`.

English: `IT consulting`, `AI development`, `custom software`, `cloud & data`, `São Paulo`.

These terms were extracted from the hero, services, about, process and FAQ copy. They are used in the title, description, meta keywords, `WebPage.keywords`, image alt text, headings and visible FAQ answers. Keep them aligned if the copy changes.

### Publishing checklist

1. Deploy the static files over HTTPS at `acceleree.juscilan.com`; make sure redirects converge on this exact host (canonical and sitemap already use it).
2. Verify the domain property in [Google Search Console](https://search.google.com/search-console).
3. Submit `https://acceleree.juscilan.com/sitemap.xml` and use "Request indexing" for `/` and `/?lang=en`.
4. Validate the JSON-LD in Google's [Rich Results Test](https://search.google.com/test/rich-results).
5. Test the share preview with an Open Graph debugger / social preview tool.
6. Keep the visible FAQ answers in sync with the `FAQPage` schema if you edit the copy.
7. Create a Google Business Profile with the same phone and area for local signals.

First-page rankings also depend on competition, content depth, backlinks and local signals. This repo covers the technical and on-page foundation; off-page work happens after deployment.

---

## Browser support

Target: modern evergreen browsers (Chrome, Edge, Firefox, Safari).

The page uses the following features; older browsers will degrade mostly cosmetically:

- `backdrop-filter`
- `clamp()` and `min()`
- `color-mix()`
- `aspect-ratio`
- `mask-image`
- `IntersectionObserver`
- `localStorage`

If supporting older Safari versions matters, add `-webkit-` fallbacks where needed and feature-detect `IntersectionObserver` (already done for animations).

---

## Performance notes

- The landing page ships **one image**: `img/logo-ms.png` (~206 KB, 8432×3640). It serves both the brand and the QR block.
- For production, consider exporting two optimized derivatives: a compact wordmark and a QR-only crop. This reduces bytes and avoids relying on CSS cropping for scannability.
- Google Fonts are external requests; self-hosting removes that dependency.
- Total source is ~1,800 lines with no bundler, so there is no build-time cost.

---

## Deployment

Any static host works:

- Drag-and-drop hosts
- Netlify / Vercel / Cloudflare Pages
- GitHub Pages
- Nginx, Apache, or S3 static website hosting

Checklist before publishing:

1. Publish over HTTPS at `acceleree.juscilan.com`; the canonical and sitemap already point there (see [SEO](#seo)).
2. Add real legal pages and link them from the footer if required in your jurisdiction.
3. Connect the cookie consent choice to your analytics stack.
4. Submit the sitemap and request indexing in Google Search Console.
5. Add a license file.

No environment variables or server-side runtime are needed.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Logo looks black or invisible on the dark header | Source PNG is dark-on-white | Keep `filter: invert(1) hue-rotate(180deg)` on `.brand__logo` |
| QR code will not scan | Filter applied, too small, or white quiet zone lost | Use `.qr__image` without filters; keep width >= ~200px and white background |
| Cookie banner does not appear | Consent already stored | Clear `acceleree-cookie-consent` in `localStorage` |
| Some text stays in Portuguese | Key missing in the `en` dictionary | Add the same key to both `pt` and `en` |
| Anchors land under the header | Header height changed | Adjust `scroll-padding-top` in `styles.css` |
| Mobile menu will not close | Stale `is-open` state | Check `closeMenu()` and the `resize` listener at `>900px` |

---

## Possible next steps

- Add privacy policy and terms pages.
- Add a focus trap to the cookie dialog.
- Integrate consent state with analytics tags.
- Self-host fonts for offline and privacy-sensitive use.
- Build dedicated service pages to target more keywords.

---

## License

No license file is included yet. Add one (for example MIT or proprietary) before making the project public.
