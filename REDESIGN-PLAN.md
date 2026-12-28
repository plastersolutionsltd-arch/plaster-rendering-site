# Site redesign plan — audit 28 Dec 2026

Chris asked (28 Dec): *"improvement redesign, lose things we don't need, repeated items and a general
upgrade… audit the site for design improvements, general upgrades and things we don't need or need to
improve and make a full plan."*

Everything below was **measured** on all 70 public pages (phone 390px and desktop 1280px), not guessed.
Scripts are in the session scratchpad (`audit/metrics.py`, `herobright.py`); the method is described at the
end so it can be re-run before and after.

---

## Timing — when to do it

The site was rewritten on 28 Dec and we are reading Google Search Console around **25 Jan 2027**, plus a
January core update is coming. A redesign shipped before that read would make the read meaningless.

**Recommendation:**
1. **Now:** only factual fixes (Phase 0). These are wrong text, not design.
2. **January:** build the redesign on a **preview link** (a Vercel preview of a separate branch, which is not
   the live site). Chris looks at the preview on his phone and says yes or no. A preview of the public
   website is safe to open: it has no login and no customer data.
3. **After the 25 Jan read:** ship it in the order below, one phase at a time, each one checked live.

---

## What the audit found (the numbers)

| What | Measured |
|---|---|
| Homepage length | **26 phone screens** (15.6 on desktop). One section alone ("Full-Service Plastering & Rendering") is 7.4 phone screens |
| Service pages | **21 phone screens on average**; plastering page 28.6, silicone 25.4, dry lining 25.2 |
| Area pages | 11 phone screens on average (these are fine) |
| Top menu | **17 different versions** across 70 pages. The gallery is called Gallery / Projects / Portfolio; the process page How We Apply / How We Work / How We Install / Our Process / Job Stages |
| Footer | 6 different versions. On a phone the main footer is **2.7 screens long** |
| Repeated selling points (homepage) | "no deposit" **18 times**, 5-year guarantee **18 times**, 25-year warranty **17 times** |
| Repeated stats bands | Plastering page shows the same 25+ / 5yr / 0% / 5★ band **twice**; pricing shows the same four facts as pills and again as a band right under them |
| Button wording | The plastering page alone uses **13 different labels** for "ask for a quote" (Get a Free Quote, Request Similar, Book a Visit, Get Itemised Quote, Get a Quote ↗, Free Quote →…). Site-wide 30+ |
| "Request Similar" buttons | 4–5 per service page, one under every project photo |
| Words repeated word-for-word on many pages | Footer tagline (60 pages), "No deposit. We'll come out, measure up…" (40 pages), the semi-detached price sentence (18 pages) |
| Areas list | The same area chips appear in the page body **and** in the footer on every area and service page |
| Phone screen taken by fixed bars | Top announcement bar 44px + header 81px + bottom Call/WhatsApp bar 69px = **194 of 844px (23%)** covered all the time |
| Tiny text | 2,377 bits of text at 10–11px and **652 at 7–9px** (tick marks, uppercase category labels). Readable floor is 12px |
| Logo | 40px tall; the tagline under "P&R" is about 5px and unreadable |
| Same header photo | `silicone-service.webp` is the top photo on **8 pages** (silicone, pricing, rendering cost, planning, winter, cleaning, pebbledash, comparison) |
| Two CSS systems | **13 pages** carry their own built-in styles and skip the shared stylesheet (get-quote, pricing, about, how-we-apply, the cost and guide pages, privacy, thank-you). A change to the shared look misses them; this has caused 3 bugs already |
| Unused images | **49 image files (6 MB)** in the repo that no page uses |
| Heaviest pages (phone) | Sandygate case study **5.9 MB**, homepage 1.2 MB, plastering 1.0 MB. Area pages are light (~250 KB) |
| Quote page | 12 phone screens; the form has **9 required fields** including full address *and* postcode, property type and timeline. Below the form: reviews, gallery, FAQ, "Why choose us", a "Ready to transform your property?" banner with a "Back to Form" button, logos |
| Pages with no photo header | projects, FAQ, about, get-quote, privacy, thank-you are dark on purpose; fine |
| JavaScript errors | 0. Broken images 0. Sideways images 0 (after 28 Dec fixes) |

---

## Phase 0 — wrong text, fix now (not design)

**Done 28 Dec, waiting to be pushed live** (the push was held for Chris's OK):
- **Quote page had 4 reviews that were never real**: "Sarah Mitchell", "Michael Thompson (Derbyshire)",
  "Emma Rodriguez", "David Wilson". They came with the page template in March 2026 and are in neither
  reviews-source file. Fake reviews are banned outright in UK consumer law (DMCC Act, in force April 2025),
  and they break the site's own rule (HANDOVER trap 5). Replaced with 4 real Google reviews, **word for word
  from reviews-source.md** (Andy Hartley, Paul S, Gary Mason, David Mclean), checked by script.
- Same page: "Over 200 customers", "200+ Happy Customers", "since 2015" (the business is 25+ years / est. 2012)
  and "Sheffield's leading specialists" ×2 removed. FAQ promised "quotes within 24 business hours"; now says
  we get back within 24 hours to arrange the visit, then send the itemised quote (Chris, 28 Dec).
- Brand logos now labelled by name. **Chris confirmed 28 Dec: approved for Mapei and Johnstone's as well as
  K-Rend, Ecorend, Weber and Baumit** — six brands.
- Homepage "View All 58 Projects" → 57 (gallery is 57 since the duplicate was removed).

**Still to do in Phase 0 (small):**
- Homepage accreditation strip shows only K-Rend, Ecorend, Weber, Baumit: add **Mapei and Johnstone's**
  (logo files exist: `images/brands/silicone-render-brand-logo.webp` = Mapei,
  `ewi-manufacturer-logo.webp` = Johnstone's).
- Check with Chris: silicone page heading **"The Gold Standard for Sheffield."** and **"50+ Colours
  Available."** — both are claims nobody has confirmed (similar ones were removed elsewhere on 5 Nov/28 Dec).
- Review count: some pages say **120**, others **100+**. Pick one (120 is what's on the listing today).

---

## Phase 1 — one of everything (consistency)

The cheapest big upgrade: make every page feel like the same site.

1. **One top menu on all 70 pages.** Proposed, with plastering first because that's what we're trying to rank:
   **Plastering · Rendering · Prices · Our Work · Reviews · About · [Get a free quote]**
   (Plastering and Rendering open a short list of their services; FAQ and How We Apply move to the footer.)
2. **One footer**, compact: phone, email, hours, 6 service links, "All areas" link, accreditations,
   legal line. On a phone the link lists fold up. Target: under 1 phone screen (now 2.7).
3. **Two button labels, everywhere:** "Get a free quote" and "Call 07595 399525" (plus the WhatsApp button
   on the phone bar, which is tracked in GA4 — keep it). Remove all "Request Similar" buttons under photos.
4. **One stylesheet.** Move the 13 self-contained pages onto the shared `app.css`. Ends the "two CSS paths"
   trap for good and makes every later design change one edit instead of fourteen.
5. **One trust row per page** (no deposit · 5-yr guarantee · up to 25-yr warranty · 5.0 from 120 reviews),
   shown once, near the top. Delete the second stats band on plastering, the pills-plus-band double on
   pricing, and the repeats through the page copy (homepage goes from 18 "no deposit" mentions to ~3).

## Phase 2 — lose what we don't need (length)

| Page | Now | Plan |
|---|---|---|
| Homepage | 26 phone screens | **~10.** Hero → trust row → 6 service tiles (one line + "from £") → recent jobs (photos) → 3 reviews → areas (one line + link) → 6 FAQs → contact. Remove the 7-screen price-card block (Strengths / Limitations / Best for — that's what the Pricing page is for), the second services list, the long "About" text wall (move to /about), the "Worked with us? Leave a review" box (a small link in the footer instead). Keep the Quick Answer box (it is there for ChatGPT/AI search). |
| Service pages (11) | 12–29 screens | **~12.** Keep: hero, reviews near the top, what it is, real jobs, prices, process (one short list, not an accordion), 6–8 FAQs, quote. Remove: second stats band, "See the difference" if it repeats the projects photos, accordions that hide one line each, the areas chip wall (one sentence + link). FAQs: 16 → 8 on plastering (the others move to /faq). |
| Quote page | 12 screens, 9 required fields | **Form first, 3 screens.** Required: name, phone, postcode, what's the job. Optional: email, photos, description. Then 3 real reviews and the phone number. Remove the gallery, the FAQ (3 short ones max), "Why choose us", and the "Ready to transform your property? / Back to Form" banner. ⚠ Before changing fields, check the website-enquiry pipeline into PlasterFlow (Formspree + Supabase function) still receives every field it needs — see the SaaS memory "Website enquiries → Enquiry tab". Never send a real test submission without telling Chris. |
| Pricing | 13 screens | Drop the duplicate pills/band; keep tables + calculator. |
| Area pages (41) | 11 screens | Light touch: remove the repeated area chip wall (footer link covers it), keep the local copy written 28 Dec. Do **not** rewrite again before the January read. |
| Repo | 49 unused images, 6 MB | Delete from the site (git history keeps them). |

## Phase 3 — the look (general upgrade)

Same brand — black and green, Outfit + Inter fonts — but calmer and easier to read. Built as a
**preview of the homepage first**; Chris says yes/no before it rolls to other pages.

1. **Colour with a job.** The bright `#00FF00` green is currently on everything: headings, labels, ticks,
   stars, links, buttons, glows. Use it only for the main button and key numbers; headings white;
   small labels a softer green; links underlined white. Fewer green glow gradients between sections.
2. **Readable text.** Nothing under 12px; body 16px on phone; uppercase spaced-out labels only for section
   tags, not for categories and ticks (652 bits of text are 7–9px today).
3. **Bigger real photos, fewer dark boxes.** Job photos full-width on phone with a one-line caption, instead of
   cards inside cards. Each guide page gets its own header photo (8 pages share one now).
4. **Phone screen back.** Drop the top announcement bar ("Indoor plastering all winter" is seasonal anyway —
   move it into the hero line in winter), shrink the header to ~60px once you scroll. Keep the bottom
   Call/WhatsApp bar. Screen covered: 23% → ~15%.
5. **Logo.** Use the logo without the tiny tagline in the header (it can't be read at 40px), keep the full logo
   in the footer.
6. **Speed.** Sandygate case study 5.9 MB → serve the phone-size photos on phones (they already exist as
   `-m.webp` for most); target under 1.5 MB on every page.

## Phase 4 — checks before each phase ships

Measured, the same way as this audit (re-run the scripts before and after):
- all 70 pages: 0 broken / squashed / sideways images, 0 JS errors, no sideways scroll at 390 and 1280;
- header brightness by rendered pixels (not by markup — see the 28 Dec handover trap), text contrast ≥ 4.5:1;
- no text under 12px; every page has the one menu, one footer, two button labels;
- FAQ visible text = FAQ schema; review cards = reviews-source.md word for word; prices unchanged;
- internal links: count before = after (no page loses its links);
- page length per page type within the targets above;
- live check after each push (curl + browser), and the date rule (design changes don't bump dateModified).

---

## Decisions for Chris (only these)

1. **Push Phase 0 now?** (quote page reviews/claims, homepage 58 → 57). Everything else waits.
2. **Timing:** build on a preview link in January, ship after the 25 Jan read — yes?
3. **Menu:** Plastering · Rendering · Prices · Our Work · Reviews · About · Get a free quote — OK, or anything to add/drop?
4. **Quote form:** cut to name, phone, postcode, what's the job (+ optional photos)? He gets fewer details up
   front but more people finish the form.
5. **"The Gold Standard for Sheffield" and "50+ colours"** on the silicone page: true, or remove?
6. **Review count:** 120 everywhere?

---

## How the audit was run (for repeating it)

- Local preview: `python3 -m http.server 8765` in the repo.
- `metrics.py`: for every page at 390 and 1280 — page height in screens, every top-level section and its height,
  nav labels, footer text, all quote/call button labels, counts of repeated phrases, text under 12px,
  paragraphs, requested files and their sizes, JS errors. Duplicate paragraphs = same text on 4+ pages.
- `herobright.py`: brightness of the rendered first screen with text made transparent (catches CSS-background
  heroes that an `<img>`-based check skips).
- Full-page phone screenshots (scroll first so lazy images load, reveal animations forced visible),
  laid out as contact sheets and looked at page by page.
- Reviews: every review name on the site (schema + visible cards) checked against `reviews-source.md` and
  `offsite-reviews-source.md`.
