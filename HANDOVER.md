# plaster-rendering-site — handover

Live site for P&R Solutions: **plasterandrenderingsolutions.co.uk**
Static HTML on Vercel, auto-deploys from `main`. 66 HTML files at the repo root,
61 public pages + 5 noindex. No build step for the pages themselves.

> This file is excluded from the deploy by the `*.md` rule in `.vercelignore`.
> Check that rule still holds before adding any doc to the repo root.

---

## Keep the laptop awake while we work, let it sleep when the task is done (Chris, 15 Oct, 8 Nov, 13 Nov, 28 Dec)

Chris, 28 Dec: *"keep awake laptop when we are working sleep when we finish a task"*. Same rule as the SaaS repo HANDOVER.md.

- **Start of real work in a turn:** keep the Mac and screen awake, tied to a marker, with a 2-hour safety cap:
  `M=<scratchpad>/awake.done; rm -f $M; nohup caffeinate -dimsu sh -c "end=\$((\$(date +%s)+7200)); until [ -f $M ] || [ \$(date +%s) -ge \$end ]; do sleep 5; done" >/dev/null 2>&1 &`
- **Long session:** before long steps, check `pgrep -fl "caffeinate -dimsu"` and re-arm if the 2h cap ran out.
- **Task finished and I'm handing back to Chris:** `touch $M`, then `pgrep -fl caffeinate` must print nothing.
  A turn that ends with a push or check still running in the background is NOT finished: keep it on.
- Never a bare timed `caffeinate -t`: one left over from an earlier session once kept the Mac awake for hours.

---

## The traps. Read these before touching anything.

### 1. Caching: `immutable` without a hashed filename strands people for a year
`/app.*.css` and `/fonts/` are served `max-age=31536000, immutable`. That header
promises the bytes at that URL will never change.

- **`app.css` is content-hashed** (`app.212d8511.css`). If you edit it, rename it with a
  fresh hash and update the `href` on all 55 pages, or returning visitors keep the old
  stylesheet. This caused a real regression on 8 Aug: the font move put `@font-face` in
  app.css while the HTML dropped its Google Fonts link, so returning visitors got no
  webfonts at all.
- **`/images/` is deliberately NOT immutable** — one day plus a week of
  stale-while-revalidate — because those filenames are not hashed and images do get
  replaced. 72 assets were swapped in place between May and August under the old
  immutable header and never reached anyone who had already visited.
- **Replacing an image in place does nothing for existing visitors.** Content-hash the
  name (`greenhill-matt-monocouche.c1f2f27c.webp`) or the change is invisible. Verifying
  with `curl` proves only what the origin sends, not what a browser shows.
- HTML pages are `max-age=0, must-revalidate`, so page edits always propagate. Fine.

### 2. Every new page needs its own `vercel.json` rewrite
There is no catch-all clean-URL rule. A page without a rewrite entry 404s in production
even though it exists. Add to `rewrites`, add to `sitemap.xml`, and give it inbound links
from related pages — Beighton and Meersbrook sat unindexed for months on 5–7 links.

### 3. Fonts are self-hosted. Do not reintroduce Google Fonts.
`/fonts/outfit-var.woff2` and `/fonts/inter-var.woff2` (81KB total, variable, one file per
family). They are preloaded in the HTML `<head>` and declared `@font-face` in app.css.
Loading them from fonts.googleapis.com with `display=swap` was **100% of this site's CLS** —
blocking fonts dropped it from 0.15/0.168 to exactly 0. Metric-matched fallback faces do
**not** work as a substitute: Chrome will not resolve `src: local("Arial")`.

### 4. `app.css` is a PRECOMPILED Tailwind build
It contains only the utilities already in use. `text-white/50` and `/75` exist; `/80`,
`/85`, `/40` do not, and an unused opacity utility renders as **no colour at all**,
silently. Set such colours inline instead.

### 5. Reviews: verbatim, visible, and only real ones
- `reviews-source.md` holds the 98 captured Google reviews. **Nothing goes on the site
  that is not in there.** Three invented testimonials were removed from dry-lining on
  8 Aug; publishing untraceable reviews is a civil offence under the DMCC Act.
- Publish **verbatim** — never fix spelling or grammar. The visible quote and the JSON-LD
  `reviewBody` must match each other *and* the original.
- Every review in markup must be **visible on that page**. Google requires it; seven pages
  were breaching this.
- **Never hand-edit the review count.** `python3 sync-reviews.py 108` sets it everywhere;
  `--check` reports drift. It had drifted to three different numbers across the site.

### 6. Batch edits
Use Python, not perl/sed — perl in byte mode double-encodes UTF-8 into mojibake. HTML
entities are **not** decoded inside a `<script type="application/ld+json">` block, so use a
literal `&` there and `&amp;` in the visible HTML. When sweeping a value, check for format
variants: a 28 Jul update missed 4 pages because they used `"reviewCount":"104"` with no
space after the colon.

---

### 7. The quote form (`get-quote.html`) sends in the background. Keep it that way.
Since 10 Nov 2026 (commit fba7ed9) the form does NOT do a full-page POST to Formspree. It sends with `fetch`
(`Accept: application/json`) and then goes to our own `/thank-you`. Why:
- Formspree's free plan **ignores `_next`**, so a plain POST showed Formspree's own grey "Thanks!" page and our
  thank-you page was never seen.
- Going back from that page, iPhone Safari's back cache restored a greyed-out **"Sending…"** button. A customer
  (Chris Hardacre, 10 Nov) WhatsApp'd that the form "got stuck on sending" although it had arrived.
- Formspree shows "Thanks!" **even when it spam-drops a submission** (a test worded "automated check" never
  arrived). Its Thanks page is not proof of delivery.

Each enquiry now reaches Chris three ways: Formspree email, **Formspree WhatsApp alert** (switched on 10 Nov for
the "Quote Responses" form, to +447595399525), and a copy into PlasterFlow (`website-enquiry` function, sent in
parallel, 2.5 s cap). On a failure or a 20 s timeout the form shows the phone number and WhatsApp and the button
comes back. A `pageshow` handler resets the button. Old browsers fall back to the plain POST.

**Testing it:** intercept BOTH `^https://formspree\.io/` and `functions\.supabase\.co`, and block
google-analytics. A loose `/formspree\.io/` regex also matches GA's collect URL, and an unblocked local run logs
localhost visits in GA4. Never send a real submission without telling Chris: it emails him (and, unintercepted,
adds a job to his live PlasterFlow account).

## 28 Dec 2026 (late) — redesign audit → `REDESIGN-PLAN.md`; quote page had 4 FAKE reviews

Chris asked for a design audit + full plan ("lose things we don't need, repeated items, general upgrade").
**The plan is `REDESIGN-PLAN.md` (repo root, not deployed).** Agreed timing to propose: Phase 0 factual fixes now;
build the redesign on a Vercel PREVIEW branch in January; ship only after the ~25 Jan GSC read.

- ⛔ **`get-quote.html` carried 4 invented testimonials** (Sarah Mitchell, Michael Thompson "Derbyshire", Emma
  Rodriguez, David Wilson) from the March 2026 template, plus "200+ customers", "since 2015", "leading specialists"
  and a "quotes within 24 business hours" FAQ. Replaced with 4 verbatim reviews from reviews-source.md (Andy Hartley,
  Paul S, Gary Mason, David Mclean), claims removed. Every other review name on the site matched the source files.
  **Self-contained pages (13) were never in the review/claims sweeps — check them first next time.**
- Chris 28 Dec: **approved applicator for Mapei and Johnstone's too** (six brands with K-Rend, Ecorend, Weber,
  Baumit). Mapei = `images/brands/silicone-render-brand-logo.webp`, Johnstone's = `ewi-manufacturer-logo.webp`.
  Homepage strip still lacks those two (Phase 0 to-do).
- Homepage "View All 58 Projects" → 57.
- These three edits were made locally; the push waited for Chris's OK (check `git log origin/main..` / `git status`).

## 28 Dec 2026 — whole site rewritten plain, photo + caption audit, pricing hero fixed. NOW: STOP until ~25 Jan 2027

**Decision with Chris: no more site edits until the GSC read around 25 Jan 2027** (and after the January core
update), except adding new real jobs from his photos. He said 28 Dec: *"we are happy with the site now"*.
Day-by-day detail is in `seo-ranking-tracker.md` (entries "✍", "🖼 28 Dec 2026").

**What went live 28 Dec** (commits 328e8c5 … 13d66bc, then the pricing hero):
- Plain rewrite of 11 service pages, homepage, rendering page, all 41 area pages, FAQ, how-we-apply, pricing,
  rendering-cost, both case studies, the comparison page. Prices = Ecorend (mono from £70/m², full silicone
  £95/m², "other brands may differ"); **£250 minimum on any plastering job** (his day rate); footer tagline
  changed; "written quote within 24 hours" removed, "we'll get back to you within 24 hours" KEPT (Chris confirmed).
- Photo + caption audit: CHAS badge is the real CHAS logo (was SafeContractor art); Doncaster gone site-wide
  (footers, homepage FAQ/schema, dry-lining, sand-cement schema); 4 sideways photos upright; house numbers
  113/74/46/118/39 + a car plate blurred into new files and the **13 unblurred originals deleted** (404 live,
  still in git history); ~20 area-hero captions corrected by matching every photo to its source file by image
  hash; gallery rewritten (57 entries, filter counts 57/17/14/8/16/2); sitemap `<image:image>` entries (48)
  rebuilt from what each page actually shows. Brands confirmed by Chris: Firth Park = Baumit, Stannington = Ecorend.
- Pricing hero (Chris spotted it, screenshot 28 Dec): photo was `opacity:0.15` under a 90% black overlay since
  March → `opacity:0.9`, phone overlay .86/.72/.66 → .78/.62/.56. Band brightness 12 → 42 desktop / 45 phone
  (service pages sit 40–45). Smallest text contrast measured after: 5.0:1 desktop, 5.1:1 phone (need 4.5).

**Traps found 28 Dec — read before the next image or caption job:**
1. **The hero-darkness check only saw `<img>` heroes.** `pricing.html` paints its photo as a CSS
   `background-image` on `.hero-bg-img`, so both the 18 Sep audit and the 28 Dec one skipped it without saying
   so, and it sat at 15% for nine months. Measure the **rendered** first screen of every page with text made
   transparent, whatever builds the hero (scratchpad `herobright.py` did this: 70 pages, pricing 12 vs 34–71).
   Pages with NO photo (projects, faq, about, get-quote, privacy, thank-you: 8–26) are dark by design.
2. **A CSS transform can undo a photo fix.** sand-cement had `.hero-img{transform:rotate(90deg) scale(1.85)}`
   to stand the old sideways photo up; once the file was made upright, the rule turned it sideways again on every
   screen. After replacing any image, scan computed transforms. Only other rotation now: a deliberate −3° on
   `sandygate-silicone2` (straightens a leaning shot).
3. **Captions aren't only in `alt`.** Body text points at photos: "the photo above is monocouche we did in X",
   "the review above". Four of these were wrong (Millhouses was Fulwood, Worrall was Dronfield, Totley was the
   S17 case-study bungalow itself, two "review above" sat above nothing). Grep body text for
   `photo above|pictured|review above|this house` after any photo swap.
4. `sync-dates.py --check` false positives are now **5**: planning-permission, render-cleaning,
   render-over-pebbledash, rendering-in-winter, **sand-cement** (hero swap + CSS fix, not new content). Rule
   stands: an image/alt/≤4-line edit is not a content update, do not bump dates for it.

**Open for Chris (not blocking, ask only if he raises them):** render-repair "stripped and replaced" card stories
real?; Chesterfield gallery Ecorend Light Buff or Baumit?; pebbledash before + basecoat same house?; Ecclesall
over pebbledash?; area3/4/5 plastering photo locations; other brand chips on service-page cards. Held until after
the January read: homepage trim, filler bullets, 120 vs "100+" review counts, logo tagline.

## 16 Dec 2026 — the .com "Not found (404)" email: old Wix URLs; 12 redirects added

Google Search Console emailed on 14 Dec: "New reason preventing your pages from being indexed — Not found (404)" for
**plasterandrenderingsolutions.com** (the old domain, change of address filed 18 Jul), NOT the .co.uk. The email does
not list URLs. The .com 308s every path to the same path on the .co.uk (catch-all `/:path*`), so any old .com URL
without its own rule lands on a .co.uk 404.
- **Old URL list from the Wayback Machine** (CDX, 75 captures). Tested every path live. 7 real old pages were 404ing:
  `/quote` + `/blank-page` (both were the old "Get a quote" page) → `/get-quote`; `/services-3` ("Machine vs hand
  applying") → `/how-we-apply`; `/services/silicone` + `/services/siliconerenders` (silicone pages, live into Jan–Feb
  2026) → `/silicone-render-sheffield`; `/blog` ("All Posts", same as the existing `/post/*` rule) → `/`. Each with and
  without a trailing slash = **12 host rules in `vercel.json`, before the `/:path*` catch-all** (first match wins).
- **Left 404 on purpose:** `/feed/` (a 114-byte empty capture) and ~50 Wix image-CDN scraps (`/h_140`, `/q_80`,
  `/quality_auto/…~mv2.jpeg`, `/enc_auto/…`, `/usm_…`, `/media/emptystate…svg`). They were never pages; 404 is correct
  and costs nothing.
- **The .co.uk is clean** (crawled 16 Dec): 68/68 sitemap URLs 200, all self-canonical, no noindex, 267 internal link
  targets, 0 broken (filenames with spaces need `%20` in a checker or they false-flag).
- ⚠ Not verified: which URLs GSC actually lists. Only the .com property's Pages → "Not found (404)" export shows that.
  If it lists anything not covered above, map it the same way (look it up on the Wayback Machine first, don't guess).
- These are .com-only host rules: no .co.uk page, copy or canonical changes, so they don't touch the core-update freeze.

Also read 16 Dec: GSC Oct/Nov monthly emails + GBP November report → `seo-ranking-tracker.md` (GSC Monthly Snapshot,
"📊 November 2026 — GBP performance"). The **December 2026 core update had NOT started** by 15 Dec (secondary trackers;
check Google's Search Status Dashboard). A **spam update ran 8–9 Dec**, overlapping the GBP services test read window.
✅ GBP services-removal test READ 16 Dec (`seo-ranking-tracker.md` "🧪 16 Dec 2026"): render searches came back at
pack positions (3.9 → 12 impr/day, pos ~2) but total listing impressions did not (49 → 43/day; likely December).
Verdict partial; services stay OFF; no further GBP edits until the December core update has run and been read.

**December so far (1–14 Dec) vs before — worse on what brings work** (Chris asked 16 Dec):

| | Oct | Nov | Dec 1–14 |
|---|---|---|---|
| Listing shown per day (gbp filter) | 89 | 100 | 44 |
| Listing → site clicks | 40 (25 days) | 47 | 7 |
| Website quote forms (Formspree emails) | ~10 | ~8 (10 Nov evening ones were tests) | 2 (Reanna 4 Dec, Mulualem 10 Dec) |

Whole-site impressions are UP (~400–550/day in Dec vs ~250 Sep–Oct, read off Chris's GSC screenshot) but the service
pages sit ~50 since the November update, so they don't click. December calls/chat: wait for Google's GBP email (early Jan).

**"Is the plastering services harming render search?" (Chris, 16 Dec) — answer given:** NOT the original Plasterer
custom services — they were on the listing while render ranked 1.5–3 before 22 Nov. The suspect is the 22 Nov
Dry Wall Contractor batch of 9 (it went on → render dropped; came off 2 Dec → render returned). Which of the 9 can't
be told (added/removed together). Trade-off: plastering searches fell 15.6 → 8.9/day after removal (may be December).
**Plan agreed as advice, not yet decided by Chris:** keep the original plastering services; never re-add the drywall
batch; change nothing now; IF January shows plastering still weak, add back ONLY "Plastering" + "Plaster repair" (after
the December core update), then watch render for a week.

## 2 Dec 2026 — monthly checks: core update read, GBP services test, indexing, GA4

Full numbers in `seo-ranking-tracker.md` ("📉 2 Dec 2026 — THE CORE UPDATE READ" + the GBP change log row).

**Core update read** (November 2026 core update, 10 Nov → completed 24 Nov per Google's dashboard). Exports in
~/Downloads `…Performance-on-Search-2026-12-02.zip` (whole site 25 Nov–1 Dec), `(1)` (Page contains
`utm_campaign=gbp`, same week), `(2)` (gbp filter, 3 months, daily Chart.csv); baseline `…2026-11-21 (2).zip`
(31 Oct–9 Nov). ⚠ The GBP filter is `utm_campaign=gbp`, NOT `utm_source=gbp` (the link is
`/?utm_source=google&utm_medium=organic&utm_campaign=gbp`). GSC compare files kept a stray 31 May–30 Aug 2nd range —
ignore those columns; a single-range export is needed to get Chart.csv.
- **Organic: the general service pages fell, the specific pages rose.** /rendering-sheffield 23 → 55, silicone 25 → 54,
  monocouche 24 → 51, EWI 30 → 50, plastering 13 → 24.5, homepage 17.5 → 33.5; same-query +23 places worse; clicks
  3.7 → 2.4/day (part of the baseline is SEJ's reported 31 Oct–2 Nov bot-click spike — positions unaffected).
  Rose: **Norton 43 → 11**, Rotherham, lath and plaster, silicone-vs-monocouche.
- **The Maps listing lost RENDER searches from 22 Nov, not during the update.** Daily listing impressions 88–166
  (pos ~3) right through 10–21 Nov; 63 on 22 Nov, 26–57 since (pos ~5). Plastering pack held (plasterer sheffield
  2.8). 22 Nov = the day 9 predefined services went on under Dry Wall Contractor (+ chat link). Not a Sunday effect.
- **TEST STARTED 2 Dec ~21:55:** all 9 Dry Wall Contractor services removed (Ceiling repair, Drywall finishing,
  Drywall installation, Drywall repair, Insulation services, Plastering, Plaster repair, Stucco installation, Textured
  ceiling removal). Category kept (empty). Nothing else touched. ⏰ **Read 9–12 Dec**: gbp filter, last 28 days,
  Chart.csv + render queries; is TrueFinish still in the pack? Back in 3–5 days = services were the cause.
  Next test after that (not before): services under **Stucco contractor**, which has none.
- **Google pre-announced a December 2026 core update** (24 Nov, no date, "not imminent"). ⛔ No site copy or GBP edits
  while it rolls out; re-run the comparison ~1 week after it completes (likely January).
- **Deep research** (agencies' response to the update + GBP services): `/Users/gloves/reports/Core update and GBP
  services drop.md`, notes in `/Users/gloves/research_notes/Core update and GBP services drop/`. Main points: no
  recovery case study exists for trades sites; don't delete/merge/redirect pages, don't touch pages that rose, don't add
  suburb pages; check who now holds page 1 (UK directories own trade + Sheffield results); improve city pages one at a
  time with first-hand jobs/photos/prices AFTER December. ⚠ The report wrongly treats TrueFinish as new on 22 Nov — it
  has been there since Sep (first review 20 Sep), while P&R held pos 3 until 21 Nov. Ignore its "Rendering specialist"
  category idea unless it shows in the picker (the 2 Nov audit found nothing to add).
- **Indexing:** all 6 suburb pages rewritten 4 Nov (loxley, ecclesfield, southey, mosborough, crystal-peaks,
  woodseats) and /render-cleaning-sheffield are indexed (left "Crawled – not indexed", impressions 25 Nov–1 Dec).
  NEW on that list: **/lodge-moor-sheffield** (dropped ~14 Nov; 19 impr + 1 click in 3 months before) — Chris to
  Request indexing only, no copy edit until after December. /privacy on the list = fine.
- **GA4 November:** mobile_bar_whatsapp 8 (7 users), mobile_bar_call 5 (4 users); 429 users; form_start 19,
  form_submit 7, generate_lead 6. PlasterFlow shows 5 website enquiries created in November — asked Chris whether he
  got 7 Formspree emails.
- ⬜ Still open from the monthly list: ~~GBP Performance for November~~ ✅ 16 Dec; ~~the GSC monthly email figures for
  Oct + Nov~~ ✅ 16 Dec; Local Falcon grid re-run (after December);
  report TrueFinish (form); 9 free citations; chase Bing case 7109243851.

## 24 Nov 2026 — Craig Shepherd review published, count 120

Craig Shepherd, 5 stars, 24 Nov ("46 minutes ago" at 19:11 on the panel): hall, stairs and landing plastered. Verbatim from the
panel screenshot (the email cut it at "Very..."); line breaks joined, the panel's double space after "1st class." collapsed to
one so visible == `reviewBody`. Area Grenoside supplied by Chris (not in the text; Craig is not in PlasterFlow) → caption only.
Card + `Review` node on `grenoside-sheffield.html`, its 2nd after Gary Mason (newest first). Caption shortened to "Hall, stairs &
landing · Grenoside&nbsp;S35" — the longer one wrapped "S35" onto its own line at 390px. Count 120 read off the public Maps
listing (the reply modal hid the panel count) via `sync-reviews.py 120` (70 pages + llms.txt). Checked at 390/1280: schema ==
visible == panel, JSON-LD parses, no page errors, scrollWidth 390, G link 44px. A suburb page, so it doesn't touch the pages
the core-update read is measuring.

⛔ **`sync-dates.py` has no `--help`: ANY argument other than `--check` runs the WRITER.** On 24 Nov `--help` re-dated 7 pages.
Reverted the 6 false positives (index, rendering-sheffield, render-over-pebbledash, planning-permission, rendering-in-winter,
render-cleaning — the review-count-sweep bug above); grenoside `dateModified` + its sitemap `<lastmod>` set to 2026-11-24 together.
Those 6 will keep showing in `--check`; leave them.

## 21 Nov 2026 — Google November 2026 core update (10 Nov, rolling out)

Change freeze on site copy and GBP services until the read (~2 Dec, a week after the rollout completes). Checked
21 Nov: 68/68 sitemap URLs 200, self-canonical, no noindex; suburb-page similarity unchanged since 20 Sep (10.2%,
5-shingle Jaccard); one outlier pair, greenhill ↔ norton 61%. Read plan and windows in `seo-ranking-tracker.md`.

## 14 Nov 2026 — area-page semi estimate raised to £5,000–£7,500 (Chris's choice)

28 area pages said a typical semi "starts from around £2,000–£3,500" (some £2,000–4,000 / £2,500–4,500) for silicone
or monocouche — Chris: "them prices look low". He picked £5,000–£7,500 (the monocouche page's 3-bed semi figure) for
every area page; schema + visible both changed (56 figures). Beighton, Crystal Peaks, Halfway, Mosborough said EWI was
"higher — typically £4,500–£8,000 for a semi" → £8,000–£12,000 (the EWI page's 3-bed semi EPS figure). The house-size
tables on pricing + rendering-cost were still on £75 silicone: Silicone Enhanced cells recalculated at £80–85/m².
Then (Chris: "there low as well"): Abbeydale/Hillsborough/Millhouses → £3,500–£5,000 (the monocouche page's mid-terrace
figure); homepage/FAQ/silicone/render-repair semi £4,500–7,000 → £5,000–£7,500. Pricing's 3-bed semi £5,950–9,900
(area × m² rate) left as it is. Also caught silicone still at £75 where the page writes £ as an entity (&#163; /
&pound;): homepage "from £75" card + 2 FAQ lines, silicone page ×2, rendering table £75–120 → £80. ⚠ When changing a
price, search with entities DECODED (html.unescape) — a plain grep for £75 missed 6 of them.

## 14 Nov 2026 — prices aligned with the Google profile (Chris's figures)

Chris, 14 Nov: silicone 80, monocouche 70, insulation 110 — then chose: Silicone Enhanced **£80–85**/m² (Premium
Silicone £85–90 and acrylic £75 unchanged), full EWI **£110–150**/m² everywhere (the EWI page no longer quotes
board-only EPS £40–60 / PUR £70–90), ceiling skim **from £200** a room. Monocouche was already £70 on the site.
47+2 edits on 11 pages (pricing, rendering-cost, rendering, faq, index, silicone, silicone-vs-mono, s17 EWI, ewi,
ceiling, plastering-cost); "100m² detached silicone" £7,500–9,000 → £8,000–9,000; "silicone ~£5/m² dearer than mono"
→ £10. Pricing calculator option 75-85 → 80-85 (100 m² → £8,000–£8,500, checked). Left alone: suburb pages' whole-job
semi estimates, the semi ranges (£4,500–7,000), the 3 pre-existing schema/page wording drifts. ⬜ Chris changes the
GBP: Monocouche £65 → £70 (silicone £80, EWI £110, ceiling £200 already right there).

## 14 Nov 2026 — David Mclean review published, count 119

David Mclean, 5 stars, 14 Nov ("6 hours ago" on the panel): garage re-rendered, Ecclesfield (the area is in his own text).
Verbatim from the panel screenshot Chris sent (the two lines joined into one paragraph). Card + `Review` node on
`ecclesfield-sheffield.html` (its first review). Count 119 off the panel via `sync-reviews.py 119` (70 pages + llms.txt).
Chris replied to the review on GBP himself.

## Open TODOs (newest first — tick off here when done)

- [ ] **Video structured data (VideoObject) for the 3 videos.** Chris said keep it as a todo, 7 Nov 2026.
  Why: Google can't find the two YouTube players on our pages. They load only on tap (`src="about:blank"` + `data-src`), and Google's
  video guidance says "Don't rely on user actions (such as swiping, clicking, or typing) to load the video." The schema is the only
  way Google learns they're there. The mp4 is findable (a `<video><source>` plus, since 7 Nov, a `poster`).
  Expectation: neither page is a "watch page" (one video as the page's main purpose), so the best outcome is a video badge on the
  normal text/image result, NOT a video result. Don't build per-video watch pages for this (recommended against 7 Nov).
  | video | page | thumbnailUrl (stable) | embedUrl / contentUrl |
  |---|---|---|---|
  | Sandygate before & after `BiT_kvAQ6Ng` (Chris's channel) | /how-we-apply | /images/case-studies/sandygate-video-thumb.webp | https://www.youtube.com/embed/BiT_kvAQ6Ng |
  | Base coat `spraying-base.mp4` (13.9s, upright) | /how-we-apply | /images/case-studies/spraying-base-poster.webp | /images/case-studies/spraying-base.mp4 |
  | SR365 spraying `o4SN4Qq7v9g` (supplier's channel) | /rendering-in-winter-sheffield | https://i.ytimg.com/vi/o4SN4Qq7v9g/maxresdefault.jpg | https://www.youtube.com/embed/o4SN4Qq7v9g |
  Needs name, description, thumbnailUrl, uploadDate (+ duration). The YouTube upload dates and durations are NOT known yet; take them from
  YouTube, don't guess. The "1:07" on the Sandygate cover is unverified too. Use the same thumbnail URL as the cover/poster.
  Every description must match what the clip shows: base coat ≠ SR365 topcoat (see the 19 Sep SR365 note).
- [ ] **Ask Chris for the original SR365 clip** to upload to @PandRSheffield. On the supplier's channel it counts for them in Google/YouTube.
- [ ] ⏰ **After 18 Nov:** trim the repeated homepage copy (see "5 Nov 2026" below). ⛔ **HOLD until the December 2026
  core update has finished + been read** (the November read was done 2 Dec — see the 2 Dec entry above).
- [ ] ~~Rewrite Norton's 18 sentences shared with Greenhill~~ — ⛔ **CANCELLED 2 Dec unless Chris decides again:** Norton
  rose 43 → 11 in the core update and is now the best area page. Don't touch pages that rose.

## Routine checks

```bash
python3 sync-reviews.py 108 --check     # review count drift
curl -sI <url> | grep -i cache-control  # confirm what a browser will actually cache
```

Titles: judge by **pixel width**, not character count. Google truncates near 600px at
Arial 20px. Character count flags ~55 pages that are perfectly fine.

---

## State as of 9 Aug 2026

Clean: 61/61 URLs 200 with no redirects, 123 JSON-LD blocks valid, 27 reviews all shown
verbatim, CLS 0, no broken links or images, no mojibake, review count 108 everywhere.

**Open, needs Chris:**
- Review requests that name the **product and the area** — zero of 98 reviews say
  "monocouche", which is why that keyword sits out of the Map Pack while MAC Rendering
  holds it. This is the single biggest lever and nothing on the site substitutes for it.
- Weber approved-applicator form, parked until the membership renewal.
- Map Pack re-check 1 Sep, **from the same location each month** or the suburb numbers
  are not comparable.
- 57 rows in `reviews-source.md` are still truncated by Google's own panel.

**Open, small:**
- ~24 controls under 44px that need header layout changes.
- `business-card-preview`, `logo-preview`, `case-study-template` have real defects
  (overflow, broken placeholders) but are noindex and 404 in production. Deletable.
- `~/Projects/PR-Logos-00FF00/` is not under version control.


## Known cosmetic issue: broomhill-sheffield overflows 10px at 390px

Not fixed, deliberately. Diagnosed 24 Aug 2026 so nobody re-investigates from scratch:

- Isolated by hiding sections in turn: the culprit is the **final "Other Areas We Cover"
  / CTA section**. Hiding it takes scrollWidth 400 -> 390. Hiding any other section only
  gets to 393, so there are minor secondary contributors too.
- **Ruled out:** unbalanced tags (a/div/section/p all balance), wrong declared image
  dimensions (`s10-monocouche1.webp` really is 1920x1579 as declared), a long unbreakable
  word, and a missing `-m` variant.
- Measuring inside that section is awkward because everything is `.reveal` (opacity/
  visibility 0) until scrolled, so widths read as 0. Force `.reveal.visible` first.
- Note `innerText` on those anchors concatenates a CSS-uppercased label, which makes a
  button look like it wraps a whole block. It does not.

It is 10px on 1 page of 64. Do NOT paper over it with `overflow-x:hidden` — that masks
real overflow everywhere else and breaks position:sticky.


## State as of 25 Aug 2026

- **110 Google reviews, 5.0.** Change it only with `python3 sync-reviews.py <n>` using the
  number from the GBP panel — it sweeps all 66 pages, the `/projects` stat tile and
  `llms.txt`. Never derive it by adding one.
- `python3 sync-dates.py` sets each page's `dateModified` **and its `sitemap.xml`
  `<lastmod>`** from its last **substantive** git commit (review-count-only commits are
  skipped, because bumping every date is date-spoofing). Run it AFTER committing content
  changes, then commit the dates. `--check` reports drift and writes nothing.
  **Both halves used to drift apart:** on 25 Aug 2026 every page was honest while **60 of 64
  sitemap entries still claimed 2026-08-06 and the homepage claimed 2026-06-23** — the
  stalest entry on the site was the most important page. `<lastmod>` is a crawl-scheduling
  signal, so understating it tells Google not to re-crawl. Do not hand-edit either one.
- Three pages added 24 Aug: `/render-over-pebbledash-sheffield`,
  `/planning-permission-render-sheffield`, `/rendering-in-winter-sheffield`. All unproven.

### Building a new page — the checklist that stops the known faults

1. Clone the `silicone-render-vs-monocouche` shell (head, `<style>`, nav, footer) so the
   design cannot drift.
2. **Check every CSS class you used exists in that inline stylesheet.** 20 of 45 did not on
   the first attempt and would have rendered as nothing. **This cuts both ways: the shell is
   self-contained and does NOT link app.css, so a class like `.tap44-btn` that is only
   defined in app.css does nothing on your new page.** On 25 Aug this left 12 links at 39px
   on `planning-permission-render-sheffield`, carrying the very class that exists to
   guarantee 44px. Measure the control in a browser; grep proves nothing here.
3. Copy `id="heroImg"` onto the hero `<img>` — a script references it and throws otherwise.
4. Add the `vercel.json` rewrite **or the clean URL 404s**, plus the sitemap entry.
5. Add inbound links. A page with none is orphaned.
6. Measure the `<title>` in **pixels**, not characters. Google truncates near 600px.
7. Render it and check: JS errors, accordion opens, 0px overflow at 390px, no mojibake.
8. **Mobile contact bar:** a cloned page inherits it, but check the `MOBILE-CONTACT-BAR v1` block sits
   just before `</body>` (`grep -L MOBILE-CONTACT-BAR *.html` should list only the 3 dev previews).

### Editing an FAQ — this has bitten twice

Update the **JSON-LD and the visible copy**, then verify the schema text appears verbatim in
the rendered page. The visible version wraps its first sentence in `<strong>` and uses HTML
entities, so a plain-text replace updates the schema and silently misses the page.

### FAQ schema — done 25 Aug 2026

413 FAQ questions across the site, **0 with a question that is not on the page** (was 30),
answer drift 77 → 17. Fixed by realigning 21 questions and 62 answers to the **visible copy**
(the page is the source of truth — the visible wording gets improved over time and the schema
never follows), and removing 9 schema questions that had no visible counterpart at all.

The 17 remaining drifts are wording-only and were deliberately left. **When auditing this,
normalise entities, curly quotes and dashes before comparing** — exact string comparison
reports drift that does not exist.

### Alt text — audited 25 Aug 2026

355 images, 0 missing alt, 0 empty, 0 repeating the town name. Nine alt texts are over 125
chars on purpose because they are genuinely descriptive. **Do not trim those to hit a number.**

### The 10 self-contained pages — the standing blind spot

These do **not** link `app.css`, so every app.css fix silently misses them, and they are the
conversion cluster:

```
get-quote  pricing  about  how-we-apply  rendering-cost-sheffield  plastering-cost-sheffield
silicone-render-vs-monocouche  render-over-pebbledash-sheffield
planning-permission-render-sheffield  rendering-in-winter-sheffield
```

```bash
for f in *.html; do grep -q 'app\.[0-9a-f]\{8\}\.css' "$f" || echo "$f"; done
```

After any app.css rule change, and after building any new page, duplicate the rule into
these pages' own `<style>` blocks and **measure it in a browser on one of them**.

## State as of 8 Sep 2026

- **First Fulwood review published.** J Spencer, 5 star, 8 Sep, names silicone render *and*
  Fulwood unprompted. Live on `/fulwood-sheffield` as a visible card + `Review` node — that page
  had **zero** review cards before, despite 27 silicone mentions, and no review in the corpus had
  ever named Fulwood. Corpus now 101 captured.
- **Review count is still 110 and that is deliberate**, not drift. The GBP panel number was hidden
  behind the reply modal when this review came in. Read it off the profile and run
  `python3 sync-reviews.py <n>` — never derive it by adding one.
- **August full-month GSC logged** in the tracker: 109 clicks, 9.81K impressions, 4 pages with
  first impressions. Note it is a **calendar month** while the `Aug 2026` row is 28 days to 8 Aug —
  different windows, both kept.
- **Review count is 111.** Swept with `sync-reviews.py 111` from the GBP panel number. All 66
  pages agree on 111 / 5.0.
- **The 1 Sep Map Pack read still has not happened.** Sep column empty. Same location each month
  or the suburb numbers are not comparable.
- **Sep GSC (28d to 8 Sep): 99 clicks, 8.7K impressions, CTR 1.1%, average position 23.1.**
  Clicks +3% on August — flat. The 24 Aug content push has produced no measurable click growth.
  Live-crawled all 64 sitemap URLs again: 200, self-canonical, indexable, no redirects. **There is
  no technical fault.** Position is off-page, same conclusion as 23-24 Aug.
- ⛔ **Position 23.1 settles the CTR question: do NOT rewrite titles or meta descriptions.**
  `/plastering-sheffield` pulls 822 impressions and 2 clicks (0.24%), but at position 23 that is
  *expected*, not a defect. Sitewide 1.14% at position 23 is above curve. Confirmed busywork.

### Full verification pass — 8 Sep 2026, and the 4 false alarms it produced

Drove the LIVE site, not the local files. **Result: the site is sound.**

- **All 64 URLs at 390px, 768px and 1440px** — `0` JS errors at every width; `0` overflow at 768
  and 1440; **one** overflow at 390: `broomhill-sheffield` at **+3px** (was +10px in August, so it
  has improved, not regressed).
- **Both FAQ accordion implementations work on every page tested.** `.faq-btn`/`.faq-ans`
  (self-contained) and `.faq-q` (app.css). The self-contained set sets `aria-expanded`; the
  app.css set still does **not** — that is the known 413-button item, unchanged, not a regression.
- **Mobile nav** opens (2 → 12 visible links). **Projects gallery** arrows and all 64 thumbnails
  change the image, no JS errors.
- **Quote form** — 16 fields, 9 required, posts to `formspree.io/f/mvzdkwvw`. Empty submit is
  correctly blocked by validation. ⚠ **The form was NEVER submitted** — network was recorded and
  the only POST was Google Analytics. **Never submit it in a test: it lands as a real enquiry.**
- `terms` checkbox is 16px, but its **label is 42×308px and toggles it**, so the real tap target
  is 42px — 2px under, pre-existing, part of the known under-44px set.
- Private docs are safe: `*.md` is excluded from the deploy **and** `vercel.json` carries a
  deliberate `/(.*).md → /` 308. Company number, Lishmans and the Chapeltown address are absent
  from everything public.

**⚠ FOUR of my own checks cried wolf in one session. Suspect the harness first.**
1. `curl -L` on `/CITATIONS-NAP.md` reported **200 "EXPOSED"** — it was following the 308 to the
   homepage and reporting the homepage's status. **Read the body, not the final status code.**
2. Homepage "showed 110 while schema said 111" — that `110` is the EWI price **£110/m²**. Check
   the number sits next to the word "review" before calling it a review count.
3. Accordions reported **0/6 opening on every page** — the probe measured `innerText.length`, but
   these are `max-height` accordions whose text is always in the DOM. Measure the element's
   `offsetHeight`.
4. `fulwood-sheffield` measured **396px** at a 390px viewport — a `file://` artefact (fonts
   CORS-blocked, images 404). Over HTTP it is exactly 390. **Serve the directory before believing
   any width reading.**

### ⛔ KNOWN BUG in `sync-dates.py` — it wants to date-spoof 4 pages. Do not let it.

Found 8 Sep 2026. **`python3 sync-dates.py --check` currently reports 4 pages and 4 sitemap
entries as stale. All four are FALSE POSITIVES. Do not run the writer to "fix" them.**

```
rendering-sheffield  render-over-pebbledash-sheffield
planning-permission-render-sheffield  rendering-in-winter-sheffield
```

**The cause.** `TRIVIAL_LINES = 4` decides "was this a real content change?" by counting added +
deleted lines. A review-count sweep touches **1 line on most pages but 3 on these four**, because
they print the count in the hero, in a stat line *and* in the schema. Three changed lines = 6 in
numstat, over the budget, so a `110 -> 111` edit is misread as a content update and the page gets
a fresh `dateModified` **and** a fresh sitemap `<lastmod>`. That is precisely the date-spoofing
the script's own docstring exists to prevent, **and the bug scales with how prominently a page
displays its reviews** — the better the page, the more it lies.

**Do NOT "fix" it by raising TRIVIAL_LINES.** That just moves the threshold and silently starts
skipping genuine small edits.

**A content-aware rule was attempted on 8 Sep and REVERTED** — read the diff before ignoring the
lines only if they sit next to the word "review". It correctly skipped the count sweep, but it
also stopped treating `sync-dates`' **own** commits as trivial, and those commits edit the
`dateModified` line itself. The result was **37 pages and 39 sitemap entries wanting to move,
mostly backwards.** The circularity — the script's own writes are part of the history it reads —
is the real problem, and it needs a dedicated session, not a fix bolted onto a ship.

**Until then:** after a review-count sweep, run `--check`, expect those four, and **leave them.**

#### ⚠ 17 Sep 2026: that count is now **11, not 4**, and the extra 7 are the same false positive

Adding the YouTube channel to `sameAs` touched 66 blocks on 57 pages. The script reads
**added + deleted lines**, so:

| page shape | lines changed | verdict |
|---|---|---|
| **one** `sameAs` block | 1 deleted + 2 added = **3** | under budget, correctly ignored |
| **two** `sameAs` blocks | 2 deleted + 4 added = **6** | over budget, **misread as a content change** |

Same defect as the review-count case, a different trigger: it scales with **how many schema
blocks a page carries**, not with how prominently it shows reviews. The seven new ones —
`index`, `silicone-render-sheffield`, `monocouche-render-sheffield`, `dry-lining-sheffield`,
`render-repair-sheffield`, `s17-ewi-case-study`, `sandygate-silicone-render-case-study` —
all carry two blocks. **All eleven are false positives. Do not run the writer.**

**`how-we-apply` was the twelfth and it was genuine** (the video was replaced), so its
`dateModified` **and** its sitemap `<lastmod>` were set to 2026-09-17 **by hand, together**,
and it no longer appears. Hand-editing is only safe when both halves move in the same edit —
that is what stops the two drifting apart, which is the fault this whole section exists for.
The dates on disk are honest today: fulwood-sheffield is 2026-09-08 from a genuine content change;
the other four correctly still say 2026-08-24/25.

### Citations: `CITATIONS-NAP.md` is the master block — 8 Sep 2026

New file at the repo root (off the deploy via `*.md`). Every value cross-checked against the LIVE
site schema. Read it before touching any directory listing.

- ⛔ **The Companies House registered office is the ACCOUNTANT's address** —
  16-18 Station Road, Chapeltown, S35 2XH (Lishmans LLP). The trading address is
  **3 Rocher Close, Grenoside, S35 8QP**. Only the trading address goes in a citation; the other
  creates a two-suburb, two-postcode NAP conflict. Company no **09075271**, SIC 43310.
- **Chris IS an approved applicator for K-Rend, Ecorend AND Weber** (confirmed 8 Sep). The site
  claims all three in 8 places plus a homepage logo and the claim is **accurate — do not strip
  it.** It sits in FAQ schema tied to a 25-year warranty promise.
- Declined and recorded with reasons so they are not re-proposed: TrustATrader, Which?, TrustMark
  (all paid) and the Checkatrade upgrade (lead-gen decision, never recommend on SEO grounds).
- **Bing Places is the top free action** — Bing's index is what ChatGPT searches, so it is the one
  free listing that feeds AI search directly.

### Harness trap logged 8 Sep: `file://` invents overflow on this site

Measuring a page over `file://` reported `/fulwood-sheffield` at **396px** at a 390px viewport —
a 6px overflow that does not exist. The webfonts are CORS-blocked and the images 404 under
`file://`, so fallback metrics reflow the page. Served over HTTP, the pre-edit and post-edit files
both measure exactly **390**. **Serve the directory (`python3 -m http.server`) before believing any
width or overflow reading**, and diff against the unedited file rather than against the handover's
recorded number. Broomhill remains the only page of 64 that genuinely overflows.

### Still open

- **"Crawled – currently not indexed": IDENTIFIED 25 Aug 2026, and smaller than it looked.**
  The 8 URLs are **five dead Wix URLs with trailing slashes** — `/silicone-render/`,
  `/monocouche-render/`, `/external-wall-insulation/`, `/contact/`, `/pricing/` — which all
  308 to the live page and *should* be unindexed, plus **three real suburb pages**:
  `norton-sheffield`, `nether-edge-sheffield`, `totley-sheffield`. **No service page is
  missing from the index.**
  **The internal-link theory was WRONG and is dropped:** norton has **38** inbound links and
  totley **33**, near the top of the range, while `lodge-moor` and `parson-cross` sit on 3
  each and are indexed fine. Word counts are all at the median. Link thinness explains
  nothing — do not re-open that line of enquiry.
  All three were last crawled in **May/June**, so Google's judgement predates every bit of
  the August work. The stale sitemap `<lastmod>` that was suppressing re-crawls is fixed;
  **the remaining action is owner-side — request indexing on those three in URL Inspection.**
  The legacy URLs take **two redirect hops** (`/silicone-render/` → `/silicone-render` →
  `/silicone-render-sheffield`). Harmless, collapsible to one if ever worth the churn.
- `broomhill-sheffield` 10px overflow (see the section above). Re-measured 25 Aug: still
  exactly 10px, and still the only page of 64 that overflows at 390px.
- FAQ answers on the self-contained pages are capped `max-height:400px` (the app.css pages
  use 1000px). Nothing clips today, but `planning-permission`'s tallest answer is **363px at
  390px — 91% of the cap**. One more sentence and it truncates silently.
- 413 FAQ buttons have no `aria-expanded`. There are **two accordion implementations**:
  app.css pages use `.faq-body`, the self-contained pages use `.faq-btn`/`.faq-ans` and do
  set the ARIA. Neither uses `<details>` — a harness looking for that finds nothing.
- `monocouche-render-sheffield` preloads a **164KB** desktop hero with no `-m` variant. The
  other nine without one are 16–76KB and are fine; do not spend a session on them.


## State as of 18 Sep 2026

- **113 reviews? No — 112.** Read off the GBP panel and swept with `sync-reviews.py 112`.
  Libbi Mellors, 18 Sep, is the **first review in the corpus to name Southey**, and it names
  silicone rendering too. Published on `/southey-sheffield` as a visible card + `Review` node —
  that page had 28 silicone mentions and **zero** review cards, the same shape Fulwood was in
  before 8 Sep. Corpus now 102 captured.
  ⚠ **The GBP notification email TRUNCATES the review** ("...area of Sheffield....") — the full
  wording only exists in the reviews panel. Never publish from the email.
  Published verbatim including **"on there house"** and lowercase **"Southey green"**. The
  original has a line break before "He was recommended"; it is published as one flowing
  paragraph so the visible quote and the `reviewBody` are byte-identical to each other.

### ⛔ The YouTube channel exists, and the site had never claimed it

`@PandRSheffield` — "P&R Solutions Sheffield", 1 video, links to the site in its About. The
site linked back **nowhere**: no channel URL in any HTML/MD/XML, and `sameAs` listed only
Facebook, Instagram and X. A backlink Google cannot tie to you is worth less than one it can.
Now on every business node.

### ⛔ `how-we-apply` was running a SUPPLIER'S video as our own

The embed was `o4SN4Qq7v9g`, captioned *"P&R Solutions — spraying silicone top coat Sheffield"*.
Checked via YouTube's oEmbed endpoint: that video is **"The Predator Pro Spray"** on the channel
**Direct Building Products**. A machine promo presented as our process footage, on the page whose
whole job is explaining our process. Replaced with `BiT_kvAQ6Ng` (Ecorend silicone, Sandygate,
before/after) which is genuinely ours. The 9:16 frame was built for a vertical Short and
letterboxed the landscape replacement, so both players are now 16:9.

**How to check a video is yours:** `curl -s "https://www.youtube.com/oembed?url=<watch-url>&format=json"`
returns `author_name` and `author_url`. Do not assume from the caption.

### ⚠ A grep of the repo is not a check of the site — 8 pages proved it

After sweeping `sameAs` across 57 pages and reporting it done, **crawling all 64 live URLs found
8 with no channel**. They were not missed by a faulty sweep: the script only appends to an array
already holding our own Facebook URL, and those 8 had no such array. All 8 carry a business node;
**seven had no `sameAs` at all** and had never advertised a single social profile, and
`plastering-sheffield` had one holding only two Google Maps URLs. A pre-existing gap that was
invisible to grep and only showed up under a crawl. Closed by `add-social-sameas.py`, which parses
each block and edits the business nodes rather than regex-inserting into eight differently shaped
documents. Existing entries are kept.

⚠ Re-serialising JSON-LD can break a sweep that depends on formatting. Checked afterwards:
`sync-reviews --check` still agrees on 112, 125 blocks parse, no mojibake, all 8 render clean.

### VideoObject removed from `rendering-in-winter-sheffield` — 18 Sep

GSC reported *"Some fixes failed for Video indexing — Video isn't on a watch page"*. **It was
right and the fix could never have worked.** The clip is a 14-second supporting shot at line 619
of an 852-line article about winter rendering; Google requires the video be the page's **main
content**. Re-requesting validation would fail every time. The `VideoObject` node is gone and the
`<video>` still plays for visitors — the only thing lost is eligibility for a rich result the page
could never qualify for. **Do not re-add it** unless the clip gets its own dedicated page.

### Two photo gaps, and they are the same gap

There is **no sand-and-cement photo and no render-repair photo anywhere in the image library**.
The sand-and-cement page currently runs a *monocouche* photo; the repair page runs *silicone* job
photos. One scratch-coat shot and one cracked-wall before/after off Chris's phone would fix two
live pages and two FreeIndex service entries. **Do not paper over it by reusing a finished-render
photo** — the Sandygate house is grey brick with white thin-coat panels and contradicts both.

### Still open
- `sync-dates.py --check` reports **11** false positives (see the section above). Leave them.
- 45 of the 53 suburb pages have no review naming them.
- `business-card-preview`, `logo-preview`, `case-study-template` still present. Unreachable
  (308 to home, excluded from the deploy) and harmless. Deletable but deliberately not deleted —
  they are design artefacts, not defects.


### ⛔ Six heroes were invisible — `opacity:0.13` — found 18 Sep 2026

Chris: *"the hero images were all supposed to have been checked for this too dark"*. He was right,
and it was measurable.

The six **self-contained** pages cloned from the `silicone-render-vs-monocouche` shell carried
`.hero-img { opacity:0.13 }` **on top of** a `.hero-overlay` gradient of
`rgba(0,0,0,0.90) → rgba(0,15,0,0.35)`. Double-darkened: the photo at 13% *and* a 90% black scrim.
The other 53 pages have no opacity on `.hero-img` at all and let the gradient do the work.

Mean luminance of the hero band, same method on every page:

| | before | after | rest of site |
|---|---|---|---|
| the six | **32–40** | **58–63** | 54–100 |

Fixed to `opacity:0.85`. ⚠ **Text contrast was measured before and after, not assumed** — the
heading sits in the 0.90-black corner of the gradient, so white-on-backdrop is **16.0:1 at
1280px and 17.4:1 at 390px**, against a WCAG AA requirement of 4.5:1. Raising the image did not
touch the text.

Affected: `planning-permission-render-sheffield`, `plastering-cost-sheffield`,
`render-over-pebbledash-sheffield`, `rendering-cost-sheffield`, `rendering-in-winter-sheffield`,
`silicone-render-vs-monocouche`.

⛔ **The shell still has to be checked when cloning.** This is the same trap as the `.tap44-btn`
one: the shell is self-contained, so a value inside it propagates to every page built from it and
never shows up in an app.css diff.

### Full image audit — 18 Sep 2026, 69 pages, 439 `<img>`

| check | result |
|---|---|
| HTTP 4xx image requests | **0** |
| missing or empty `alt` | **0** |
| distorted / stretched | **0** |
| broken / not loading | **14 — all on `case-study-template`** (placeholder paths, unreachable) |
| no `width`/`height` | 65, **all on `projects`** — and **measured CLS is 0.0000** at 390 and 1280, so it is not causing shift. Left alone. |

`case-study-template` is the only page with a dark hero left (mean 30.6) and its `JOB_HERO_IMG`
placeholder is why. It 308s to the homepage and is off the deploy. Not a live fault.


### ✅ The homepage before/after is now a real render job — 18 Sep 2026

The flagship "Completed Projects" pair was `wentworth-before/after.webp`, captioned
**"After — Silicone render by P&R Solutions"**. Those photos are an **indoor swimming pool room** —
a shell, then the finished pool with its cover on. An internal plastering job labelled as external
render, on the most important page of the site. `plastering-sheffield` uses the same two images and
captions them correctly as plaster, so the photos were never the problem; the homepage caption was.

Replaced with `silicone-render-before/after.webp` — a genuine exterior: scaffolded blockwork with
our own banner up, then the finished white silicone with the stone feature. Captions now
"Before — stripped back and scaffolded" / "After — silicone render by P&R Solutions".

⚠ **The `-m` suffix is INVERTED on this pair.** `silicone-render-before-m.webp` is **600x600 / 56KB**
against `silicone-render-before.webp` at **573x573 / 49KB** — the "mobile" file is the larger one.
Same for the after (`-m` 600x549 / 38KB vs 750x686 / 34KB). A srcset written on the usual assumption
picks the wrong file at both widths — verified, it did. These two run as a plain `<img>` with a
single source, which is what the rest of that grid does anyway. **Check the actual dimensions before
writing a srcset against any `-m` file.**


## Suburb pages researched against AI-citation and doorway criteria — 19 Sep 2026

Chris asked whether adding detail to the 40 suburb pages would improve SEO / AI ranking.
**Researched before changing anything, and the answer was mostly no.**

### They already pass the doorway tests. Do not panic-rewrite them.

Google's spam policy targets "multiple region or city pages that funnel users to one
destination", and thin/duplicated pages "created solely to capture keyword variations".
Measured against that:

| test | result |
|---|---|
| duplicate content | **21.5%** average pairwise similarity — not find-and-replace |
| orphaned | median **14** inbound links |
| LocalBusiness schema | **40/40** (a published 2026 audit found 41 of 371) |
| CHAS/CITB named | 40/40 |
| own S postcode | 40/40 |
| at least one job photo unique to that page | **36/40**, 39 distinct images |
| genuinely local prose | yes — "Crookes' Victorian semis", "Totley's edge of the Peak District" |

The pages are 63% of the site, so the doorway question was worth asking. They pass it.

### The real gaps found

- **`llms.txt` said "Approved applicator for K-Rend and Eco-Rend"** and omitted **Weber**,
  in the one file written for AI engines to read. Corrected, and CITB added.
- **`llms.txt` listed no suburb pages at all** — 63% of the site was invisible to it. Added an
  **Areas covered** section, 40 pages grouped by postcode district, all 63 links verified 200
  with no redirects.
- **"approved applicator" appears on 7 pages sitewide and 0 of the 40 suburb pages.** A verified
  credential the AI-citation guidance explicitly lists. ⚠ Not fixed by pasting one sentence onto
  40 pages — that is the boilerplate pattern the doorway policy targets. Needs doing per-page or
  not at all.
- **Review nodes on 7/40.** Gated on the corpus: only 8 of 102 reviews name a place.

### ⛔ The AI lever is off-site too, same as the ranking lever

2026 citation research: ChatGPT draws 47.9% of sources from Wikipedia and 96.2% from
high-quality outlets; Perplexity draws 46.7% from Reddit and favours content under 30 days.
Only **11%** of domains are cited by both. Documented factors are source authority via the
citation graph, structured-data parseability, question-answer concision and **cross-source
consensus** — i.e. the same facts appearing in several independent places.

Adding words to suburb pages moves none of those. **Bing Places** remains the highest-value free
action, because Bing's index is what ChatGPT searches. ⚠ **It has since been checked and it is
BROKEN** — the listing exists but is merged with an unrelated Rotherham company and cannot
publish. Full detail and the exact support wording are in `CITATIONS-NAP.md`.

⚠ `sync-reviews.py` deliberately leaves the visible "100+" copy alone — it never goes stale
while the real count is above 100. Do not "fix" it to 112.


## SR365 — the differentiator, properly sourced — 19 Sep 2026

### ⛔ I captioned the WRONG VIDEO as SR365. Chris caught it twice.

He said "the video is me spraying eco rend 365". I assumed he meant the mp4 already on
`rendering-in-winter-sheffield` and captioned **that** as Ecorend SR365. It is
`spraying-base.mp4` — a **base coat**. I put the product name on the wrong coat: the exact
caption-contradicts-photo fault that had just been cleared off the homepage and how-we-apply.

**The SR365 footage is `o4SN4Qq7v9g`** — the "Predator Pro Spray" clip. It is **Chris's job**;
the sprayer manufacturer wanted his work in their video and Direct Building Products supplied
the materials. ⚠ **So the 18 Sep reasoning for pulling it off `how-we-apply` was wrong.** oEmbed
tells you whose CHANNEL a video sits on. It cannot tell you whose WORK it shows, and I treated
those as the same fact. `how-we-apply` now runs the Sandygate video instead, which is not wrong,
but the Predator Pro clip was never a misattribution.

Now embedded on the winter page under "The exception: Ecorend SR365", using the same
click-to-load facade as how-we-apply — `about:blank` until someone presses play, so nothing
third-party loads on arrival. CLS 0.0000 at 390 and 1100.

`spraying-base.mp4` is kept. It is genuine base-coat footage; `render-over-pebbledash` is where
it belongs.

### ✅ "Can anyone apply SR365?" — now the first FAQ on the winter page

Chris produced a Google AI Overview for that question. It cites **ecorend, Rowebb and RENDIT** —
the manufacturer and two merchants. **Not P&R, who actually apply it.** That is the AI-visibility
gap in one screenshot.

⛔ **"Only approved applicators can use SR365" is still NOT published, and should not be.**
Neither of ecorend's SR365 pages states any supply restriction. What they do state, and what is
now quoted verbatim on the page, is that it is *"designed and intended for use by professional
tradespeople"* and *"not designed or marketed as a general household consumer product"*.

Everything in that answer was verified at ecorend before publishing:

| claim | source |
|---|---|
| two-component, base + activator | ecorend SR365 product page |
| needs SP365 primer first | ecorend SP365 page — "prior to application of ecorend SR365" |
| SP365 is itself two-component | same page |
| −5°C to +25°C, humidity to 99%, rainproof 2h above +5°C | ecorend SR365 page |
| SR365 is a **topcoat** | ecorend, and the SaaS app's own materials row |
| training academy, BBA certified | ecorend |

Written as **why**, not as an exclusivity claim — which is what the 2026 citation research says
gets cited. Schema and visible copy verified byte-identical.

⚠ **The visible FAQ items on this page start at `aria-controls="q1"`, not `q0`.** An insert
anchored on q0 fails; mine did, loudly, rather than landing somewhere wrong.

**If Chris ever produces applicator terms or a supplier email stating the supply restriction, it
can go up with that citation.** Until then the sourced version stands on its own.


## 20 Sep 2026 — the GBP day, and three things I had wrong

Chris pushed back: *"if you researched all the other plastering companies we have more reviews
active gbp better website there is something holding us back"*. He was right to. The data is all
in `seo-ranking-tracker.md`; this is what changed on the site and what I got wrong.

### ⛔ Three corrections to my own advice, in one day

1. **"Reviews naming service and area are the single biggest lever."** Wrong. He ran
   `plasterer sheffield` and is **9th in the local pack on 112 reviews at 5.0**, while
   **TrueFinish Rendering Sheffield sits above him with ONE review**. Reviews are ~16% of the
   weighting against GBP's ~32%. Reviews still earn the click once he is seen; they are not what
   is putting three businesses above him.
2. **"Position 23 means do NOT rewrite titles — CTR is fine."** (8 Sep, in the tracker.) That was
   right for the sitewide average and wrong for the money terms. He ranks **page one** —
   `plastering sheffield` 7.4, `plasterer sheffield` 7.6, `plasterers sheffield` 9.2 — and those
   four big terms convert **870 impressions into 5 clicks, 0.57%**.
3. **"His GBP categories are probably wrong."** Wrong. **Primary category is Plasterer**, exactly
   right, with Stucco / Dry Wall / Insulation Contractor alongside. The "Home service x3" I had
   seen was a **Bing** artefact, not his profile.

### ✅ What the GBP audit actually found — services, not categories

~20 services listed, but **roughly half had no description at all**. Service descriptions are
content Google reads for **relevance**, which the research says outranks review count. Thirteen
descriptions written from his own site's facts and pasted in by Chris.

⚠ **I put prices in three of them that I had inferred from neighbouring services, not sourced.**
Chris caught it with one word: *"prices?"*. Artex removal is **£3-6/m² added** to plastering, not
"from £200"; dot and dab is **£18-28/m²**; sand and cement has **no price on the site at all**.
⛔ **Never carry a price across from an adjacent service.**

**Live contradiction found while checking:** GBP says **"Render repair — From £60"** while
`render-repair-sheffield` says *"targeted repairs typically start from around £800"* and
*"£800-£2,500"*. Both can be true — £60/m² against a job minimum — but a customer reads £60 and
is quoted £800. **Still unresolved; Chris's call.**

### ✅ Opening hours — the one with a real ranking mechanism

Research: **"open at the time of search" is the 5th strongest Local Pack ranking factor.** He was
**Closed all Sunday and from 1pm Saturday** — and the 9th-place reading was taken **on a Sunday**,
against three competitors showing "Open 24 hours".

⛔ **He asked whether to set 24 hours. NO, and the reason is mechanical, not moral:** *"If you say
you are Open 24 Hours but do not answer the phone at 2 AM, Google tracks that missed call as a
negative behavioural signal."* Behavioural is 8-11% of the weighting. Faking it trades a display
gain for a measured negative, plus the 1-star from whoever rang at 11pm.

He widened them honestly instead, and **both halves of the site moved to match**:

| | GBP and site |
|---|---|
| Mon-Fri | 07:00-20:00 |
| Saturday | 07:00-17:00 |
| Sunday | 09:00-16:00 |

`sync-hours.py` does the schema. ⚠ **SEVEN whitespace shapes** of `OpeningHoursSpecification`
exist across the site, so it matches on structure with tolerant `\s*`, and the inserted Sunday
block copies the spacing of the Saturday block above it.

⚠ **I half-broke the visible copy doing it.** My first pass assumed `"Mon - Fri 8am - 8pm"` was
contiguous text; on most pages **the day and the time sit in separate spans**, so only the Sunday
"Closed" cell matched. 58 pages were left reading *"Saturday 9:00am-1:00pm, Sunday 9am-4pm"* —
schema right, copy half old, **worse than before I started**. Caught by grepping every visible
time string rather than trusting the script's own "58 pages changed". Ten formats existed; there
is now one set.

**⏰ RE-MEASURE ON A WEEKDAY.** The 9th-place reading was taken on a Sunday while showing Closed.
Re-run `plasterer sheffield` from the same spot, incognito, Tuesday mid-morning. Until then, treat
"9th" as a floor rather than his position.

### ✅ The business coordinates were 6.21 km out

Inside the same `LocalBusiness` block: address **3 Rocher Close, Grenoside, S35 8QP**, geo
**53.381130, -1.470085** — which reverse-geocodes to **Fargate, Sheffield City Centre, S1 2HD**.
On 19 pages including the homepage and every service page. Now **53.436306, -1.484085**, the
Rocher Close road centroid.

⚠ **Replacing the JSON-LD pair caught only 18 of 32 occurrences.** The same coordinate also sits
in **`geo.position` and `ICBM` meta tags** on 16 pages, which a schema-shaped search does not see.
Found by grepping the raw latitude across the repo. Suburb pages are untouched and correct — each
carries its own suburb's coordinates, deliberately.

⛔ **This is NOT a ranking fix and I overstated it when I found it.** The Map Pack uses the
verified GBP location, not website schema. Data correctness and NAP consistency, nothing more.

### ✅ Google was ignoring the homepage meta description

For `plasterers sheffield` the snippet was body copy from the About section — *"a Sheffield-based
plastering and rendering contractor with over two decades of hands-on experience"* — while the
written description, which fits at 156 chars, leads with most-reviewed, 112 reviews, 25-year
warranty and free quote. **None of his proof reached the searcher.**

The About opening now carries it. ⚠ Phrased **"5.0 from 112 Google reviews"** deliberately:
`sync-reviews.py` matches `(\d{2,3})( Google reviews\b)`, and the first draft said "112
five-star Google reviews", which that regex does **not** match and would have become a silent
drift source.

⚠ Also of the four organic results above him, **three are aggregators** — FMB, Yell, Facebook.
Only P3 Plastering is a competing plasterer. "Beat the competition" is partly "beat Yell".

### Where the gap actually is

| factor | weight | P&R |
|---|---|---|
| GBP signals | 32% | now audited and good |
| On-page | 19% | strong |
| Reviews | 16% | strong — 112 at 5.0 |
| **Links** | **15%** | **near zero** |
| Behavioural | 8% | weak |
| **Citations** | **7%** | **near zero** |

With GBP now in good shape, **links and citations are the only large gap left — 22% of the
weighting with nothing in it.** FreeIndex is dormant on 0 reviews at 157th of 403, and Bing is
still merged into a Rotherham company's listing.

### ⏰ Bing Places — ticket `7109243851`, raised 23 Sep 2026

Chris raised it with Bing Places support. **Chase on this case number — opening a new ticket
restarts the queue.** Replies come by email to `plastersolutionsltd@gmail.com`.

**What was asked for:** retain the published Google-synced listing as authoritative, remove or
merge the duplicate, and explicitly **not** access to the other business. The listing is merged
with *Universal plastering and Rendering, 4 Tinker Road, Rotherham, S62 5EL* — unrelated.

⏳ Microsoft Q&A threads on this exact problem show tickets running 13+ days with some never
resolved, so do not read silence as failure. Full detail, the cleanup steps for once it is
unlinked, and the ⛔ "Request access" trap are all in `CITATIONS-NAP.md`.

### 26 Sep 2026 — Rose Ward, silicone render, Crosspool

- 5 star, left 22 Sep; Google's email only arrived 25 Sep (confirmed late), so date reviews off the panel, not the email. Captured in full from the GBP panel; the email cut it at "went above...".
  **Crosspool is supplied by Chris, not in her words** — it appears only on the card's caption line
  ("Silicone render · Crosspool S10"), same pattern as Gary Mason on Grenoside.
- Live on `/crosspool-sheffield` as a visible card + `Review` node. The page had **zero** review
  cards despite 27 silicone mentions. Schema == visible == panel text, all exact.
- ⏳ **Review count still 113, deliberately.** The reply modal covered the panel number. Read it off
  the profile and run `python3 sync-reviews.py <n>`; never derive it by adding one.

## Full audit — 26 Sep 2026 (live crawl, 65 pages, mobile browser)

**Clean:** every page 200, redirects correct (http/apex/.html/trailing slash all 308 to one URL),
private `.md`/`.py` unreachable, 0 JS errors, 0 broken images, 0 broken internal links, every
JSON-LD block parses, 1 H1 per page, 0 duplicate titles/descriptions, all descriptions 70-160,
review count 114 everywhere, all 33 review nodes (16 pages) visible on their page, phone and
S35 8QP consistent in every schema block, Saturday hours 07-17 match GBP, CLS ~0 on all pages.

**✅ Fixed + verified live:** 10 `srcset`s on monocouche/EWI/dry-lining had a **space in the
filename** (`monocouche service-m.webp`). A space splits a srcset into URL + bogus descriptor, the
browser drops the `<source>` and phones load the DESKTOP image. Monocouche also preloaded its
desktop hero unconditionally. Fixed with `%20` + a media-split preload. Monocouche on a phone:
2.0MB → 1.3MB. ⚠ **Any new image with a space in its name must be `%20`-encoded in srcset.**

**✅ Speed work, same day — all verified live (throttled 4G, 4x CPU, 390px @3x):**

| page | hero LCP before | after | phone image weight |
|---|---|---|---|
| home | 3.3s | ~2.1s | 1.2MB → 0.6MB |
| monocouche | 2.5s | 1.5s | 2.0MB → 0.6MB |
| /projects | 3.9s | 2.3s | 3.3MB → 0.33MB |

- **/projects thumbnails downloaded the full photo** (64 photos, 8.5MB for 98px thumbs). Every
  gallery photo now has `-t.webp` (240px) and `-m.webp` (900px); JS `imgVariant()` picks them.
  **A new gallery photo needs both variants** or its thumb/showcase 404s on phones.
- **16 pages downloaded the hero twice on 3x phones**: preload `imagesrcset` 900w/1920w at 100vw
  picked the 1920 file while `<picture>` showed `-m`. Preloads now name the exact file shown. ⛔ Do
  not put `imagesrcset` back on a preload whose `<img>` uses `<picture media>` instead of srcset.
- **Home service-card photos** are CSS backgrounds 5,700px+ down and loaded at page start, costing
  ~1.2s of hero time. Now set by IntersectionObserver (`.bg-ready`), `html:not(.lazybg)` no-JS fallback.
- **`lg:grid-cols-[42%_58%]` + gap overflowed its container on 9 pages** (home scrolled 32px
  sideways at 1280). Fixed with an inline fr rule per page; app.css is cached immutable, don't edit it.
- Two existing `-m` files were really 1800/1510px; `burncross-ewi-m` was 418KB. All now 900px.

**✅ Second pass, same day — all live and verified:**
- ⛔ **7 area pages had lost their "Other Areas We Cover" links** (broomhill, firth-park, gleadless,
  lodge-moor, loxley, nether-edge, sharrow): `onmouseout="...0.65)'>` was missing its closing `"`,
  so the parser swallowed the markup — **0-2 of 10-13 links existed in the DOM**. 81 links restored.
  A broken-link crawl CANNOT see this (the links never exist). Check it by comparing `<a` count in
  source vs DOM. Also the real cause of broomhill's overflow (the CTA was nested in the link row).
- 16 image preloads on 11 area pages named photos the page no longer shows; rebuilt to the hero.
- Undersized `-m` copies regenerated at 900px from larger sources; Southey `-m` is a portrait crop.
- Wincobank hero was the 229px Ecclesfield *silicone* photo captioned "monocouche S5"; now the
  Ecclesfield monocouche photo with an Ecclesfield alt.
- gtag now loads after `load` (page_view still sent, verified); home HTML is `max-age=0,
  must-revalidate` instead of no-store (bfcache works); 4 FAQ schema names match the page; council link.

**⏳ Photos Chris needs to find (all 229px Checkatrade thumbnails, no larger copy exists anywhere):**
Six gallery entries are **commented out** in `projects.html` (search `HIDDEN 26 Sep`) — Millhouses
silicone, Ecclesfield silicone, Woodseats silicone, Bradway silicone, Shirecliffe monocouche, Fulwood
plastering. To restore one: drop in a >=1200px photo, make `-m` (900w) and `-t` (240w), uncomment,
and bump the filter counts + the "N completed projects" text + home "View All N Projects".
Also soft: `millhouses-silicone.webp` card on render-repair; Stannington and Crosspool heroes
(`-hero-b`, 573px, deliberately chosen room shots).

**False alarms from my own crawler, do not re-raise:** "nan" matches mai*nten*ance; GA collect
ERR_ABORTED is the beacon cut off at context close; colour-swatch labels at opacity 0 are
`.reveal` items off-screen in a horizontal scroller (they show on swipe); `/about` "100+" is
deliberate; PageSpeed API returns 429 without a key (shared quota), so measure with Playwright.

### 26 Sep 2026 (late) — six heroes replaced with Chris's own photos
Chris supplied 5 x 4032px iPhone job photos (Desktop, IMG_3486/3540/3646/4147/4679). Published as
`images/case-studies/render-{southeast,north,southwest,south,northwest}-sheffield{,-m,-t}.webp`,
**EXIF/GPS stripped** (verified on the live file), house number on the SW gatepost blurred, a finger
cropped off. Area comes from the photo GPS, so alts say "southeast Sheffield" etc. and **name no
system** — Chris hasn't said which system each job was. Heroes: Halfway + Beighton (SE), Wadsley
(NW), Stannington (N), Crosspool (SW), /rendering-sheffield (S). The old Stannington/Wadsley/Crosspool
heroes were plastered rooms under alts claiming render. None of the 5 is one of the six hidden
gallery jobs. `-t` thumbs exist so they can join the gallery once Chris gives each one's system.

### 26 Sep 2026 — Search Console export read (3 months to 24 Sep, Web)
- 289 clicks / 25.3K impr / 1.1% CTR / avg pos ~21.2 (24 Aug: 262 / 22.2K / 1.2% / 21.5).
  **Mobile pos 12.7 vs desktop 27** — desktop impressions drag the headline. Last 30 days pos 18.7,
  best of the three months.
- Homepage = 167 of 294 clicks at pos 13. Service pages sit at 32-40 (silicone 36, monocouche 34,
  rendering 35, EWI 32, render-repair 40). Rendering queries avg pos 25 vs plastering 13.5.
  **Monocouche: 86 queries, 0 clicks.**
- Near page 1: plasterers sheffield 9.4 (802), plasterer sheffield 7.8, rendering near me 7.5,
  rendering sheffield 13.8 (669). Pos ~2 with 0 clicks on "plasterer near me" / "plastering
  contractor sheffield" — probably map pack taps to Call; confirm in GBP Performance.
- ⛔ **`/plastering-cost-sheffield` had ZERO impressions since June — confirmed NOT indexed** in URL
  Inspection (live test passes). Indexing requested 26 Sep, plus the 6 re-heroed pages. Reason not
  yet read (GOOGLE INDEX tab). If "Crawled/Duplicate", it overlaps /pricing — differentiate it.
  Re-check in ~2 weeks.

### 1 Oct 2026 — Andy Hartley, silicone render, Norton Lees S8
- Verbatim from the GBP panel ("18 hours ago" at 16:40 1 Oct → dated **30 Sep 2026**); the area is IN
  the text. First review naming Norton Lees. Line breaks joined so the card == `reviewBody`.
- **No Norton Lees page exists.** Published on BOTH `norton-sheffield` (name match) and
  `meersbrook-sheffield` (its copy already lists Norton Lees) — both had zero review cards.
- Count → **115** via `sync-reviews.py 115` (66 pages + llms.txt), `--check` clean.
- Verified over http at 390px: JSON-LD parses, schema == visible == panel text, count 115, no
  horizontal scroll, no page errors; screenshot looked at.

### 1 Oct 2026 — site → GBP linking finished (it was only ever done on index.html)
- GBP listing CID **3832257937099996858** (`https://maps.google.com/?cid=…`), decoded from the g.page review
  link and confirmed in a browser. The `share.google/rOAl0WMAyojDrY2kb` link in sameAs is the GBP's
  knowledge-graph entity (`kgmid=/g/1q5gj0r2f`) — it WAS already on 61 pages; don't mistake it for a stray.
- sameAs on every business/organization node now leads with share link + CID; `hasMap` = CID on the 62
  LocalBusiness nodes (not on Organization — invalid there); the 31 review-card G badges link to the listing.
- Verified: all JSON-LD parses; 17 card pages at 390px, every badge a 44px link, no horizontal scroll.

### 3 Oct 2026 — Wes Barrett, plastering, Thorpe Hesley S61
- Verbatim from the GBP panel (email truncated at "Highly..."); curly apostrophe in "we’ve" kept. Service + area
  supplied by Chris, not in the text. Published on `rotherham-south-yorkshire` — three S61 customers there now.
- Count → **116** (Chris read it off the panel, 3 Oct), synced on all pages + llms.txt; `--check` clean.
- Three review cards had a GREEN "G" variant the 1 Oct linking pass missed (Paul S ×2, Libbi Mellors) —
  now the standard linked badge. All 35 card badges on the site link to the GBP listing.

### 19 Oct 2026 — Darren Buxton, extension rendering, Sheffield S8
- Verbatim from the GBP panel ("21 hours ago" on 19 Oct → dated **18 Oct 2026**); the email truncated it at
  "start to finish,...". No line breaks in the original. Area S8 supplied by Chris with **no suburb**; service read
  from the two job photos Darren attached (white render on a rear extension). Neither is in the review text.
- Published on `woodseats-sheffield` (main S8 page, had zero review cards) as a `Review` node + visible card with the
  linked G badge. Caption says **Sheffield S8, not Woodseats**, because the suburb wasn't given; change it if Chris names one.
- Count → **117** (read off the panel by Chris) via `sync-reviews.py 117`; `--check` clean, llms.txt updated.
- Verified over http at 390px: JSON-LD parses, schema == visible == panel text, badge 44px linking to the CID, no
  horizontal scroll, no page errors; screenshot looked at.

### 19 Oct 2026 (later) — Darren's photos, a stale count, the phone menu on 3 pages, duplicate nav links
- **Darren's two job photos** published under his card on `woodseats-sheffield` as
  `images/case-studies/extension-render-s8-{rear,side}{,-m,-t}.webp` (1600/900/240w, 4:3). Originals from Chris
  (iPhone, taken 15 Oct). **EXIF/GPS stripped** (verified: 0 tags on every file); cropped to drop a trampoline and
  garden clutter; no house numbers in frame. The GPS put the job at the Norton/Jordanthorpe edge of S8, which
  agrees with Chris's "S8"; the caption still says only "Sheffield S8". Alts name **no render system**, because
  Chris hasn't said which. They aren't in the /projects gallery yet: a gallery card needs a system for its filter.
- ⛔ **`render-over-pebbledash` said "109 five-star reviews"** in its meta/og/twitter descriptions. That wording
  matched none of `sync-reviews.py`'s patterns, so every sweep since 109 missed it and `--check` called the site
  clean. Added a fourth pattern (`N five-star reviews`); `--check` now reports it as drift, so it can't hide again.
  Count is 117 everywhere.
- ⛔ **`get-quote`, `privacy`, `thank-you` had no phone menu.** They carry their own CSS (no app.css), so below
  1024px the full desktop link row ran off the right edge: "Case Study" onwards, plus the CTA, could not be reached,
  and there was no burger. The page did not scroll sideways, which is why the 26 Sep audit (overflow check only)
  missed it. Each now has a page-local burger + CTA (Call Now on get-quote, Get Quote on the other two) and a
  dropdown. Driven at 320/390/768/1023: every link on screen at >=48px, opens, closes, aria-expanded flips,
  tapping a link navigates; at 1024/1440 the desktop row shows and the burger is hidden.
- **"Case Study" was in the menu twice on 44 pages** (desktop row and phone menu both). The second copy is removed;
  nothing else in any nav changed. (First pass also removed the phone-only "Get Quote" on about + how-we-apply as a
  "duplicate"; caught in the diff and restored.)
- **New crawler check worth keeping:** visible elements past the right edge that no ancestor clips. Off-screen
  children of a `position:fixed` header do not make the page scroll, so a scroll-width check passes on them.

### 20 Oct 2026 — winter plastering push: banner, two new pages, plastering heading, artex date
Chris: "more plaster jobs coming in winter… we need to improve for plastering". Research is in
`seo-ranking-tracker.md` (20 Oct): plastering searches stay flat all winter (only Christmas dips); insulated
plasterboard, internal wall insulation and ceiling repair PEAK in January.
- **Banner:** "Currently booking <January–February 2027>" removed from 66 pages. It was a formula
  (`(month+3)%12`), not Chris's diary, and told every autumn visitor "not until January". Now reads
  **"Indoor plastering all winter"**; the bk-range script is deleted. ⚠ On 54 pages that middle part is
  `hidden sm:inline`, so phones (79% of profile views) only see "No deposit required · Call now".
- **New `/ceiling-plastering-sheffield`** (targets: ceiling plastering / ceiling repair / artex ceiling Sheffield)
  and **`/insulated-plasterboard-sheffield`** (insulated plasterboard / thermal boarding / internal wall insulation
  Sheffield). Built from the dry-lining page (app.css, same design). Prices are only ones already on the site
  (cost page table + dry-lining schema). Photos are real jobs with gallery-matching captions. Reviews verbatim:
  Alan Shepherd (full text was already live on dry-lining; `reviews-source.md` still marks it TRUNCATED),
  stephen acaster, Dave Holmes. **No lath-and-plaster and no grant claims** — Chris hasn't confirmed lath work,
  and grant installs need TrustMark/PAS 2030. vercel rewrites + sitemap + llms.txt done; linked from the
  plastering, dry-lining, EWI and cost pages and the footer of 50 pages.
- **`/plastering-sheffield` H1** "Plasterers Sheffield Trust." → **"Plasterers in Sheffield You Can Trust."**
  (`plasterers in sheffield`: 491 impressions, pos 9.6, 0 clicks). Title unchanged. **Homepage deliberately NOT
  touched** until the GBP website-link test is read on/after 28 Oct.
- **`plastering s10.webp` is EcoTherm PIR insulation boards on a sloped ceiling**, but plastering-sheffield
  captioned it "fresh skim coat finish, ready for decorating" (and its srcset had an unencoded space, so phones
  got the desktop file). Swapped there for the Chapeltown full re-skim photo; dry-lining card, projects gallery
  text and alts now say what the photo shows. It is now the insulated page's hero.
- ⛔ **Cost page said artex "applied before 1985" may contain asbestos** and that post-1985 artex could be skimmed
  or removed. HSE: any building built or refurbished **before 2000**. All five mentions fixed.
- **Same day, later: `/lath-and-plaster-sheffield`** — Chris confirmed he does lath and plaster. Three routes
  (patch repair / overboard / strip and replace); only overboarding is priced (= new board and skim £250–£350 from
  the cost page); patch and strip-out say "priced after survey" because no figure exists anywhere. Reviews: Tom
  Smith, stephen acaster. Linked from ceiling, plastering and cost pages + footer. ⚠ The footer pass first missed
  6 pages whose footer `<li>` spans two lines (ewi, faq, monocouche, plastering, rendering, silicone) — fixed with a
  multi-line match. The 13 self-contained pages have their own footers with no service list.
- **Phone banner** (Chris: "plastering winter"): on the 57 app.css pages phones now show "✓ Indoor plastering all
  winter · Call now"; "No deposit required" is desktop-only (`hidden sm:inline` / `sm:hidden` pair). Fits one line
  at 320px. The 9 self-contained pages already showed the winter line on phones.

### 28 Oct 2026 — Aaron Garbett, hallway plastering, Nether Edge / Brincliffe S11
- Verbatim from the GBP panel ("Yesterday" on 28 Oct → dated **27 Oct 2026**). Curly apostrophes in "can’t",
  "wasn’t", "We’re" kept; "Netheredge" spelling kept. Line breaks flattened to one paragraph. Area IS in the text.
- Published on `nether-edge-sheffield` (had zero review cards) as a `Review` node + visible card, caption
  "Hallway plastering · Nether Edge / Brincliffe S11". Note the page's Quick Answer says Nether Edge is **S7**;
  Aaron says S11 (Brincliffe side). Both are right, the area straddles them. Left the copy alone.
- Count → **118** (on the panel header) via `sync-reviews.py 118`; `--check` clean.
- Verified over http at 390px: JSON-LD parses, schema == visible == panel text, no page errors, no horizontal
  scroll; screenshot looked at.

### 5 Nov 2026 — homepage reviewed slowly; facts fixed, phone hero tightened, About photo added
Chris asked for a slow pass over the home page. Chris confirmed on 5 Nov:
- **Baumit approved: YES.** The approved list is now **K-Rend, Ecorend, Weber AND Baumit** (the 8 Sep note listed three).
  The homepage named different sets in different places; it now says all four everywhere, plus `llms.txt`.
- **Render price: acrylic £75/m² up to full silicone £90/m².** Silicone had been quoted three ways (home £75–£100+,
  /pricing £75–£90, silicone page £90–£120). Per-m² text set to £75–£90 on index, faq, silicone page (schema + visible).
  ⚠ NOT changed, need Chris: the house TOTALS (detached £7,500–£12,000, semi £4,500–£7,000, the silicone page's
  estimator tiles), monocouche £70–£90 on home vs £70–£80 on /pricing, and /pricing's acrylic "from £65" vs his £75.
- **Experience: over 25 years.** "Two decades" fixed on index, about, dry-lining.

Fixed without asking:
- **Grants:** GBIS closed 31 Mar 2026, ECO4 ends 31 Dec 2026, and both need a TrustMark installer (P&R isn't). Removed
  the grant lines from index (visible, FAQ schema, Service schema), faq, pebbledash, llms.txt.
  ⚠ **`ewi-sheffield` still has a whole grants section + FAQ + meta description promising "25-100% funding" and
  "we support applications".** Left for Chris: rewriting it means deciding how to say "not TrustMark" on the site.
- Comparative claims removed from the homepage only ("most-reviewed", "most trusted", "every major render brand").
  ⚠ Still on other pages: "most trusted" on 9 files, "most reviewed/most-reviewed" on 6 (grep them).
- "Google My Business" → "Google". Hero + trust tile say **"118 Google reviews"**. Both match sync-reviews' visible pattern,
  so they will not drift. The other "100+" copies are untouched (the 19 Sep decision stands).
- **Made-up score bars removed** (Durability 9.5 / Honesty 10 etc., 18 rows on the 6 comparison cards).
- **Classes with NO CSS rule on the homepage** (precompiled app.css again): `space-y-6` (the About block had zero gap
  between its 5 paragraphs), `text-[9px]` (the REGISTERED/APPROVED logo labels rendered at 16px), `w-6 h-px` (the two
  green eyebrow lines were invisible). Fixed with a page-local `<style>` block marked `HOMEPAGE-REVIEW 2026-11-05`, so
  app.css is untouched and needs no re-hash. ⚠ Other pages may use the same dead classes; not audited.
- **Phone hero:** `min-h-screen` + `pt-40` left ~220px of empty dark space under the header. At 390×664 (iPhone Safari
  with bars) the Get Free Quote button and the stars were hidden under the call bar. Now ≤1023px drops min-height and
  tightens the padding, and the H1 is 2.6rem ≤767px with the stars moved above the buttons. Measured at 390×664: stars 501,
  button 542–594, bar 595. Desktop unchanged. iPhone SE (320×568) still has them just under the bar.
- **About block photo** (Chris asked: "a lot of text, does it need an image"): `render-south-sheffield-m.webp`.
  On desktop it sits in a sticky 340px column (the right third was empty); on phones it goes after paragraph 1, cropped 4:3.
  Caption names the area only, because Chris hasn't said which system it was. ⛔ **Chris: do NOT use his photo
  (`chris-glover.webp`) on the homepage.**
- **Reviews:** the 3 cards (2 from Feb 2025) are now the 3 newest that name the job + area: Aaron Garbett, Andy Hartley,
  Paul S. Verbatim from their suburb-page schema. Display only; the homepage carries no Review nodes. Dates on their own line.
- Review-ask box shortened. The two prompts and the High Green example are KEPT (see the comment in that block).
- Gallery: the scaffolded Stannington EWI thumbnail was swapped for Darren's finished S8 extension.
- dateModified + sitemap lastmod set to 2026-11-05 by hand on the 6 changed pages only (sync-dates is still undecided,
  see 2–4 Nov).

**5 Nov, second round (Chris's answers):**
- **Scaffolding: KEEP "included"** (Chris: "keep scaffolding in"). All ~15 "scaffolding included" claims are left as they are.
  He first answered "no not included" to a muddled question of mine; his follow-up overrides it. Don't re-open it.
- **Monocouche £70–£90/m², acrylic £75/m² (flat).** Cheapest render is now £70, not £65. Changed on pricing (cards, table,
  calculator values `75-75` / `70-90`, both FAQs, hero pill, priceRange), rendering-cost, rendering-sheffield (meta/og/twitter
  + schema `\u00a3` escapes + visible), silicone-render-vs-monocouche ("£5–15 more" → silicone "starts around £5 higher"),
  pebbledash, llms.txt. **House totals recomputed as area × rate.** The tables use 3-bed 85–110m², 4-bed 140–180,
  bungalow 50–70, terrace 55–75. A 3-bed semi is now £5,950–£9,900. The calculator shows one figure when low == high.
- Detached-silicone "£7,500–£12,000 including scaffold" (index/faq/silicone page) is **left unchanged**. At £75–£90 × 100m²
  it should read £7,500–£9,000, but Chris's scaffold answers didn't settle it. Ask before changing.
- **EWI grants removed entirely** (Chris: "remove that info"): meta description, the "Government Grants Available"
  accordion, FAQ 09 (visible + schema; later FAQs renumbered 01–12), the estimator note, and "even before grants". The page has 0 grant words.
- rendering-cost 3-bed FAQ schema now matches its visible answer (it had an old "90–110m² … £7,000–9,000" sentence).
- Still open: /pricing has its own made-up score bars (Durability 48, Value 92…); acrylic is still badged "Budget-Smart"
  although monocouche now starts lower; EWI bill savings are quoted 4 ways (25–35% on the EWI page, 35–40% / up to 40% on home).
  Chris sent a second photo of himself on 5 Nov (white shirt, indoors). NOT used; he was asked whether it should go on /about.

**5 Nov, third round:** branch `homepage-review-nov` merged + pushed (05ca645) and **verified LIVE**: curl on 5 pages plus a browser at
390×664 (stars 501 above the bar at 595, About photo on, 0 score rows, no errors). Then on branch `small-fixes-nov`:
/pricing made-up score bars removed (16 rows; the animation JS finds nothing and doesn't error) and the intro line that described
them rewritten. Acrylic "Budget-Smart" → "Thin-Coat", "Best for: Smooth thin-coat finish" (also on rendering-cost). By the page's own
table, acrylic £75 / 10–15 yrs is no cheaper than Silicone Enhanced from £75 / 25+ yrs, so whether to keep offering it is Chris's call.
**EWI savings, researched:** the only primary source found is the gov.uk/DECC factsheet "Keeping the heat in" (EST figures, April 2016):
"Around a third of all heat in an un-insulated home is lost through the walls"; EWI on a 3-bed semi "could save £260 a year" (2016 prices).
energysavingtrust.org.uk returns 403 to fetches. Nothing supports "up to 40%", "35–40%", "£300–£600" or "two full EPC bands".
About 90 mentions on 16 pages; some "£300–£600" on the plastering pages are probably room prices, so do NOT sweep blindly.

**5 Nov, fourth round (Chris: "yes" to all):**
- **EWI savings rewritten site-wide** around the one sourced fact: "Around a third of the heat in an uninsulated home escapes through
  the walls (Energy Saving Trust)". Removed: "25-35%", "35–40%", "up to 40%", "30–40%", "£300–£600/yr", "two (full/or more) EPC
  bands", "pays for itself in 15-20 years", "payback 15–25 years", "£7,500–£15,000 over 25 years", "adds 5-10% to market value" (EWI page,
  faq, rendering-cost "estate agents cite 5–10%"). Savings questions now say we estimate it per property at the survey. Pages: ewi, faq, index,
  beighton, halfway, dry-lining + monocouche + plastering link cards, projects (desc + the auto-tag "30–40% Heat Saving" → "Insulated
  Walls"), pebbledash, llms.txt. NOT touched: "£300–£600" on plastering pages (room prices), "30-40% of plaster hollow" (repair rule),
  CSS gradient "40%". projects.html still says one Grenoside EWI job "EPC rating improved by two bands" (job-specific; ask Chris).
- **100m² detached silicone = £7,500–£9,000** (was £12,000) on index/faq/silicone page. render-repair's £7,500–£12,000 for a full
  RE-render (includes hack-off) left alone. The silicone estimator tiles still fit £75–£90/m².
- **About photo replaced:** `images/chris-glover-2026.webp` (750×900, 5:6 to match the 220×264 card, EXIF stripped, cropped to
  exclude the person beside him). The selfie is close, so the crop is a tight face portrait; it reads fine at card size. The old
  `chris-glover.webp` is kept in the repo but no longer referenced.

**5 Nov, final audit of the LIVE site (after bf09bb2):** 67/67 sitemap URLs 200 with no redirects; JSON-LD parses on every page; reviewCount
118 everywhere; 74 internal links, 139 images and 66 llms.txt links all 200; the private .md files 308 to / (not served). Browser crawl of all 67
at 390px: no JS errors, no broken images, no unclipped off-screen elements. No £65, monocouche £70–80, ECO4/GBIS, bill-%, £/yr, value-% or
"two decades" left anywhere.
Found, NOT fixed (left for next session):
- **Homepage META DESCRIPTION still says "Sheffield's most-reviewed plasterer & renderer — 100+ five-star Google reviews".** Held deliberately:
  it is the search snippet, and the GBP→homepage click read runs to 18 Nov. Change it with the copy trim after 18 Nov.
- **/monocouche-render-sheffield wobbles 16px sideways on phones** (scrollWidth 406 live). Cause: its 5 `.reveal-right` blocks animate in
  from translateX(40px) (`fadeRight`) and push past the right edge mid-animation; the CTA buttons ride along. Pre-existing since the page
  was built (7d21596, Mar 2026), not tonight's work. Locally it reads 390 because a fast scroll finishes the animations before measuring;
  catch it by measuring after EVERY wheel step. 11 pages use .reveal-right; only monocouche stuck wide in the crawl (ceiling showed 406 once
  from the hero zoom, then 390). Fix: `overflow-x:clip` on the sections holding .reveal-right (NOT on body; that breaks sticky).
- "most trusted" on 7 pages and "most reviewed" on 6 (unverified comparatives). crookes-sheffield: EWI "can move the rating up by one or two
  bands" (hedged, left). projects: Grenoside EWI "EPC rating improved by two bands" (job-specific, ask Chris). render-repair keeps
  £7,500–£12,000 for a full RE-render (includes hack-off), deliberately.
- Acrylic: Chris said "acrylic same" = leave it as it is.

**5 Nov, "fix the last things":**
- **Sideways wobble was on ALL 11 pages using `.reveal-right`**, not just monocouche (406px mid-animation on each, measured after every wheel
  step). Fixed with a page-local `section:has(.reveal-right){overflow-x:clip}` block marked `REVEAL-RIGHT-CLIP 2026-11-05` before `</head>`
  on the 11 pages; app.css untouched. All 11 now stay at 390 throughout scrolling; the slide-in content still lands fully on screen.
  ⚠ The final audit's crawl MISSED 10 of the 11 because it measured after scrolling finished. Always measure per step.
- **"most trusted" / "most reviewed" / "every major brand" removed site-wide** (17 places on 12 pages), including the homepage and
  plastering-sheffield META descriptions. That's a minimal edit during the GBP read window (only "'s most-reviewed" dropped; the rest of
  the snippet is unchanged). Monocouche + silicone now name the four approvals.
- projects: Grenoside EWI "EPC rating improved by two bands" → "fitted to improve the EPC rating". ⛔ The first try wrote "home's" inside
  a single-quoted JS string and broke the whole projects script ("Unexpected identifier 's'"). The gate caught it before shipping.
  **projects.html descriptions are JS strings: no apostrophes.**
- Local-only false alarm: 4 parallel browsers against `python3 -m http.server` fail image loads, which shows as broken logos and 1800–2000px
  widths. Sequential re-runs were clean. Check against live, or run sequentially.

### 7 Nov 2026 — the quote form also sends each enquiry to PlasterFlow (LIVE)
`get-quote.html` still posts to Formspree (email, unchanged), and **also** sends a copy with `navigator.sendBeacon` (text/plain, so no
CORS preflight to lose while the page navigates) to PlasterFlow's `website-enquiry` function with P&R's key `?t=7c8bdf8c…`. The function adds
an ordinary enquiry job (Enquiry tab + "Call to quote"). Details and the spam rules are in plaster-render-saas
`supabase/functions/website-enquiry/README.md`.
- The copy is sent INSIDE the existing submit handler, after the "tick at least one service" check passes, so a blocked submit sends nothing.
- Hidden honeypot `<input name="_gotcha">` (off-screen, tabindex -1). Formspree's own spam field, so it filters the emails too.
- Dropdowns go to PlasterFlow as the visible wording ("1 Month"); Formspree still gets the option codes ("1-month"), so the email is unchanged.
- ⚠ If you rename a form field, check the function's `ALIASES` still maps it (name/email/phone/postcode/address/propertyType/services/
  timeline/description are what it expects today).
- ⚠ Testing this form: intercept BOTH formspree.io and `functions\.supabase\.co` (a REGEX — the glob `**/functions.supabase.co/**`
  does not match the project subdomain). Otherwise a test submission emails Chris and lands a job in his LIVE account.
- Verified 7 Nov on the live page (WebKit iPhone + Chrome, both endpoints intercepted, interception proven on beacons).

### 7 Nov 2026 — "two videos but not showing" (how-we-apply) + the winter page clip
Reproduced in WebKit (iPhone 13 profile + desktop) and real Chrome on the LIVE page first. **Both videos worked**; what Chris saw:
- **Black boxes before tapping:** the YouTube cover sat over `src="about:blank"`, and the mp4 had `preload="none"` and no poster, so each
  box was a 72%-dark overlay on black. Now: Sandygate cover = `images/case-studies/sandygate-video-thumb.webp` (Chris's own upload; the
  YouTube maxres thumb cropped to the 960x720 picture, since the video is 4:3 with baked-in side bars). The mp4 has
  `poster=/images/case-studies/spraying-base-poster.webp` (the 9s frame: no scaffold firm's banner).
- **spraying-base.mp4 is filmed UPRIGHT:** 848x480 stored with rotation=-90 (`ffprobe ... stream_side_data=rotation`). The page put it in a
  16:9 object-fit:cover box, so playing it showed a thin middle slice with Chris's head cut off. Boxes are now `.vid-yt` 4:3 and `.vid-local`
  9:16, side by side at equal height (flex-grow 1.3333 : 0.5625 = their aspect ratios). Phones stack them, with the upright one max 300px wide.
  The old comment called it "Local MOV — landscape 16:9". ⚠ An ffmpeg frame grab comes out 480x848; a contact sheet that
  forces 16:9 hides that.
- **Two play buttons on desktop:** the native `controls` drew a grey play button behind ours. `controls` is now set only in playVid().
- **Second tap on Safari:** Safari (Mac + every iOS browser) blocks autoplay with sound in the YouTube frame, so our tap only loaded
  YouTube's own play button. ytSrc() adds `&mute=1` on iOS or Safari only (Chrome keeps sound). Verified the picture changes 3s after one tap
  in WebKit iPhone, WebKit desktop and Chrome 390/1280. NOT verified on a physical iPhone.
- Phones: a leftover `.vid-portrait{min-height:380px}` CLS guard made the YouTube box 380px tall. Removed (aspect-ratio reserves the space).
- Covers are now keyboard-usable (role=button, tabindex, Enter/Space).
- **rendering-in-winter:** the SR365 clip (o4SN4Qq7v9g, supplier's channel) is upright too. Its box is now 9:16 at max 300px, and the cover
  links YouTube's own maxres thumbnail (not re-hosted, because it's their upload); cover-cropping trims its black bars. Same iOS/Safari mute.
- FYI for Chris: the base-coat clip shows the scaffold firm's banner ("PEARCE WILL…", 0758… number) in most frames.
- s17-ewi-case-study has NO video: its "<video" is only in an HTML comment.

⏰ **Held until after 18 Nov** (the GBP→homepage read window is 29 Oct–18 Nov): trimming the repeated copy on the homepage
(service tiles / Quick Answer / 5-paragraph block / comparison cards / Why P&R all repeat deposit + warranty + systems).
Phone page is ~22.7k px. That changes what Google reads on the top organic page, so it waits.
Also open: the EWI savings figures are stated 4 ways ("up to 40%", "35–40%", "£300–£600", "two full bands"), unsourced.

### 2–4 Nov 2026 — categories done, Semrush read, 6 suburb pages rewritten, Bing unflagged
- **GBP categories audit DONE 2 Nov, no change.** Services audit started (23 custom services, all under
  Plasterer; plan = predefined Dry Wall Contractor chips in 3 batches, name only). Price mismatches between the
  GBP services and the site are listed in `seo-ranking-tracker.md` (2 Nov section).
- **Semrush free plan calibrated against GSC:** volumes match, traffic ~2.8x high, local positions fiction. Top
  competitors rwproplastering (Gleadless S12) and bwpplastering (Ecclesall Rd S11) win the MAP PACK by proximity;
  their links are junk apart from Yell. P&R's real gap is organic pos 7–9 on `plasterers sheffield` /
  `plasterer sheffield` / `plasterers in sheffield` (1,831 impressions, 10 clicks in 3 months).
- **"Crawled - currently not indexed" = 6 suburb pages** (loxley, ecclesfield, southey, mosborough,
  crystal-peaks, woodseats). Technically clean. ⛔ Link count is still NOT the cause (see 25 Aug above) — I
  said it was before reading this file; read this file before diagnosing indexing. Fix shipped 4 Nov
  (8469f6f, c2926cf): Southey had been a find-and-replace of Parson Cross (65% overlap → 16%); all six got
  sourced local history + the indoor-winter angle (Artex tested pre-2000, lath and plaster linked); Mosborough,
  Crystal Peaks, Southey, Loxley added to the area pills on 8 service pages; dateModified + lastmod set to
  2026-11-04 on the 6 only. Chris requested indexing on all 6 the same day. **Read early Dec.**
- ⚠ `sync-dates.py --check` now wants to restamp 64 pages to 28 Oct because the mobile call bar touched every
  page. That bar is not a content change, so I did NOT run it; dates were set by hand on the 6 rewritten pages.
  Decide before the next full run (raise TRIVIAL_LINES or skip that commit).
- ⚠ Woodseats para 2 claims "We've worked on a number of Woodseats properties and can show you examples" —
  pre-existing, unverified; asked Chris 4 Nov, no answer yet.
- **Bing Places:** duplicate flag removed 4 Nov, listing Pending Publish; Chris replied the GBP address is NOT
  hidden. When live: fix blank address/email + categories (`CITATIONS-NAP.md`).
- **Apple Business Connect** still blocked on document proof (case 102979211706, idle since 29 Sep): the Simply
  Business certificate has no address; best options are the policy schedule (if it shows Rocher Close) or an
  HMRC letter once the registered office moves off Lishmans' address (still Chapeltown at Companies House, 4 Nov).

### 28 Oct 2026 (later) — suburb-page traffic, GBP link test closed, link moved back, categories audit started
- **Suburb pages barely get clicks:** 41 pages = 47 GSC clicks / 2,939 impr in 3 months to 26 Sep (homepage alone
  167 / 12,195). Only Chapeltown (pos 55), Hillsborough (28), Beighton (35) have impressions worth chasing.
  Don't blanket-edit the 41 (doorway risk) — per-page work needs a per-page Queries export from GSC.
- **GBP link test closed** — full table in `seo-ranking-tracker.md`. Listing clicks moved to Grenoside as expected
  (27 at pos 3.8) but the homepage did NOT climb organically. Chris then spotted the Grenoside page is a far weaker
  landing page (2 prices vs 43, 1 review vs 3, a village hero for citywide map clickers) → **GBP Website link moved
  back to `/?utm_source=google&utm_medium=organic&utm_campaign=gbp`** the same day (pending Google review then).
- **Categories audit started** (tracker, 28 Oct section): Plasterer + Stucco / Dry Wall / Insulation contractor;
  Building contractor has vanished; still reading Google's dropdowns before choosing anything.

### 28 Oct 2026 — mobile Call / WhatsApp bar on every page
- Fixed bottom bar under 1024px on all **69 public pages**: **Call Chris** (`tel:+447595399525`) and **WhatsApp a
  photo** (`wa.me/447595399525`, prefilled "Hi Chris, I'd like a quote. Here are some photos of the job:").
  Hidden on desktop. Prompted by a Gemini audit — the one real gap in it: the site had **zero** WhatsApp links.
- **Self-contained block** (own `<style>` + `<nav class="mcb">`) injected before `</body>`, marker comment
  `MOBILE-CONTACT-BAR v1` — deliberately NOT in app.css, so it reaches the 10 pages that don't load it and needs
  no re-hash. To change it, edit all 69 blocks with one Python pass (the marker makes them findable).
- `body` gets `padding-bottom` under 1024px so the footer clears it; `z-index:45` keeps it under the headers and
  the self-contained pages' full-screen menu (z 99).
- Clicks fire GA4 events `mobile_bar_call` / `mobile_bar_whatsapp` (no gtag events existed before) — read them
  in GA4 → Events after a couple of weeks.
- Verified over http at 390px on all 69: bar flush to the bottom, both buttons 48px and on top at their centre,
  no wrapping, no sideways scroll, last footer text above the bar at page end, no page errors; hidden at 1280px.
  Phone menu opened on index/get-quote/pricing/nether-edge — menus unaffected. Screenshots looked at.
- Gemini's other claims were checked and mostly wrong (no 10-year guarantee anywhere, schema already present,
  calculator exists on /pricing). Skipped on evidence: 0114 number, keyword review replies, weekly posts.
- Gemini's longer second pass (same day) added nothing to do: its schema snippet would duplicate/contradict the
  existing nodes (reviewCount 100); "area code = proximity signal" is unproven; images are already 100% WebP
  (388); no 10-year guarantee exists. ⬜ **Open idea only:** a before/after drag slider — before photos exist
  (`images/case-studies/*before*`: pebbledash, wentworth, millhouses-ewi, repair-blown, silicone-render), but
  only worth it if a pair shares the same camera angle. Not checked yet; Chris parked it 28 Oct.
