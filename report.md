# Website Redesign & Search Visibility Report
**Website:** omkarwatertankcleaning.in — Omkar Water Tank Cleaning Services
**Markets:** Pune / Pimpri-Chinchwad and Chhatrapati Sambhajinagar (Aurangabad)
**Report date:** 14 December 2026
**Scope:** Audit of all 132 HTML files in the repository plus a plan covering redesign, SEO, Local SEO, Google Business Profile, AEO, GEO, backlinks and a roadmap.
**Status:** No project files were changed. This report is the only file added.

---

## 0. Executive Summary

The site has a strong base: about 130 indexable pages, long location-specific copy (1,500–5,500 words a page), FAQ and LocalBusiness schema on almost every page, a sitemap, Google Analytics and two Google Business Profiles. The weak points are the **design**, **technical hygiene** and **data consistency**, which currently work against the content.

### Top 10 findings, ranked by impact

| # | Finding | Impact | Evidence |
|---|---------|--------|----------|
| 1 | **Two different phone numbers are used across the site.** `+91 75076 69483` appears on 113 pages; `+91 81499 85698` appears on the homepage and 17 Sambhajinagar pages. The thank-you page shows 7507669483 while the homepage shows 8149985698. | 🔴 Critical (NAP, GBP trust, AI answers) | grep across all `.html` files |
| 2 | **4 pages point their canonical tag to URLs that don't exist (404).** Google may drop these pages from the index. | 🔴 Critical | `apartments-near-in-phoenix-marketcity.html` → `apartments-near-phoenix-marketcity.html`; `water-tank-cleaning-clover-park-pune.html` → `…clover-park.html`; `water-tank-cleaning-fursungi1.html` → `…fursungi.html`; `water-tank-cleaning-sainikwadi.html` → `…sainikwadi-pune.html` |
| 3 | **126 of 162 referenced images don't exist**, including `images/logo.png` (used in Organization schema) and the per-page `og:image` and schema images on inner pages. Social shares and rich results show broken images. | 🔴 Critical | Image reference check |
| 4 | **No site-wide navigation menu** on any page. The homepage links to only 4 internal pages. **7 location pages have zero internal links pointing to them** (orphans): Ambegaon Pathar, Fatima Nagar, Fursungi, Gultekdi, Market Yard, Mukund Nagar, Salisbury Park. | 🔴 High | Internal link graph |
| 5 | **Conflicting LocalBusiness schema.** Inner pages reuse one `@id` (`/#business`) but give it different addresses, postcodes, geo-coordinates and phone numbers on each page. This blurs the business entity for Google and AI engines and can look like fake locations. | 🔴 High | e.g. `water-tank-cleaning-aundh.html` declares postcode 411007 with Aundh coordinates |
| 6 | **Heavy media.** `images/` is 45 MB and `videos/` 12 MB. Gallery PNGs are 2–3 MB each, and the **favicon is 970 KB**. This hurts mobile speed and Core Web Vitals. | 🟠 High | `images/*.png` = 26 MB across 11 files |
| 7 | **128 of 130 content pages have no `<img>` at all.** Only the homepage and the Sambhajinagar hub show real work photos. The long text walls don't build visual trust. | 🟠 High | Audit script |
| 8 | **Titles and descriptions are too long.** 120 of 130 titles exceed 60 characters (up to 126). 116 of 130 meta descriptions exceed 160 characters (up to 327). Google truncates them. | 🟠 Medium | Audit script |
| 9 | **Broken and outdated technical pieces:** every page links `assets/css/noscript.css`, which doesn't exist (404). The viewport tag has `user-scalable=no`, which blocks pinch-zoom (accessibility failure). The template is the 2016-era HTML5 UP "Highlights" with jQuery and scroll plugins. `rcc-tank-plastic-tank.html` has 2 H1s. | 🟠 Medium | `<head>` of all pages |
| 10 | **Business-name inconsistency.** Variants include "Omkar Water Tank Cleaning Services", "OMKAR WATER TANK CLEANING SERVICE" (Pune schema and Maps) and "OMKAR WATER TANK CLEANING **SERVISES**" (Sambhajinagar schema and Google Maps embed, a typo). | 🟠 Medium | `index.html` lines 156, 326, 1655 |

> ⚠️ **One decision is needed from you before any work starts:** which phone number is the official number for each branch? Every website page, both Google Business Profiles, all directories and social profiles must then use exactly that number. See §3.2.

---

## 1. Website Design Review & Redesign Proposal

### 1.1 Current site inventory

| Page group | Count | Examples | Notes |
|---|---|---|---|
| Homepage | 1 | `index.html` | Single long scroll. 31 inline `style=""` blocks. No nav menu. |
| City hubs | 3 | `water-tank-cleaning-pune.html` (85 internal links), `water-tank-cleaning-chhatrapati-sambhajinagar.html` (54 links, 22 images), `water-tank-cleaning-aurangabad.html` | Hubs work well as link centres |
| Pune / PCMC area pages | ~85 | Kothrud, Wakad, Baner, Kharadi, Hinjewadi, Hadapsar … | 3 template generations visible (1,200–4,100 words) |
| Sambhajinagar area pages | ~17 | N-1 to N-11 CIDCO/HUDCO, Garkheda, Ulkanagari, Samarth Nagar, Thakare Nagar, Kranti Chowk | Use phone 8149985698 |
| Service pages | 5 | `society-water-tank-cleaning-pune.html`, `industrial-water-tank-cleaning.html`, `overhead-/underground-/society-water-tank-cleaning-aurangabad.html` | |
| Viman Nagar "property-type" pages | 6 | `apartments-near-in-phoenix-marketcity.html`, `premium-societies-in-viman-nagar.html`, `gated-communities-viman-nagar.html` … | See doorway-page risk (§2.6) |
| Guides / blog | 3 | `water-tank-cleaning-cost-pune.html`, `rcc-tank-plastic-tank.html`, `why-water-tank-cleaning-is-important.html` (only 337 words) | |
| Legal / utility | 4 | privacy, terms, thank-you (unstyled, no meta), Google verification | |

### 1.2 What looks outdated (design)

1. **Template age:** HTML5 UP "Highlights" (full-screen background, centred text blocks, "Next" scroll arrows). This was a single-page demo template and was never built for a 130-page service business.
2. **No header or navigation:** visitors can't reach Services, Areas, Pricing or Contact from inner pages, except the breadcrumb "Home".
3. **Everything is centred and text-heavy:** inner pages are 2,000–4,000 words of uninterrupted paragraphs with no images, icons, cards or visual hierarchy.
4. **Inline styles and hover JavaScript** (`onmouseover="this.style…"`): inconsistent and hard to maintain.
5. **Videos are fixed at 250×450 px** with inline styles, and stack in one long column.
6. **Trust signals are weak or hidden:** reviews are only two buttons to Google, the counters (5000 tanks / 12 years / 2000 customers) are plain text, and there are no certifications, no team photos on inner pages and no review snippets.
7. **Repeated or duplicated sections:** "Why Choose Omkar…?" appears twice on the homepage.
8. **The thank-you page is unstyled** (Arial, no branding) and is the first thing a new lead sees after submitting.

### 1.3 Redesign principles

- **Keep 100% of the existing text content and every existing URL.** The redesign changes the presentation layer only. The only content-level changes are the corrections listed in this report (phone, canonicals, broken images). Those need your approval.
- **Mobile-first.** Most "near me" service searches in India happen on phones.
- **Conversion-first.** Call, WhatsApp and Book should always be one tap away.
- **Speed-first.** Target a Lighthouse mobile performance score of 90+ and Largest Contentful Paint (LCP) under 2.5 s.
- **One source of truth.** Header, footer, NAP, schema and the contact form should exist once and be reused on every page. This is what makes long-term NAP consistency possible across 130 pages.

### 1.4 Recommended technical approach

| Option | Description | Recommendation |
|---|---|---|
| **A. Static site generator (Eleventy or Astro)** | Move each page's existing body content into Markdown/HTML partials. Use shared layouts for header, footer, schema and CTA. Outputs plain HTML with the **same URLs**. Still hosts free on GitHub Pages (the repo already has a `CNAME`). | ✅ **Recommended.** Fixes the copy-paste problem behind the NAP errors, adds no hosting cost and keeps load times fast. |
| B. Hand-restyle the existing HTML | New CSS file and markup tweaks on 130 files. | Works, but every future NAP or footer change still means editing 130 files. |
| C. WordPress | CMS with a theme. | Needs paid hosting and maintenance and is slower. Not needed for this site. |

Drop jQuery, scrollex, scrolly, breakpoints and browser.js (about 100 KB of legacy JavaScript). Replace them with a few lines of vanilla JS for the mobile menu, the FAQ accordion and counters.

### 1.5 Design system (proposed)

| Element | Proposal |
|---|---|
| **Colour palette** | Primary "clean-water blue" `#0B6FB8`. Deep navy `#0A2540` for headings and footer. Aqua accent `#14B8C4` for highlights. Action green `#16A34A` for WhatsApp and Book buttons. Soft background `#F4F9FC`. White cards. Check all text for WCAG AA contrast. |
| **Typography** | **Poppins** (600/700) for headings and **Inter** (400/500) for body. Self-host both as WOFF2 subsets instead of the current Google Fonts `@import` (Raleway), which blocks rendering. Body 16–18 px, line-height 1.6, max line length about 70 characters. |
| **Spacing / grid** | 8-px spacing scale. 1200 px max container. CSS Grid with 1 column on mobile, 2 on tablet and 3–4 on desktop. |
| **Shape / depth** | 12–16 px rounded corners, soft shadows, subtle water-wave SVG dividers between sections. |
| **Icons** | Replace the full Font Awesome CSS (59 KB plus webfonts) with inline SVG icons for the roughly 15 icons actually used. |
| **Imagery** | Real job photos only (team, equipment, before/after). No stock "water splash" images. Use WebP/AVIF with `width`/`height` and `srcset`. |

### 1.6 Page templates and components

**Global (every page)**
- **Sticky header:** logo, menu (Home · Services ▾ · Areas ▾ Pune / Sambhajinagar · Pricing · Guides · About · Contact) and a prominent **Call** button. On mobile, a hamburger opens a full-screen menu.
- **Sticky bottom action bar on mobile:** `📞 Call` | `💬 WhatsApp` | `📝 Get Quote`. This replaces the two floating circles.
- **Mega footer:** both branch NAP blocks (identical everywhere), service links, area links (this fixes the orphan pages), social icons, Privacy/Terms, a small embedded Google rating badge and copyright.
- **Breadcrumbs** shown visually and marked up in schema.

**Homepage (existing content, re-laid out)**
1. Hero: H1 (unchanged), sub-text (unchanged), two CTAs (Book Now + Call), trust row (★ Google rating · 12+ years · 5000+ tanks · Open 24 hours), background showing a real job photo with a dark overlay.
2. Counters strip: animated stat cards.
3. Services: 4 cards (the existing 4 items) linking to service pages.
4. About and leadership: two-column layout with a photo, and the 3 team members as profile cards (existing text).
5. Cleaning process: horizontal 6-step timeline on desktop, vertical on mobile (existing 6 steps).
6. Before/after: **interactive drag slider** on each of the 3 photo pairs.
7. Pricing: styled responsive table and a "Get exact quote" CTA (existing prices).
8. Gallery: masonry grid with lightbox (existing 6 photos).
9. Videos: 2×2 grid of vertical "reel" cards that load on tap (poster image first, video on demand).
10. Reviews: Google review cards (real reviews, quoted with permission) plus both "Read reviews" buttons.
11. FAQ: accessible accordion using `<details>`/`<summary>` (existing 8 Q&As, unchanged).
12. Areas: two city cards plus a chip-grid of top neighbourhoods linking to area pages.
13. Branch locations: two map cards side by side, each with its NAP and "Get directions".
14. Contact: form (existing fields) next to call/WhatsApp cards.

**Area page template** (about 100 pages)
- Hero with H1 (unchanged) and CTA. Breadcrumb.
- **Quick-facts box** at top (new, built from existing data): service area, nearest branch, phone, hours, starting price, link to the pricing table.
- Long-form content split into readable sections. Each H2 section gets an icon or photo, alternating layouts and callout boxes for lists. **The text itself is unchanged.**
- A sticky "On this page" table of contents on desktop.
- Mid-page CTA banner after about 40% of the content.
- Real photos from that area (see §4.4 on photo collection).
- FAQ accordion, "Nearby areas we serve" chip links (fixes orphans), contact form.

**Guide / blog template:** article layout with author box (Omkar / Akash More with role), published and updated date, reading time, table of contents and related articles.

**Thank-you page:** branded layout, confirmation message (existing text), the corrected phone number, WhatsApp button, links to Pricing and Guides, and a GA4 `generate_lead` conversion event.

### 1.7 Performance and Core Web Vitals plan

| Fix | Expected gain |
|---|---|
| Convert the 11 PNGs (26 MB) and JPGs to WebP/AVIF at ≤1600 px, roughly 150 KB each | Saves about 40 MB of page weight |
| Favicon: replace the 970 KB PNG with a 32×32 ICO/PNG, a 180×180 apple-touch-icon and an SVG | Saves about 960 KB on every page |
| Videos: compress to H.264 720p (or WebM), add `poster=`, keep `preload="none"`, or host on YouTube and use a lite embed | Faster mobile LCP, YouTube SEO bonus |
| Self-host fonts with `font-display: swap`; inline critical CSS | Removes render-blocking requests |
| Remove jQuery and plugins | About 100 KB less JavaScript |
| Lazy-load maps (click-to-load placeholder) | Two Google Maps iframes no longer load on first paint |
| Add `width`/`height` to all media | Prevents layout shift (CLS) |

### 1.8 Accessibility fixes
- Change the viewport to `width=device-width, initial-scale=1` (remove `user-scalable=no`).
- Add `lang="en-IN"` to `<html>` (currently missing).
- Give the floating call/WhatsApp buttons `aria-label`s (currently an emoji or icon only).
- Visible focus states, 44×44 px tap targets, labelled form fields (placeholders aren't labels).
- Fix the double H1 on `rcc-tank-plastic-tank.html`.

---

## 2. SEO Optimization

### 2.1 Technical SEO fixes (do first)

| Priority | Fix | Files |
|---|---|---|
| 🔴 | Correct the 4 broken canonicals so each points to its own URL (or rename files with 301-style redirects; GitHub Pages needs meta-refresh or a host that supports redirects). | 4 files listed in §0 |
| 🔴 | Upload the missing images (`logo.png`, the per-page `og:image` JPGs), or point schema and OG tags to images that exist. | ~120 files |
| 🔴 | Remove the `noscript.css` reference or create the file. | 130 files |
| 🟠 | Rewrite titles to ≤60 characters and descriptions to 140–155 characters (formulas below). | 120 / 116 files |
| 🟠 | Add a sitewide nav and footer links so no page is an orphan. | all |
| 🟠 | Update the sitemap: real `lastmod` dates, remove `changefreq`/`priority` (Google ignores them), add an image sitemap. | `sitemap.xml` |
| 🟠 | Add `noindex` to `thank-you.html` and exclude it from analytics landing-page reports. | 1 file |
| 🟡 | Standardise the area-page schema (see §3.4). | ~110 files |
| 🟡 | Rename `water-tank-cleaning-fursungi1.html` to `water-tank-cleaning-fursungi.html` (with a redirect). | 1 file |
| 🟡 | Set up Google Search Console **and Bing Webmaster Tools**, submit the sitemap and monitor Coverage and Core Web Vitals. | — |

**Title formula** (≤60 characters):
`Water Tank Cleaning in {Area}, Pune | Omkar – Call 24/7`
e.g. *Water Tank Cleaning in Kothrud, Pune | Omkar* (44 characters)

**Meta description formula** (≤155 characters):
`Overhead & underground water tank cleaning in {Area}. Sludge removal, high-pressure cleaning & disinfection. From ₹500. Call +91 XXXXX XXXXX.`

### 2.2 Keyword research

> **Note on search volume:** exact monthly volumes need Google Keyword Planner (free with a Google Ads account), Google Search Console or a paid tool such as Ahrefs or Semrush. The tiers below are estimated relative demand for this niche in India, based on typical search patterns. **Check them in Keyword Planner before final mapping.** Local service keywords have low absolute volume but very high buying intent.

**Tier legend:** 🔥 High (most-searched in niche) · ⬆ Medium · ▫ Long-tail (low volume, high conversion)

#### A. Core commercial keywords (homepage and city hubs)

| Keyword | Tier | Intent | Target page |
|---|---|---|---|
| water tank cleaning services near me | 🔥 | Transactional / local | Homepage + GBP |
| water tank cleaning near me | 🔥 | Transactional / local | Homepage + GBP |
| water tank cleaning pune | 🔥 | Transactional | `water-tank-cleaning-pune.html` |
| water tank cleaning service in pune | 🔥 | Transactional | Pune hub |
| tank cleaning services pune | ⬆ | Transactional | Pune hub |
| water tank cleaning aurangabad | 🔥 | Transactional | `water-tank-cleaning-aurangabad.html` |
| water tank cleaning chhatrapati sambhajinagar | ⬆ (growing) | Transactional | CSN hub |
| water tank cleaning pimpri chinchwad / pcmc | ⬆ | Transactional | PCMC page |
| tank cleaning near me | 🔥 | Transactional | Homepage + GBP |

> 📌 **"Aurangabad" is still searched far more than "Chhatrapati Sambhajinagar".** Keep both names on every Sambhajinagar page: "Chhatrapati Sambhajinagar (Aurangabad)". The site already does this partly; make it consistent in titles, H1s and GBP descriptions.

#### B. Service-type keywords

| Keyword | Tier | Target page |
|---|---|---|
| overhead water tank cleaning (pune / aurangabad) | ⬆ | Create `overhead-water-tank-cleaning-pune.html`; Aurangabad page exists |
| underground water tank cleaning (pune / aurangabad) | ⬆ | Create Pune page; Aurangabad page exists |
| society water tank cleaning / housing society tank cleaning | ⬆ | Existing society pages |
| sintex tank cleaning / plastic water tank cleaning | ⬆ | Create a dedicated page |
| sump cleaning / underground sump cleaning | ⬆ | Add to underground page (common Indian term) |
| water tank disinfection / sanitization service | ▫ | Create a service page |
| industrial / commercial water tank cleaning | ⬆ | `industrial-water-tank-cleaning.html` |
| mechanized water tank cleaning | ▫ | Process section |
| hospital / hotel / school water tank cleaning | ▫ | Industrial page sections |
| bore well / overhead tank cleaning machine service | ▫ | Optional |

#### C. Price and comparison keywords (very high conversion)

| Keyword | Tier | Target page |
|---|---|---|
| water tank cleaning cost / price / charges | 🔥 | `water-tank-cleaning-cost-pune.html` |
| water tank cleaning price per litre | ⬆ | Cost page (add a "per-litre" H2 and table) |
| 1000 litre tank cleaning price | ⬆ | Cost page |
| 10000 litre water tank cleaning cost | ▫ | Cost page (example already exists) |
| society water tank cleaning rates | ▫ | Society page |
| water tank cleaning cost aurangabad | ▫ | **Create** `water-tank-cleaning-cost-aurangabad.html` |

#### D. Informational keywords (AEO / blog)

| Question keyword | Tier | Target |
|---|---|---|
| how often should water tank be cleaned | 🔥 | Guide page (expand `why-water-tank-cleaning-is-important.html`, which is only 337 words) |
| how to clean water tank at home | 🔥 | New guide (DIY vs professional, with a safety warning) |
| how to clean underground water tank | ⬆ | New guide |
| which chemical is used for water tank cleaning | ⬆ | New guide (bleaching powder / sodium hypochlorite dosage, explained responsibly) |
| benefits of water tank cleaning | ⬆ | Existing guide |
| signs your water tank needs cleaning | ▫ | Existing sections |
| rcc vs plastic tank | ▫ | `rcc-tank-plastic-tank.html` |
| monsoon water tank cleaning tips | ▫ | New seasonal guide (publish before June) |

#### E. Local-language keywords (low competition, an opportunity)

| Keyword | Language | Note |
|---|---|---|
| पाण्याची टाकी साफ करणे / पाण्याची टाकी स्वच्छता | Marathi | Add a short Marathi summary section on the hubs |
| टाकी साफ करणारे पुणे / औरंगाबाद | Marathi | |
| पानी की टंकी की सफाई / टंकी सफाई सेवा | Hindi | |
| tanki saaf karne wale / tanki cleaning | Hinglish | Used in voice search |

#### F. Area keywords
Pattern: **"water tank cleaning {area}"** for each of the ~100 existing area pages. These are long-tail individually but large in total. Priority Pune areas, based on housing-society density: Wakad, Hinjewadi, Baner, Kharadi, Wagholi, Hadapsar, Magarpatta, Kothrud, Pimple Saudagar, Ravet, Undri, Kondhwa, Viman Nagar, Moshi, Chakan (industrial). Priority CSN areas: CIDCO N-1…N-11, Garkheda, Jalna Road, Waluj MIDC (industrial; **no page exists yet**), Satara Parisar (**no page yet**), Beed Bypass (**no page yet**), Osmanpura, Shahnoorwadi.

### 2.3 Keyword-to-page mapping rules
- **One primary keyword per page.** The homepage targets the brand plus both cities; the hubs target the city; area pages target the area; the cost page targets price.
- Put the primary keyword in the title, H1, first 100 words, URL (already true), one H2, image alt text and meta description.
- Avoid stuffing "near me" in body copy. Several pages contain phrases like "Whether you are searching for water tank cleaning near me…". These are harmless at current density but shouldn't be added to.

### 2.4 Content gaps (new pages to create, with no change to existing content)
1. `overhead-water-tank-cleaning-pune.html`
2. `underground-water-tank-cleaning-pune.html` (include "sump cleaning")
3. `sintex-plastic-water-tank-cleaning.html`
4. `water-tank-disinfection-sanitization.html`
5. `water-tank-cleaning-cost-aurangabad.html`
6. `water-tank-cleaning-waluj.html`, `…-satara-parisar.html`, `…-beed-bypass.html`, `…-jalna-road.html` (CSN areas named on the homepage but without pages)
7. `water-tank-cleaning-talegaon.html` (named on the homepage, no page)
8. `about-us.html`: team, history (founded 2014), equipment, safety process, service guarantee. This is essential for E-E-A-T and GEO.
9. `reviews.html` / testimonials with real customer quotes and society names (with permission).
10. `annual-maintenance-contract.html` (AMC for societies, a high-value lead type)
11. Guides: "How often should you clean a water tank", "How to clean a water tank at home (and when to call a pro)", "Water tank cleaning before monsoon", "Society secretary checklist for tank cleaning".

### 2.5 On-page enhancements (template-level, no copy change)
- Add `ImageObject` alt text with location ("Underground tank cleaning at a Wakad society").
- Add "Last updated" dates on guides.
- Add a **pricing table** on area pages that links to the master pricing (not duplicated text).
- Add internal links in the body from guides to service and area pages.

### 2.6 Content-quality risk to watch: templated area pages
About 100 area pages follow near-identical templates with the area name swapped. Six Viman Nagar pages target property types ("apartments near Phoenix Marketcity", "gated communities", "high-rise apartments"). Google's spam policies on **doorway pages** and **scaled content** target exactly this pattern when pages offer little unique value.

**Mitigation (keeps all existing text):** add *unique* elements to each area page:
- 2–4 real job photos from that area
- a short "Recent job in {Area}" case note (society type, tank size, problem found, result)
- the area's typical water source and issues (e.g. PMC vs tanker water, hard water in PCMC)
- real reviews from that area
- an approximate response time from the nearest branch

Over time, consider merging the 6 Viman Nagar property-type pages into the main Viman Nagar page as sections. Use 301-style redirects so no traffic is lost. Do this only after checking their Search Console clicks.

---

## 3. Local SEO

### 3.1 Why it matters here
For "water tank cleaning near me" and "water tank cleaning {city}", Google shows the **Local Pack (map with 3 listings)** above organic results. Local Pack ranking is driven by **relevance, distance and prominence**. Prominence comes from reviews, citations, links and NAP consistency. The NAP problems below directly hold the business back.

### 3.2 NAP consistency: current state

| Element | Variants found | Action |
|---|---|---|
| **Name** | "Omkar Water Tank Cleaning Services" · "OMKAR WATER TANK CLEANING SERVICE" · "OMKAR WATER TANK CLEANING SERVISES" (typo, used in the CSN schema and the Google Maps listing name) · "Omkar Water Tank Cleaning" | Choose **one** legal/real-world name, e.g. **Omkar Water Tank Cleaning Services**. Use it on the website, both GBPs and all directories. Fix the "SERVISES" typo on the Sambhajinagar GBP. |
| **Phone** | `+91 75076 69483` (113 pages, all Pune pages, thank-you page) · `+91 81499 85698` (homepage and 17 CSN pages) | **Decision required.** Option 1: one central number everywhere. Option 2: a dedicated number per branch (Pune → number A, CSN → number B), where the homepage shows both and labels them by branch. Each GBP must show the matching number. |
| **Pune address** | "1st Floor, Sai Sayaji Apartment, Beside CNG Petrol Pump, Ramkrishna Paramhans Nagar, Kothrud, Pune 411038" (formatting varies) | Fix one format and copy it exactly everywhere. |
| **CSN address** | "Plot No. 192, New ST Colony, HPCL Housing Colony, N 2, CIDCO" vs "Plot No-192 … N-2 CIDCO" | Standardise to e.g. "Plot No. 192, New ST Colony, HPCL Housing Colony, N-2 CIDCO, Chhatrapati Sambhajinagar, Maharashtra 431006". |
| **Inner-page schema** | Same `@id` with ~100 different localities, postcodes and coordinates | Replace with a reference to the correct branch entity (see §3.4). |
| **Hours** | "Open 24 hours" in schema | Only keep this if a phone is genuinely answered 24/7. Hours must match the GBP. |
| **Email** | `Omkar050799@gmail.com` (consistent) | Consider a domain email (e.g. `info@omkarwatertankcleaning.in`). It looks more professional and helps trust. |

**Canonical NAP block (proposed format, used verbatim everywhere):**
```
Omkar Water Tank Cleaning Services – Pune Branch
1st Floor, Sai Sayaji Apartment, Beside CNG Petrol Pump,
Ramkrishna Paramhans Nagar, Kothrud, Pune, Maharashtra 411038
Phone: +91 XXXXX XXXXX   (← number to be confirmed)

Omkar Water Tank Cleaning Services – Chhatrapati Sambhajinagar Branch
Plot No. 192, New ST Colony, HPCL Housing Colony, N-2 CIDCO,
Chhatrapati Sambhajinagar (Aurangabad), Maharashtra 431006
Phone: +91 XXXXX XXXXX   (← number to be confirmed)
```

### 3.3 Local citations (business directory listings)
Create or claim listings with the **identical** NAP. Do the core platforms first, then Indian directories.

| Priority | Platform | Notes |
|---|---|---|
| 1 | Google Business Profile ×2 | See §4 |
| 1 | Bing Places for Business | Can import from GBP. Bing data also feeds ChatGPT search. |
| 1 | Apple Business Connect | Apple Maps / Siri (iPhone users) |
| 1 | Justdial | Dominant in Indian local services. Separate listing per branch. |
| 1 | Sulekha | Strong for home services |
| 2 | IndiaMART | Good for industrial / commercial buyers |
| 2 | Facebook Page, Instagram, YouTube | Already exist. Update the About fields to the canonical NAP and website. |
| 2 | LinkedIn Company Page | Helps entity recognition (GEO) |
| 2 | Urban Company (partner), NoBroker Services, Housejoy | Marketplace leads plus citations (check partner terms) |
| 3 | TradeIndia, ExportersIndia, Yellow Pages India, AskLaila, Grotal, Clickindia, Quikr Services, Hotfrog India, Foursquare | Secondary citations |
| 3 | MyGate / NoBrokerHood / ApnaComplex vendor directories | Society management apps. Very relevant audience. |

Track every listing in a spreadsheet (platform · URL · login · NAP used · date · status).

### 3.4 Local schema clean-up
- Keep **exactly two** `LocalBusiness` entities (better: the more specific `HomeAndConstructionBusiness` or `ProfessionalService` subtype), each with a unique `@id`:
  - `https://omkarwatertankcleaning.in/#pune-branch`
  - `https://omkarwatertankcleaning.in/#sambhajinagar-branch`
- Each has its real address, real geo, canonical phone, hours, `hasMap` (GBP URL), `sameAs` (GBP, Justdial, Facebook …) and `areaServed`.
- **Area pages** should declare a `Service` with `areaServed: {Place: "Wakad"}` and `provider: {"@id": "…#pune-branch"}`. They should *not* declare a new LocalBusiness with a fake locality address.
- Add `aggregateRating` only if reviews are collected and shown **on the website itself**. Google ignores self-serving review markup for LocalBusiness, so this is optional.

### 3.5 Other local signals
- Embed the **correct GBP map** on each hub page (already done on the homepage; the typo is in the listing name).
- Add "Areas served" chip links on the hubs (partly done on the Pune hub).
- Get **local links** (see §7): society associations, local news, local suppliers.
- Use Marathi content snippets on the hubs to match local-language searches.

---

## 4. Google Business Profile (GBP / GMB) Optimization

Two profiles exist (Pune: `share.google/raCLcf2REgD5Yyd9T`, Sambhajinagar: `share.google/XkB8OwDsejqxqaXz7`). Steps to improve their ranking:

### 4.1 Foundation (week 1)
1. **Confirm ownership and verification** of both profiles. Add a second owner or manager (a backup Google account).
2. **Business name:** use the real-world name only. Fix "SERVISES" to "SERVICES". **Don't add keywords or city names** to the GBP name; that breaks Google's guidelines and risks suspension.
3. **Primary category:** choose the most specific match available in GBP. Search the category picker for "Water tank cleaning service". If it isn't available, use the closest cleaning-service category. **Secondary categories:** add relevant cleaning and sanitation categories that exist in the picker (e.g. cleaning service, commercial cleaning service). Check competitors' categories with a free GBP category-checker extension.
4. **Address vs service area:** if customers don't visit the office, Google's guidelines say to **hide the address** and set **service areas** instead. Add up to 20 areas: Pune (Kothrud, Wakad, Hinjewadi, Baner, Kharadi, Hadapsar, Wagholi, PCMC …) and CSN (CIDCO, Garkheda, Waluj, Satara Parisar, Jalna Road …).
5. **Phone:** the confirmed branch number, matching the website exactly. Add WhatsApp as a chat option.
6. **Website link:** Pune GBP → `/water-tank-cleaning-pune.html`; CSN GBP → `/water-tank-cleaning-chhatrapati-sambhajinagar.html`. Add UTM tags (`?utm_source=gbp&utm_medium=organic&utm_campaign=pune`) to measure GBP traffic in GA4.
7. **Hours:** only "Open 24 hours" if true. Add special hours for holidays.
8. **Opening date:** 2014 (matches website schema).
9. **Description (750 characters):** first 250 characters carry the most weight. Mention the services, both "Chhatrapati Sambhajinagar" and "Aurangabad" (for the CSN profile), years in business and the key differentiators. No links and no phone numbers in the description.

### 4.2 Services and products
- Add every service with a description and price range where possible: Overhead, Underground/Sump, Society/Apartment, Sintex/Plastic, RCC/Cement, Commercial, Industrial, Disinfection, AMC.
- Add **Products** as cards with photos and prices, e.g. "1000 L tank cleaning – ₹700–₹900", each linking to the cost page.

### 4.3 Reviews (the biggest ranking lever you control)
- **Target:** at least 5–10 new reviews per month per branch, steadily (not in bursts).
- **Process:** after each job, the technician sends a WhatsApp message with the short review link (from GBP → "Ask for reviews") and the customer can scan a printed QR card left at the site.
- **Ask customers to mention** service type and area in their own words ("underground tank cleaning in Wakad"). Don't script or incentivise reviews; incentives are against Google policy.
- **Reply to every review** within 48 hours. Mention the service and area naturally in the reply.
- Society jobs: ask the secretary or chairman, plus 2–3 residents.
- Never buy reviews or use review-exchange groups. Google filters them and suspends profiles.

### 4.4 Photos and videos
- Upload **at least 5 new real photos per week per branch:** before/after, team in uniform, equipment, branded vehicle, society exteriors (with permission) and the office.
- Upload short videos (10–30 s): process clips, sludge removal, before/after reveals. The existing `videos/` and `images/*.mp4` files are ready to use.
- Use descriptive file names (`underground-tank-cleaning-wakad.jpg`). EXIF geotagging has **no proven ranking effect**, so don't spend time on it.
- Add a logo and a cover photo.

### 4.5 Ongoing activity
- **Google Posts:** 1–2 per week per branch: offers (pre-monsoon cleaning), job showcases, tips, society AMC promotion. Each post needs a photo and a "Call" or "Book" button.
- **Q&A:** if your profile still shows the Q&A section, seed 5–10 common questions (from the website FAQ) and answer them as the owner.
- **Messaging and booking:** enable chat and add the booking link (the website contact form).
- **Keep info fresh:** update attributes such as "Online estimates" and "Onsite services", plus any holiday hours.

### 4.6 Off-GBP signals that rank the GBP
- NAP-consistent citations (§3.3)
- Website hub-page relevance (the GBP's website link points to a strong, relevant page)
- Backlinks to the hub pages (§7)
- Behavioural signals: clicks, calls and direction requests, which improve with better photos and reviews

### 4.7 Tracking
- GBP Performance report: searches, views, calls, website clicks and direction requests, compared month-over-month.
- Local rank grid tracking with a tool such as Local Falcon, BrightLocal or Local Viking for "water tank cleaning" across a grid around Kothrud and N-2 CIDCO.
- GA4: tag the GBP website links with UTMs and track `tel:` clicks, WhatsApp clicks and form submits as conversions.

---

## 5. AEO: Answer Engine Optimization

**Goal:** appear in featured snippets, "People Also Ask", Google voice answers and AI Overviews by giving direct, well-structured answers.

### 5.1 Current state
- ✅ FAQ sections and `FAQPage` schema on 127 pages. This is a good base.
- ⚠️ Answers are often hedged ("The appropriate cleaning frequency depends on factors such as…"). Answer engines prefer a **direct answer first**, then the nuance.
- ⚠️ Since 2023, Google shows FAQ rich results mainly for government and health sites. FAQ schema still helps machines understand the page, but don't expect FAQ dropdowns in Google results.

### 5.2 Techniques
1. **Answer-first paragraphs (40–60 words)** directly under question-style H2/H3s.
   *Example (new summary sentence above the existing paragraph, which stays unchanged):*
   > **How often should a water tank be cleaned?** Most residential water tanks in India should be cleaned **every 3 to 6 months**. Underground tanks and tanks storing tanker or bore-well water may need cleaning more often. Clean sooner if you notice sludge, odour, discolouration or algae.

   > ⚠️ This adds a sentence. Because you asked to keep existing content exactly, every such addition should go in a clearly separated **"Quick answer" box** above the original text, and only with your approval.
2. **Question-format headings** that match real queries (from Google's "People Also Ask", AnswerThePublic and Search Console queries).
3. **Tables and lists** for prices, steps and comparisons. The price table and the 6-step process already qualify. Mark up the steps as an ordered list (`<ol>`).
4. **Definition-style sentences:** "Water tank cleaning is the process of draining, removing sludge, pressure-washing and disinfecting a water storage tank."
5. **Speakable and voice:** short, conversational answers that include "in Pune" / "in Aurangabad" for voice queries ("Ok Google, water tank cleaning charges in Pune").
6. **Schema:** `FAQPage`, `Service` (with `offers`/`priceSpecification`), `BreadcrumbList`, `Organization`, `LocalBusiness`, `VideoObject` (for each video), `Article` with `author` on guides.
7. **A dedicated "Water Tank Cleaning – Questions & Answers" hub page** that collects the 30–50 most-asked questions, each answered in 2–3 sentences and linked to the deeper page.

### 5.3 Priority questions to own
- How often should a water tank be cleaned?
- What is the cost of water tank cleaning in Pune / Aurangabad?
- How much does it cost to clean a 1000 / 5000 / 10000 litre tank?
- How long does water tank cleaning take?
- Which chemical is used to clean a water tank?
- Can I clean my water tank myself?
- What is mechanized (6-stage) water tank cleaning?
- How do I know if my water tank needs cleaning?
- Is water tank cleaning mandatory for housing societies?
- What is the difference between RCC and Sintex tank cleaning?

---

## 6. GEO: Generative Engine Optimization (ChatGPT, Gemini, Google AI Overviews, Perplexity, Copilot)

**How these systems choose sources:** they retrieve pages from a search index (Google for Gemini and AI Overviews; Bing plus their own crawlers for ChatGPT search and Copilot; their own index for Perplexity). They favour sources that are clearly structured, consistent and corroborated by third parties. A business that appears the same way on its website, GBP, Justdial, Facebook and in news or forum mentions is much more likely to be recommended.

### 6.1 Action list
1. **Fix entity consistency first.** One name, one phone per branch and one address format (§3.2). Conflicting phone numbers make AI tools unsure which number to give, or they skip the business.
2. **Allow AI crawlers.** The current `robots.txt` (`Allow: /`) already allows them. Keep it that way, and don't block `GPTBot`, `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `ClaudeBot`, `Google-Extended`, `Bingbot` or `Applebot`.
3. **Get indexed in Bing.** Submit the sitemap in Bing Webmaster Tools and claim Bing Places, because ChatGPT search relies heavily on Bing.
4. **Write clear, citable facts.** Add an "At a glance" fact block on the homepage and About page, e.g.:
   - Founded: 2014 · Branches: Pune (Kothrud), Chhatrapati Sambhajinagar (N-2 CIDCO)
   - Services: overhead, underground, society, commercial, industrial tank cleaning and disinfection
   - Price range: ₹500–₹2,500 for residential tanks up to 10,000 L
   - Tanks cleaned: 5,000+ · Customers: 2,000+ (only if verifiable)
   - Hours, phone, service areas
   LLMs readily pick up short factual statements like these.
5. **Build a strong About and author footprint.** The leadership names already exist (Omkar, Akash and Keshav More). Give them an About page with photos and roles, and link LinkedIn profiles via `sameAs` in the `Person` schema. Add an author box on guides.
6. **Earn third-party mentions.** These matter more for GEO than for classic SEO:
   - Reddit (r/pune, r/Aurangabad) and Quora: helpful, non-spammy answers to tank-cleaning questions, with disclosure
   - Local news and society newsletters (§7)
   - YouTube: process videos with full descriptions, chapters and the canonical NAP (YouTube is heavily used by Gemini and AI Overviews)
   - Justdial and Sulekha reviews (AI tools often cite these)
7. **Publish original data.** For example, a "Pune Water Tank Report 2027: average sludge levels found in 500 tanks we cleaned" with simple charts. Original statistics are among the most-cited content types in AI answers.
8. **Optional `llms.txt`.** A small Markdown file at the site root summarising the business and listing key URLs. It costs nothing to add, but no major AI engine has confirmed using it, so treat it as low priority.
9. **Monitor monthly.** Ask ChatGPT, Gemini, Perplexity and Copilot questions such as "best water tank cleaning service in Pune", "water tank cleaning in Aurangabad price" and "who cleans society water tanks in Wakad". Log whether Omkar is mentioned and which sources are cited, then target those sources.

---

## 7. Backlink Strategy

**Principle:** a few dozen **relevant local** links beat hundreds of generic ones. Avoid paid link packages, PBNs, link farms and "1000 backlinks for ₹999" offers. These risk a Google penalty.

### 7.1 Opportunities by type

| Category | Examples / targets | Effort | Value |
|---|---|---|---|
| **Citations with links** | Justdial, Sulekha, IndiaMART, TradeIndia, Bing Places, Apple, Yellow Pages India, Hotfrog, Foursquare | Low | Foundation |
| **Society ecosystem** | Housing society federations in Pune and CSN, society-management apps (MyGate, NoBrokerHood, ApnaComplex vendor listings), society newsletters and WhatsApp-group websites | Medium | ⭐ Very high (exact audience) |
| **Local business associations** | MCCIA (Pune), CMIA and MASSIA (Chhatrapati Sambhajinagar, strong for Waluj/Chikalthana MIDC industrial leads), local traders' associations, BNI chapters | Medium (membership fee) | High |
| **Local news / PR** | Pune Mirror, Punekar News, Lokmat, Sakal, Divya Marathi, Lokmat Times Aurangabad: pitch pre-monsoon water-hygiene tips, "dengue/jaundice season tank-cleaning advice", or a free society-cleaning drive | Medium | ⭐ High authority |
| **Supplier and partner links** | Water tank dealers (Sintex, Supreme and local dealers), plumbers, pest-control firms, water-purifier dealers, property-management companies, real-estate builders' maintenance teams: ask for a "recommended partners" link and offer reciprocal referrals | Medium | High relevance |
| **Community / CSR** | Free tank cleaning for a school, temple, anganwadi or old-age home, covered by local media and the institution's site | Medium | High (plus GBP photos) |
| **Content-led links** | The original-data report (§6.1), a printable "Society Water Tank Maintenance Checklist" PDF and a monsoon guide. Pitch them to society blogs, local bloggers and home-improvement sites. | High | High, long-term |
| **Guest posts** | Pune/Aurangabad home-improvement, real-estate and lifestyle blogs (real sites with real traffic only) | Medium | Medium |
| **Expert quotes** | Qwoted, Featured.com, journalists' requests on X/LinkedIn about water safety or monsoon hygiene | Low | Medium–High |
| **Video / social profiles** | YouTube channel links, Instagram bio, Facebook About, LinkedIn, Pinterest (before/after pins) | Low | Low SEO value, high GEO value |
| **Unlinked mentions** | Search for "Omkar Water Tank Cleaning" mentions without links and ask for a link | Low | Medium |

### 7.2 Anchor text and targets
- Send about 60% of links to the **homepage and city hubs** (brand anchors: "Omkar Water Tank Cleaning", URL anchors).
- Send about 30% to **priority area and service pages** (partial-match anchors: "water tank cleaning in Wakad").
- Send about 10% to **guides and data** (natural anchors).
- Keep exact-match anchors ("water tank cleaning pune") below 10% of the total.

### 7.3 Targets
- Months 1–3: 30–40 citations plus 5–10 local relationship links
- Months 4–6: 10–15 quality links (PR, associations, partners)
- Months 7–12: 2–4 quality links per month from content and PR

---

## 8. Implementation Roadmap

### Phase 0: Critical fixes and decisions (Week 1)
| Task | Owner |
|---|---|
| ☐ **Decide the official phone number(s)** and exact business name | Business owner |
| ☐ Fix the 4 broken canonicals | Developer |
| ☐ Upload `logo.png` and fix or remove the missing image references | Developer |
| ☐ Remove the `noscript.css` reference; remove `user-scalable=no` | Developer |
| ☐ Replace the 970 KB favicon | Developer |
| ☐ Set up Search Console (check coverage) and Bing Webmaster Tools; submit sitemaps | SEO |
| ☐ Fix the GBP name typo ("SERVISES"); align GBP phone and hours with the website | Business owner |
| ☐ Take a "before" baseline: GSC clicks and impressions, GBP calls, rank grid, AI-mention check | SEO |

### Phase 1: Redesign build (Weeks 2–6)
| Week | Deliverable |
|---|---|
| 2 | Design system plus Figma/HTML mockups: homepage, area page and guide page (desktop and mobile). Approval. |
| 3 | Set up the static site generator. Shared layouts: header, menu, footer, NAP, schema, CTA bar. |
| 4 | Migrate the homepage and the 3 hubs (content copied verbatim). Image optimisation pipeline (WebP/AVIF). |
| 5 | Migrate all ~110 area, service and guide pages (scripted, content unchanged). Fix internal linking and orphans. |
| 6 | QA: content-diff check against the old pages (no text lost), Lighthouse 90+ on mobile, accessibility check, schema validation (Rich Results Test, Schema Markup Validator), cross-device testing. **Launch** with the same URLs. Resubmit the sitemap. |

### Phase 2: On-page SEO and schema (Weeks 6–8)
- Rewrite the 120 titles and 116 meta descriptions to length (keyword-mapped per §2.2).
- Consolidate schema to two branch entities plus `Service` per area page (§3.4).
- Add `VideoObject`, `Article`/author and image sitemaps.
- Add "Quick answer" boxes on the top 20 pages (with approval).
- Add GA4 conversion events: call click, WhatsApp click, form submit (`generate_lead`).

### Phase 3: Local SEO and GBP (Weeks 2–12, running in parallel)
- Weeks 2–3: full GBP optimisation for both branches (§4.1–4.2).
- Weeks 2–6: build the 30–40 core citations (§3.3) with the identical NAP.
- From week 3: review-request process live (WhatsApp link plus QR card). Weekly photo uploads and 1–2 posts per week.
- Monthly: rank-grid tracking.

### Phase 4: Content expansion, AEO and GEO (Months 2–4)
- Create the 11 new pages from §2.4 (About, service pages, missing areas, cost-Aurangabad, AMC, guides).
- Add unique elements to the top 30 area pages (photos, recent-job notes, reviews) (§2.6).
- Publish the Q&A hub (§5.2.7).
- Add the "At a glance" fact block; set up the YouTube channel properly (descriptions, chapters, NAP).
- Start the monthly AI-visibility check (§6.1.9).

### Phase 5: Authority and backlinks (Months 3–12)
- Join MCCIA / CMIA / MASSIA (choose based on budget) and approach society federations.
- 1 PR pitch per month (pre-monsoon in April–May is the best window).
- Run a CSR cleaning drive and publish the case study.
- Publish the original-data report around month 6.
- Partner-link outreach to dealers, plumbers, pest-control firms and property managers.

### Phase 6: Measure and iterate (monthly, ongoing)
| KPI | Baseline (Week 1) | 3-month target | 12-month target |
|---|---|---|---|
| Lighthouse mobile performance | measure | 90+ | 90+ |
| GSC organic clicks per month | measure | +30% | +150% |
| Keywords in top 10 (GSC) | measure | +25% | +100% |
| Local Pack presence for "water tank cleaning" (rank-grid avg.) | measure | top 5 near branch | top 3 near branch |
| GBP calls + website clicks per month | measure | +30% | +100% |
| Google reviews (per branch) | current | +20 | +80 |
| Citations live with consistent NAP | ~5 | 35 | 50+ |
| Referring domains | measure | +15 | +50 |
| Mentioned in AI answers (of 10 test prompts) | measure | 2/10 | 5/10 |
| Leads (calls + WhatsApp + forms) | measure | +30% | +100% |

*Targets are directional. Actual results depend on competition, how fast reviews come in and how consistently the plan is executed.*

---

## Appendix A: Page-level issue list

| Issue | Pages |
|---|---|
| Canonical → non-existent URL | `apartments-near-in-phoenix-marketcity.html`, `water-tank-cleaning-clover-park-pune.html`, `water-tank-cleaning-fursungi1.html`, `water-tank-cleaning-sainikwadi.html` |
| Orphan (no inbound internal links) | `water-tank-cleaning-ambegaon-pathar.html`, `-fatima-nagar`, `-fursungi1`, `-gultekdi`, `-market-yard`, `-mukund-nagar`, `-salisbury-park` |
| Only 1 inbound link | `industrial-water-tank-cleaning.html`, `rcc-tank-plastic-tank.html`, `-amanora`, `-ambegaon-budruk`, `-anand-park`, `-chikhali`, `-dehu-road`, `-kalas`, `-kalewadi`, `-katraj`, `-keshav-nagar`, `-mahalunge`, `-mohammadwadi`, `-n-7-cidco`, `-n-10-cidco`, `-n-11-hudco` (and others) |
| Two H1 tags | `rcc-tank-plastic-tank.html` |
| Thin content | `why-water-tank-cleaning-is-important.html` (337 words) |
| Missing meta description / noindex needed | `thank-you.html` |
| Phone 8149985698 (all others use 7507669483) | `index.html`, `water-tank-cleaning-aurangabad.html`, `-chhatrapati-sambhajinagar`, `-garkheda`, `-n-1`…`-n-10-cidco`, `-n-11-hudco`, `-samarth-nagar`, `-thakare-nagar`, `-ulkanagari` |
| Longest titles (>100 characters) | All N-x CIDCO pages (104–126 characters), the 6 Viman Nagar property pages (98–108 characters) |
| Longest descriptions | `water-tank-cleaning-n-11-hudco.html` (327), `-kharadi` (287), `-n-10-cidco` (257) |

## Appendix B: Tools needed (mostly free)
Google Search Console · Bing Webmaster Tools · Google Analytics 4 · Google Keyword Planner · PageSpeed Insights / Lighthouse · Rich Results Test · Schema Markup Validator · Squoosh / Sharp (image compression) · a rank-grid tool (Local Falcon or BrightLocal, paid) · a backlink checker (Ahrefs Webmaster Tools, free for verified sites) · a citation-tracking spreadsheet.
