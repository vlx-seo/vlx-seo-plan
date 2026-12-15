# vlx.ai — Mobile PageSpeed Optimization Proposal

**Date:** December 14, 2026 (updated December 15 after a full server and site check)
**Scope:** Mobile performance on vlx.ai (Core Web Vitals: INP, LCP, TTFB)
**Status:** Proposal. Nothing in this document has been implemented yet.
**Last verified live:** December 15, 2026 (284 sitemap URLs, site build `2275c76`, GTM container version 24, PostHog remote config, `master` code).

---

## 1. Summary

The duplicate measurement tags are gone. Since release #200 (December 8, which includes PR #197), the site code no longer loads GA4, Google Ads, the Meta Pixel, Ahrefs or Clarity directly. GA4, Google Ads, the Meta Pixel and Ahrefs load **only through Google Tag Manager**. Clarity was removed from GTM as well (version 22). That cut the Google tag downloads from 4–5 per page to 2.

It did not fix mobile on its own. In the lab on December 14, the home page scores **85 on mobile** and oil & gas **83**. Total Blocking Time on oil & gas is still 580 ms. On December 10, Google's real-user data failed on **INP (305 ms; the target is 200 ms or less)**. Desktop passes.

What is left breaks down into four causes:

1. **The site sends key content hidden and waits for JavaScript to show it.** The home video card arrives shrunken and semi-transparent. On 147 of the 284 sitemap URLs, the H1 arrives fully transparent. On a slow phone this delays what the visitor sees.
2. **GTM is still the heaviest third party, even with no duplicates.** It takes about 400–420 ms of mobile CPU on every page. The cost comes from what runs inside the container: GA4 enhanced-measurement listeners, the Meta Pixel and Ahrefs.
3. **Our own JavaScript is heavy too.** The mobile menu is slow to respond on every page, and the home page never goes idle because of decorative animations.
4. **The first load is slow, but not because of the server.** The server answers almost instantly on 281 of 284 URLs. The delay comes from distance and connection setup with no CDN in front of the HTML, plus render-blocking CSS and large markup.

This proposal lists the fixes in priority order, with an owner for each.

---

## 2. Where we are

### Lab results (PageSpeed Insights, one run per page)

| Page | Mobile score Dec 10 → Dec 14 | Mobile LCP (Dec 14) | Mobile TBT (Dec 14) | Desktop score (Dec 14) |
|---|---|---|---|---|
| Home (`/`) | 79 → **85** | 2.8 s | 380 ms | 89 |
| Oil & gas (`/digital-inspections-software/oil-and-gas/`) | 86 → **83** | 2.0 s | 580 ms | 98 |
| Home inspection software (`/home-inspection-software/`) | 97 → **96** | 2.0 s | 160 ms | 97 |

Single lab runs vary by several points. The home page improved, but the other two moved within normal noise. Oil & gas still blocks the main thread for more than half a second.

### Real-user data (Chrome UX Report, vlx.ai origin, mobile, 28 days)

| Metric | Dec 10 | Dec 14 |
|---|---|---|
| LCP | 2.4 s (pass) | 2.4 s (pass) |
| **INP** | **305 ms (fail)** | **N/A (not enough data)** |
| CLS | 0 (pass) | 0 (pass) |
| TTFB | 1.0 s | 1.1 s |

On December 14 PageSpeed shows the mobile origin as **"Passed"**. That is only because Google does not have enough INP samples for this 28-day window, so it leaves INP out. **It is not a real pass.** Desktop passes, with INP at 85 ms on December 10.

The tag clean-up only shows fully in field data around **January 7, 2027**, once the whole 28-day window comes from after December 8.

Mobile is 67% of organic clicks, so INP on mobile is the metric that matters most.

### Where each tag lives (verified live on December 14)

- **Site code** (`master`, build `2275c76`):
  - The GTM loader (`GoogleTagManager.tsx`) with Consent Mode defaults.
  - `GtmBridge.tsx`: sends the form conversions and in-site navigation hits through the libraries GTM already loaded. It loads no library itself.
  - The OpenAI pixel, only after "Accept".
  - PostHog (npm library).
  - **No direct gtag.js, `fbevents.js`, Ahrefs, Clarity or Zoho script in the code.**
- **GTM-MFLSTQJ, published version 24:**
  - **Google tags:** Google tag for Ads `AW-10991317596`, and both GA4 streams with **enhanced measurement**: page view, scroll, outbound click, form interaction, video, site search and file download. Plus the Calendly conversions (Ads + GA4 `demo_scheduled`) and the trial conversions.
  - **Ahrefs Analytics:** custom HTML tag that fires on **Initialization**, for every visitor.
  - **Meta Pixel Base:** custom HTML tag.
    - It does not load after "Decline".
    - It loads `fbevents.js` (104 KB) for visitors who have not chosen yet, with consent revoked, so no hits are sent.
    - The Calendly Meta event requires `ad_storage`.
  - **Zoho SalesIQ:** custom HTML tag, loads on the first interaction or after a few seconds (about 8.5 s in the test).
  - **Complianz consent template:** decided to keep.
  - **Clarity:** deleted in version 22.

Network check in Chrome on December 14, on oil & gas:
- **With "Decline":** only GTM, the 2 Google tags, Ahrefs, PostHog and Zoho load.
- **With no choice yet:** the same, plus `fbevents.js` (no Meta hits sent).

### Where the mobile CPU time goes (home page, December 14)

| Source | Main-thread time | Notes |
|---|---|---|
| vlx.ai first-party JS | ~1.6 s of script execution | Next.js runtime, framer-motion chunk (~116 KB), page code |
| Google Tag Manager | ~420 ms | `gtm.js` (215 KB compressed, ~690 KB uncompressed) plus the 2 Google tags it loads |
| Meta Pixel (`fbevents.js`) | ~70 ms | Loaded by GTM for visitors who have not declined, 104 KB |
| PostHog | ~27 ms | Still downloads `surveys.js` (53 KB) and `dead-clicks-autocapture.js` (11 KB), see P0-3 |
| Ahrefs Analytics | small | Loaded by GTM at Initialization |
| Zoho SalesIQ | deferred | Loads several seconds after page load; not a lab cost |

PageSpeed also flags:
- **11 long main-thread tasks.**
- Render-blocking CSS (estimated saving 930 ms).
- 358 KiB of unused JavaScript.
- 43 KiB of legacy JavaScript.
- 4 animations that are not GPU-composited.

### Server and site check (December 15)

**The server is healthy.**
- All 284 sitemap URLs return 200.
- 281 are served from the Next.js cache, with a median response of 111 ms on an open connection. That is about one network round trip, so server processing is close to zero.
- HTTP/2, TLS 1.3 and one-year caching on the JS, CSS and font files are all in place.
- 40 above-the-fold images tested on 9 pages: no errors and no hangs.

**What does slow pages down:**

| Finding | Where | Fix |
|---|---|---|
| Main content sent hidden until JavaScript runs | Home video card; H1 on 147 URLs | P0-4 |
| Decorative animations that never stop | Home | P1-5 |
| No CDN in front of the HTML; every new visitor pays the full connection cost | All pages | P1-2 |
| 3 pages rebuilt on every visit (median 412 ms, up to 649 ms) | `/blog/`, `/home-inspection-software/blog/`, `/about-us/contact/` | P1-6 |
| 1.2 MB hero video requested on phones | `/home-inspection-software/` | P2-2 |

**How much is ours and how much is third-party.** Median Total Blocking Time of 5 runs per variant, with a 4× CPU slowdown and slow 4G:

| Page | All scripts | Without third parties |
|---|---|---|
| Oil & gas | 4.2 s | 1.8 s |
| Home inspection software | 3.5 s | 2.1 s |
| Blog | 4.7 s | 1.4 s |

This test is much harsher than PageSpeed, so **compare the two columns with each other, not with PageSpeed scores**. Third parties add between 40% and 70% of the blocking time, and the rest is our own code. The home page is not in the table: it was so busy that GTM had not started by the end of the test window, so the two variants were not comparable.

### What we already know about INP

The A/B lab test from December 1 (mobile emulation, 4× CPU slowdown) gave these results on oil & gas:

- With every script: INP 440 ms.
- Without GTM: 384 ms.
- Without any third party: 328 ms.

In every scenario, **the slowest taps were the mobile menu button and the menu's accordion arrows** (180–450 ms of processing). Third parties push INP over the limit, but even without any of them the menu is already too slow.

---

## 3. Proposed fixes

Priorities: **P0** = biggest INP impact, do first. **P1** = clear win, next sprint. **P2** = worthwhile, lower impact.

### P0-1. Make the mobile menu fast (code)

**Problem.** `src/components/layout/Navbar.tsx` is a single client component of about 1,300 lines. Opening the menu and each accordion uses framer-motion `AnimatePresence` with an animated `height: "auto"`. The browser has to measure and redo the layout on every frame, and the page also sets `document.body.style.overflow`. These are the slowest taps on the site.

**Fix.**
- Replace the `motion.div` height animations with CSS. Use `grid-template-rows: 0fr → 1fr`, or a `transform`/`opacity` transition, toggled by a `data-open` attribute.
- Keep the mobile menu panel in the DOM, hidden, instead of mounting and unmounting it on every tap.
- Split the desktop mega-menu out of the mobile code path, so a phone does not hydrate desktop dropdown logic.
- Wrap non-urgent state updates in `startTransition`, so the button responds before the panel renders.

**Expected impact.** This is the single largest first-party INP cost, on every page. Target: menu taps under 100 ms of processing.

**Owner:** Dev. **Effort:** M (2–3 days including QA).

### P0-2. Slim down the GTM container (GTM-MFLSTQJ)

**Context.** This is not a duplicate-tag problem. That is solved: the site code no longer loads any tag directly, and every tag below loads **only from inside GTM**. The paused and legacy tags were also removed from the container (versions 22–24).

**Problem.** GTM is now the only source of tags, but the tags configured inside the container still cost about 400 ms of mobile CPU on every page. This section is about **how and when those GTM tags fire**, not about removing them:
- **The container file itself.** `gtm.js` is about 215 KB compressed (about 690 KB uncompressed), because it carries every tag, trigger and variable.
- **GA4 enhanced measurement (inside the GA4 tags in GTM).** It is on for both GA4 streams: scroll, outbound clicks, form interactions, video, site search and file downloads. Each adds document-level listeners that run on **every tap and scroll**, so they add to INP directly.
- **Ahrefs Analytics (a GTM tag, not in the site code).** It is a custom HTML tag in GTM, and its GTM trigger is **Initialization**, the earliest moment GTM can fire a tag. So it downloads and runs at the same time as the page content, for every visitor.
- **Meta Pixel (a GTM tag, not in the site code).** The "Meta Pixel Base" tag in GTM downloads `fbevents.js` (104 KB) for every visitor who has not declined, including those who have not chosen yet. For those visitors it sends nothing, because consent is revoked.

**Fix (all in GTM or GA4 admin; no change to the site code).**
- **GA4 enhanced measurement.** In each GA4 web stream, turn off the events no report uses. The likely candidates are form interactions, video, site search and file downloads. Keep page views. Keep scroll and outbound clicks only if someone reports on them. This is a GA4 admin setting.
- **Ahrefs Analytics.** Keep the tag in GTM, but change its trigger from **Initialization** to **Window Loaded**, or to a short timer like the Zoho tag. It still loads on every page, just after the content. Visit counts may drop slightly, because people who leave before the page finishes loading would no longer be counted.
- **Meta Pixel.** Optionally change the "Meta Pixel Base" tag so it downloads `fbevents.js` only after "Accept", instead of loading it with consent revoked. This saves 104 KB and about 70 ms for every visitor who never accepts. It is a marketing decision: with consent revoked those visitors send nothing anyway.

**Expected impact.** Roughly 100–250 ms less main-thread work at load, and lower INP on every tap and scroll.

**Owner:** Analytics (Miki owns Ads/Meta and publishes GTM; the GA4 stream settings need GA4 admin access). **Effort:** S.

### P0-3. Stop PostHog from downloading unused modules (code)

**Problem.** Every page downloads `surveys.js` (53 KB) and `dead-clicks-autocapture.js` (11 KB). The settings do not explain it:
- The PostHog project's remote config, checked live on December 14, already has **surveys off** and **dead clicks off** (`"surveys": false`, `"captureDeadClicks": false`).
- The code also sets `capture_dead_clicks: false`.

So the downloads come from the `posthog-js` client (1.360.2) itself, not from the project settings. They happen even with "Decline": the library loads on idle for every visitor and stays opted out until "Accept".

**Fix (in `src/lib/posthog-client.ts`).**
- Add `disable_surveys: true` to `posthog.init`. The marketing site runs no surveys.
- Find which client option still triggers the dead-clicks module, and turn it off.
- Check in the network panel that neither file loads.
- Keep web-vitals capture (`capturePerformance.web_vitals`): we use it to measure INP.

**Expected impact.** Small: two fewer scripts (64 KB) and fewer document-level listeners.

**Owner:** Dev. **Effort:** XS.

### P0-4. Send the main content visible from the server (code)

**Problem.** Two patterns hide content until JavaScript loads:

1. **Home video card (`VideoShowcase.tsx`).** The server always sends the desktop version, at 40% opacity and 70% size. `useIsMobile()` only detects a phone after JavaScript runs, and then React removes the card and inserts the mobile version. The image downloads in about 1 s but reaches its final state much later. In the slow-phone test, this pushed LCP from about 2 s to about 12 s in most runs. A comment in the code says the image must paint at full opacity on the first frame. That is not what happens.
2. **H1 and intro text on 147 of 284 URLs.** They are sent with `opacity: 0` and fade in once JavaScript runs. This affects `/pricing/`, `/product/`, `/demo/`, `/features/`, `/blog/` and its posts, and `/checklists/`, among others. The featured image on `/blog/` has the same problem: it downloaded in about 2.8 s and appeared at about 6 s.

**Fix.**
- Home card: render one version, visible from the start, and apply the desktop scroll effect only after mount on wide screens. Do not swap components with `useIsMobile()`.
- Remove the entrance fade (`FadeIn`, or `motion.div` with `initial={{ opacity: 0 }}`) from everything above the fold. Keep it below the fold.

**Expected impact.** The main content shows as soon as the HTML and CSS arrive. We expect this to be the largest LCP gain on slow phones, and it is a small change. The gain has to be confirmed on `dev`.

**Owner:** Dev. **Effort:** S.

### P1-1. Take framer-motion out of the shared bundle (code)

**Problem.** framer-motion sits in a shared chunk (`7618-*.js`, 116 KB) that loads on every page, because the Navbar imports it. On mobile that chunk cost about 880 ms of script evaluation in the December 10 lab run.

**Fix.**
- Once P0-1 removes framer-motion from the Navbar, check that no other above-the-fold component on the shared layout imports it.
- Where an animation is still needed, use `LazyMotion` + `domAnimation` with `m.` components, or load the animated component with `next/dynamic`.
- Move the remaining scroll and entrance animations to the existing `Reveal` primitive (IntersectionObserver + CSS), as PR #106 already did on mobile.

**Expected impact.** About 100 KB less JavaScript on every page and less main-thread time before the first tap.

**Owner:** Dev. **Effort:** M.

### P1-2. Put a CDN in front of the HTML (infrastructure)

**Problem.** Real-user TTFB on mobile is 1.0–1.1 s, although the server itself answers almost instantly. The time goes into distance and connection setup (DNS, TCP, TLS), plus redirects when a link is not the final URL. `vlx.ai` is served from one AWS region (Ohio) with no CDN: CloudFront only sits in front of `static-marketing.vlx.ai`. The HTML is compressed with gzip, not Brotli.

Optimized images (`/_next/image`) have the same gap. In the test, 10 of 40 images had to be generated on first request, with a median of 1.0 s and up to 2.2 s.

**Fix.**
- Put CloudFront in front of `vlx.ai` for HTML and `/_next/image`, with on-demand invalidation from the existing Payload revalidation hook.
- Enable Brotli for HTML.
- Point internal links and ads at the final URL (`https://vlx.ai/.../`, with the trailing slash). Each redirect adds at least one extra round trip.

More server capacity would not fix this: the servers are not the bottleneck.

**Expected impact.** Lower TTFB, and with it FCP and LCP, mostly for visitors far from Ohio. The exact gain has to be measured after launch.

**Owner:** Dev / DevOps. **Effort:** M.

### P1-3. Remove render-blocking CSS

**Problem.** Three CSS files block the first paint. The main one is 172 KB (about 23 KB compressed), and it comes from a second host (`static-marketing.vlx.ai`), so the browser opens another connection before it can paint. PageSpeed estimates 920 ms of savings on mobile.

**Fix.**
- Try Next.js `experimental.inlineCss` (available in Next 15.4), which inlines the CSS into the HTML.
- If that makes the HTML too large, inline only the critical above-the-fold CSS and load the rest without blocking.
- Remove unused CSS (18 KiB).

**Expected impact.** Faster FCP and LCP on mobile (up to about 0.9 s in the lab).

**Owner:** Dev. **Effort:** S (try the flag, measure, keep it or revert it).

### P1-4. Load the hero image first (home)

**Problem.** The home page preloads three images at the same priority: the logo (with a srcset up to 2048w for a 160 px slot), the hero video poster and the InterNACHI badge (still the case on December 14). Mobile LCP is 2.8 s in the lab (3.2 s on December 10).

**Fix.**
- Keep `priority` / `fetchPriority="high"` only on the hero poster.
- Remove `priority` from the logo.
- Add `loading="lazy"` to the InterNACHI badge in `VlxHomeBanner.tsx`. It is a plain `<img>` without it, so it gets preloaded.
- Serve the logo as an SVG or with `unoptimized` fixed sizes, so it doesn't need a large srcset.

**Expected impact.** The hero image arrives sooner. This only pays off together with P0-4, because today the image downloads early but is shown late. Home mobile LCP target: under 2.5 s in the lab.

**Owner:** Dev. **Effort:** XS.

### P1-5. Stop the home page's decorative animations when nobody sees them (code)

**Problem.** The home page never goes idle. With nobody touching it, it keeps the main thread about 20% busy on a desktop-class CPU and more than 90% busy with the 4× slowdown (headless test browser; a real phone with a GPU may be lower). The oil & gas and home inspection software pages sit near zero in the same test. Several animations run at once, on every frame, even off-screen:
- `AIRoadmapTeaser.tsx`: three blurred orbs and six floating dots.
- `InfiniteSlider.tsx`: the client logo carousel.
- `FeaturesAccordion.tsx`: two floating cards that are hidden on mobile but still animate.

Turning off any single one changes almost nothing. They have to be fixed together.

**Fix.**
- Pause them when off-screen (IntersectionObserver), and do not run the hidden cards on mobile.
- Move the logo carousel and the orbs to CSS `transform` keyframes.
- On mobile, leave the orbs and dots static.

**Expected impact.** With the browser's "reduce motion" setting on, idle CPU fell by about two thirds (198 → 68 ms per second). That means less battery use and more room for other scripts. **It did not make menu taps faster in the test** (408 vs 432 ms), so this does not replace P0-1.

**Owner:** Dev. **Effort:** S–M.

### P1-6. Cache the three pages that are rebuilt on every visit (code)

**Problem.** `/blog/` and `/home-inspection-software/blog/` use `dynamic = "force-dynamic"` and load up to 500 complete posts from the CMS each time. `/about-us/contact/` is rebuilt because it reads the `subject` URL parameter on the server.

**Fix.**
- Blog pages: request only the fields the cards need. This is safe to do right away.
- Then cache them with on-demand revalidation. `/blog/` is already in the revalidation list. First check on `dev` that a published post appears on every running server, because an earlier caching change was reverted.
- Contact: read `subject` in the browser, so the page can be static.

**Expected impact.** These pages go from about 400 ms to about 110 ms of response time.

**Owner:** Dev. **Effort:** S.

### P2-1. Reduce page weight and DOM size

**Problem.** The home HTML is about 430 KB: about 346 KB of markup plus the React Server Components payload. It has about 2,100 elements and 92 images. Of those, 40 are client logos (20 logos, duplicated by the carousel) and 21 are integration logos. The "Trusted by" section alone is about 79 KB of HTML. `/whats-new/` is even heavier, at 477 KB.

**Fix.**
- Serve the client and integration logos with one fixed size each, instead of a long list of sizes, and duplicate the carousel logos in the browser rather than in the HTML.
- Lazy-render long below-the-fold sections.
- Paginate or collapse older entries in `/whats-new/`.

**Expected impact.** Less HTML to download and parse, and faster hydration.

**Owner:** Dev. **Effort:** M.

### P2-2. Smaller items

- **Hero video on `/home-inspection-software/` (1.2 MB).** `HeroLoop.tsx` uses `preload="auto"`. On phones, show the poster first and load the video after the page has finished loading, or ship a smaller mobile file.
- **Legacy JavaScript (43 KiB).** Set a modern `browserslist` (for example `defaults and fully supports es6-module`), so Next stops shipping transforms for old browsers.
- **Non-composited animations (5 elements).** Animate only `transform` and `opacity`. Avoid animating `height`, `width`, `top` or `box-shadow`.
- **Cache lifetimes (160 KiB).** These are mostly third-party files loaded by GTM (`gtm.js`, `fbevents.js`, Ahrefs) whose cache lifetimes we don't control. No action beyond P0-2.

---

## 4. Suggested order and owners

| # | Item | Owner | Effort | Main metric |
|---|---|---|---|---|
| 1 | P0-4 Main content visible from the server | Dev | S | LCP |
| 2 | P0-2 GA4 enhanced measurement + Ahrefs/Meta triggers | Analytics (Miki) | S | INP, TBT |
| 3 | P0-3 PostHog client options | Dev | XS | INP |
| 4 | P0-1 Mobile menu without framer-motion | Dev | M | INP |
| 5 | P1-4 Hero image priority | Dev | XS | LCP |
| 6 | P1-5 Home decorative animations | Dev | S–M | CPU, battery |
| 7 | P1-6 Cache the three uncached pages | Dev | S | TTFB |
| 8 | P1-3 Inline CSS | Dev | S | FCP, LCP |
| 9 | P1-1 framer-motion out of shared bundle | Dev | M | INP, TBT |
| 10 | P1-2 CDN for HTML and images + Brotli | Dev / DevOps | M | TTFB, LCP |
| 11 | P2 items | Dev | S–M | TBT, LCP |

Item 2 needs no deploy (GA4 admin + GTM publish). Items 1 and 3–9 are code changes that go to `dev`. Ship them in small PRs, so each result can be measured.

---

## 5. Visual impact

None of these fixes changes the design: colors, typography, layout, copy and images stay the same. Some animations may look slightly different.

**No visible change**
- **GTM, GA4 and PostHog changes (P0-2, P0-3).** These are measurement scripts with nothing on screen. The Zoho chat widget already appears a few seconds after load, and that stays the same.
- **CDN and Brotli for HTML (P1-2).** Pages only arrive faster. One non-visual caveat: cache invalidation has to be wired to the CMS, or a published change could take a while to show.
- **Hero image priority (P1-4).** The images are the same; only the download order changes. If the logo moves to SVG, it must match the current PNG exactly. If there is no SVG, keep the PNG.
- **Legacy JavaScript (P2-2).** Nothing visible.

**Subtle animation differences (to be reviewed)**
- **Main content visible from the start (P0-4).** Headings above the fold no longer fade in on load; they are simply there. On mobile, the home video card no longer grows into place.
- **Home decorative animations (P1-5).** On mobile, the background orbs and dots stay still. The logo carousel keeps moving while it is on screen.
- **Mobile menu (P0-1).** The menu still opens and closes with an animation, but in CSS instead of framer-motion. Done well it looks the same; the speed or easing may differ slightly.
- **Scroll entrance animations (P1-1).** This is where a difference is most likely. Fade and slide-in effects move to CSS, with similar but not necessarily identical timing. On mobile this was already done in PR #106 with no visible difference. Desktop can keep framer-motion as it is.
- **Non-composited animations (P2-2).** Some hover and shadow effects are rebuilt with `transform`/`opacity`. Tuned well, the difference is almost invisible.

**Visual risk if done wrong**
- **Inline CSS (P1-3).** Next's built-in `inlineCss` option changes nothing visible. A hand-made "critical CSS only" split can briefly show unstyled content if something above the fold is left out. That is why the proposal starts with the built-in option.
- **Below-the-fold sections (P2-1).** Sections that render later need their space reserved, so the page does not jump (CLS).

**How we keep it safe**
- Scope animation changes to mobile.
- Compare before/after screenshots of the same pages on `dev` before anything goes to production.

---

## 6. How we will measure

- **Lab.** Run PageSpeed Insights on the 3 pages above, 3 runs each, and record the median. Run it before and after each change.
- **Field (the real goal).**
  - Search Console, Core Web Vitals report (mobile).
  - The Chrome UX Report for the vlx.ai origin. It needs 28 days after a change to show its full effect.
  - The baseline for the tag clean-up is **January 7, 2027**.
- **Early signal.** PostHog web-vitals events (INP per page), from visitors who accepted cookies. It shows the trend within days instead of weeks.

**Goals:**
- Mobile INP of 200 ms or less (p75, origin).
- Mobile LCP of 2.5 s or less.
- A mobile lab score of 90 or more on the home page and the main landing pages.
