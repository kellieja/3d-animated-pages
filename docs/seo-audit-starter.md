# SEO / AEO / GEO audit: `scenes/starter`

Audited 2026-12-18 using the `seo-audit`, `ai-seo` and `schema` skills in `.claude/skills/`.

**Scope and limits.** The starter is a template, not a deployed page. There is no domain, Search Console, analytics or field data, so ranking, traffic, Core Web Vitals field data and backlinks are out of scope. Everything below comes from the page itself, served locally and loaded in headless Chromium with and without JavaScript.

## Executive summary

Lighthouse gives the page **100 for SEO and 100 for accessibility**, and that score is misleading. Lighthouse checks basics (title, meta description, `lang`, viewport, crawlable status). It does not check whether a page has anything to rank or be quoted for.

A search or AI crawler gets **11 words**: "Pavilion procedural three.js starter Morning Golden hour Night Building the scene". Everything a visitor sees and understands is pixels in the WebGL canvas, and crawlers can't read pixels. That is the core problem for any 3D page built from this starter.

Top issues:

1. **No indexable content (thin content).** 11 words, no headings, no paragraphs.
2. **No `<h1>`.** The visible title is a `<div>`.
3. **No structured data, canonical or social-share tags.**
4. **No internal links, `robots.txt`, `sitemap.xml` or `llms.txt`.**
5. **The loader text "Building the scene" stays in the page text** after loading (it is hidden with `opacity: 0`, not removed), so crawlers read it as content.

Quick wins: items 2, 3 and 5 are a few lines of HTML each.

## Evidence

| Check | Result |
|---|---|
| Lighthouse SEO | 100 |
| Lighthouse accessibility | 100 |
| Lighthouse best practices | Not scored: the run timed out rendering WebGL without a GPU. The page does declare `charset=utf-8`. |
| Visible text, JS off | 11 words (above) |
| Visible text, JS on | Same 11 words: the scene adds no DOM text |
| `<title>` | "Pavilion · three.js starter" (27 chars) |
| Meta description | Present, 99 chars, describes the tech rather than the subject |
| `<h1>` / any heading | None |
| `<main>`, `<noscript>` | None |
| Canonical | None |
| Open Graph / Twitter tags | None (0) |
| JSON-LD | None (0 blocks) |
| Links / images | 0 / 0 |
| `robots.txt`, `sitemap.xml`, `llms.txt` | All 404 |
| AI crawlers (`check-ai-crawlers.mjs`) | All allowed (implicit: no robots.txt) |
| Canvas `aria-label` | Present and descriptive |
| Page weight (own files, excluding three.js) | 48 KB |

## Technical SEO findings

**No robots.txt or sitemap**
- **Impact:** Low (a single page is still crawlable; 404 means allow-all).
- **Evidence:** both return 404.
- **Fix:** when a site is deployed, add `robots.txt` with a `Sitemap:` line and a `sitemap.xml` listing each page in `scenes/`.
- **Priority:** Low until deployment.

**No canonical URL**
- **Impact:** Medium once deployed. The starter's own URL parameters (`?view=`, `?light=`, `?quality=`) create many URLs with the same content.
- **Evidence:** no `<link rel="canonical">`.
- **Fix:** add a self-referencing canonical without the query string on every page.
- **Priority:** High at deployment.

**three.js loads from a third-party CDN at runtime**
- **Impact:** Low for SEO. It does add a DNS and TLS lookup on the critical path, and the page renders nothing until it arrives.
- **Evidence:** import map points at cdn.jsdelivr.net.
- **Fix:** for production, vendor three.js next to the page, as the starter's own comment says.
- **Priority:** Medium.

**Core Web Vitals not measurable here**
- LCP and INP depend on the visitor's GPU. Measure on the deployed URL with PageSpeed Insights, and with `site-check` on a phone profile.

## On-page findings

**No `<h1>` or heading structure**
- **Impact:** High.
- **Evidence:** 0 headings. The title is `<div class="title">`.
- **Fix:** make the title an `<h1>` (keep the styling) and use `<h2>` for sections.
- **Priority:** High (quick win).

**Title and description describe the tech, not the subject**
- **Impact:** Medium.
- **Evidence:** "three.js starter", "procedural three.js scene…".
- **Fix:** per page, write the title and description for what a person searches for, e.g. "Interactive 3D model of the Lisbon Belém Tower".
- **Priority:** High for every real page.

**Loader text is indexed as content**
- **Impact:** Low.
- **Evidence:** "Building the scene" remains in `innerText` after load.
- **Fix:** remove the loader element (or set `hidden`) once the scene is ready, instead of only fading it.
- **Priority:** Low (quick win).

## Content findings (SEO and AI search)

**Thin content: nothing to rank or quote**
- **Impact:** High. This is the main finding.
- **Evidence:** 11 words. Against the `ai-seo` extractability checklist, the page fails every check: no definition paragraph, no self-contained answer blocks, no facts or sources, no FAQ, no attribution, no dates.
- **Fix:** give every 3D page an HTML text layer alongside the canvas:
  - an `<h1>` plus a first paragraph that says plainly what the subject is;
  - short sections with real facts (dimensions, materials, history, how it works), each able to stand alone as an answer;
  - an `<h2>` per question people ask.

  The text can sit in a scrolling panel over the scene or below it. It must be in the HTML, not drawn in WebGL.
- **Priority:** Critical for any page meant to be found.

**No structured data**
- **Impact:** Medium. Per the `schema` skill, Google says structured data isn't required for generative AI search, but it helps engines identify the page's entity.
- **Fix:** add JSON-LD that matches the visible content: `WebPage` (with `name`, `description`, `about`), plus `WebSite` on the home page. Don't add `FAQPage` expecting rich results; Google stopped showing them in May 2026.
- **Priority:** Medium.

**No social-share tags or preview image**
- **Impact:** Medium. A shared link to a 3D page currently previews as a bare URL, which wastes the most visual thing about it.
- **Fix:** add `og:title`, `og:description`, `og:image` (a 1200×630 still from `frame-capture`) and `twitter:card=summary_large_image`.
- **Priority:** High (quick win once a still exists).

**No `llms.txt`**
- **Impact:** Low. It is an emerging convention with no confirmed ranking effect.
- **Fix:** at deployment, add `/llms.txt` with a one-paragraph description of the site and links to each page.
- **Priority:** Low.

## Prioritized action plan

1. **Critical:** add a real HTML text layer to every 3D page (h1, definition paragraph, fact sections).
2. **High impact:**
   - subject-specific title and description per page;
   - canonical URL without query parameters;
   - Open Graph and Twitter tags with a rendered still.
3. **Quick wins:**
   - turn the title `<div>` into `<h1>`;
   - remove the loader element after load;
   - add `WebPage` JSON-LD.
4. **At deployment:**
   - `robots.txt` plus `sitemap.xml`;
   - `llms.txt`;
   - vendor three.js locally;
   - measure Core Web Vitals on the live URL.

The starter is a byte-identical copy of the upstream template, so these fixes belong in each page built from it (`scenes/<name>/`), not in `scenes/starter/`.

## Applied in `scenes/pavilion/` (2026-12-18)

All the critical, high-impact and quick-win fixes above are applied in `scenes/pavilion/`:

| Check | Starter | Pavilion |
| --- | --- | --- |
| Words a crawler sees (JavaScript off) | 11 | 533 in `<main>` |
| `<h1>` / `<h2>` | 0 / 0 | 1 / 7 (question-style headings) |
| Title | "Pavilion" | "Garden Pavilion: Interactive 3D Monopteros You Can Orbit" |
| Meta description | generic | 155 characters, about the subject |
| Open Graph / Twitter | none | 7 `og:` tags + `summary_large_image`, `og.jpg` 1200×630 |
| JSON-LD | none | `WebPage` (parses) |
| Loader text left in the page | yes | removed after the first frames |
| Lighthouse accessibility | 100 | 100 |
| Lighthouse SEO | 100 | 91: the canonical is `./`, and Lighthouse requires an absolute URL |

Still to do once there is a domain: make the canonical and `og:image` absolute URLs (this brings Lighthouse SEO back to 100), and add `robots.txt`, `sitemap.xml`, `llms.txt`. Vendor three.js locally and measure Core Web Vitals on the live URL.
