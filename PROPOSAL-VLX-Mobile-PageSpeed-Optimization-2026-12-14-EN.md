# vlx.ai — Mobile PageSpeed Optimization Proposal

**Date:** December 14, 2026
**Scope:** Mobile performance on vlx.ai (Core Web Vitals: INP, LCP, TTFB)
**Status:** Proposal. Nothing in this document has been implemented yet.
**Last verified live:** December 14, 2026 (site build `2275c76`, GTM container version 24, PostHog remote config, `master` code).

---

## 1. Summary

The duplicate measurement tags are gone. Since release #200 (December 8, which includes PR #197), the site code no longer loads GA4, Google Ads, the Meta Pixel, Ahrefs or Clarity directly. GA4, Google Ads, the Meta Pixel and Ahrefs load **only through Google Tag Manager**. Clarity was removed from GTM as well (version 22). That cut the Google tag downloads from 4–5 per page to 2.

It did not fix mobile on its own. In the lab on December 14, the home page scores **85 on mobile** and oil & gas **83**. Total Blocking Time on oil & gas is still 580 ms. On December 10, Google's real-user data failed on **INP (305 ms; the target is 200 ms or less)**. Desktop passes.

What is left breaks down into three causes:

1. **GTM is still the heaviest third party, even with no duplicates.** It takes about 400–420 ms of mobile CPU on every page. The cost comes from what runs inside the container: GA4 enhanced-measurement listeners, the Meta Pixel and Ahrefs.
2. **Our own JavaScript is heavier than GTM.** The mobile menu and the animation library run on every page and slow down taps.
3. **The first load is slow.** The server takes about 1 s to respond, render-blocking CSS adds an estimated 0.9 s, and the page markup is large.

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

### P1-1. Take framer-motion out of the shared bundle (code)

**Problem.** framer-motion sits in a shared chunk (`7618-*.js`, 116 KB) that loads on every page, because the Navbar imports it. On mobile that chunk cost about 880 ms of script evaluation in the December 10 lab run.

**Fix.**
- Once P0-1 removes framer-motion from the Navbar, check that no other above-the-fold component on the shared layout imports it.
- Where an animation is still needed, use `LazyMotion` + `domAnimation` with `m.` components, or load the animated component with `next/dynamic`.
- Move the remaining scroll and entrance animations to the existing `Reveal` primitive (IntersectionObserver + CSS), as PR #106 already did on mobile.

**Expected impact.** About 100 KB less JavaScript on every page and less main-thread time before the first tap.

**Owner:** Dev. **Effort:** M.

### P1-2. Cut server response time (infrastructure)

**Problem.** The real-user TTFB on mobile is 1.0 s. The HTML is served with `Cache-Control: s-maxage=31536000`, but no CDN caches it: CloudFront only sits in front of `static-marketing.vlx.ai`, not `vlx.ai`. It is compressed with gzip, not Brotli.

**Fix.**
- Put CloudFront (or the existing CDN) in front of `vlx.ai` HTML, with on-demand invalidation from the existing Payload revalidation hook.
- Enable Brotli for HTML.

**Expected impact.** TTFB could drop from about 1 s to well under 0.3 s for cached pages, which lowers FCP and LCP by about the same amount.

**Owner:** Dev / DevOps. **Effort:** M.

### P1-3. Remove render-blocking CSS

**Problem.** Three CSS files block the first paint. PageSpeed estimates 920 ms of savings on mobile.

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
- Remove `priority` from the logo and the badge.
- Serve the logo as an SVG or with `unoptimized` fixed sizes, so it doesn't need a large srcset.

**Expected impact.** The hero image arrives sooner. Home mobile LCP target: under 2.5 s in the lab.

**Owner:** Dev. **Effort:** XS.

### P2-1. Reduce page weight and DOM size

**Problem.** The home HTML is about 430 KB: about 346 KB of markup plus the React Server Components payload. It has about 2,100 elements and 92 images, many of them mega-menu thumbnails rendered on every page.

**Fix.**
- Render mega-menu images and panels only when the menu opens on desktop.
- Lazy-render long below-the-fold sections.

**Expected impact.** Less HTML to download and parse, and faster hydration.

**Owner:** Dev. **Effort:** M.

### P2-2. Smaller items

- **Legacy JavaScript (43 KiB).** Set a modern `browserslist` (for example `defaults and fully supports es6-module`), so Next stops shipping transforms for old browsers.
- **Non-composited animations (5 elements).** Animate only `transform` and `opacity`. Avoid animating `height`, `width`, `top` or `box-shadow`.
- **Cache lifetimes (160 KiB).** These are mostly third-party files loaded by GTM (`gtm.js`, `fbevents.js`, Ahrefs) whose cache lifetimes we don't control. No action beyond P0-2.

---

## 4. Suggested order and owners

| # | Item | Owner | Effort | Main metric |
|---|---|---|---|---|
| 1 | P0-2 GA4 enhanced measurement + Ahrefs/Meta triggers | Analytics (Miki) | S | INP, TBT |
| 2 | P0-3 PostHog client options | Dev | XS | INP |
| 3 | P0-1 Mobile menu without framer-motion | Dev | M | INP |
| 4 | P1-4 Hero image priority | Dev | XS | LCP |
| 5 | P1-3 Inline CSS | Dev | S | FCP, LCP |
| 6 | P1-1 framer-motion out of shared bundle | Dev | M | INP, TBT |
| 7 | P1-2 CDN for HTML + Brotli | Dev / DevOps | M | TTFB, LCP |
| 8 | P2 items | Dev | S–M | TBT, LCP |

Item 1 needs no deploy (GA4 admin + GTM publish). Items 2–6 can ship as one PR to `dev`.

---

## 5. Visual impact

None of these fixes changes the design: colors, typography, layout, copy and images stay the same. Some animations may look slightly different.

**No visible change**
- **GTM, GA4 and PostHog changes (P0-2, P0-3).** These are measurement scripts with nothing on screen. The Zoho chat widget already appears a few seconds after load, and that stays the same.
- **CDN and Brotli for HTML (P1-2).** Pages only arrive faster. One non-visual caveat: cache invalidation has to be wired to the CMS, or a published change could take a while to show.
- **Hero image priority (P1-4).** The images are the same; only the download order changes. If the logo moves to SVG, it must match the current PNG exactly. If there is no SVG, keep the PNG.
- **Legacy JavaScript (P2-2).** Nothing visible.

**Subtle animation differences (to be reviewed)**
- **Mobile menu (P0-1).** The menu still opens and closes with an animation, but in CSS instead of framer-motion. Done well it looks the same; the speed or easing may differ slightly.
- **Scroll entrance animations (P1-1).** This is where a difference is most likely. Fade and slide-in effects move to CSS, with similar but not necessarily identical timing. On mobile this was already done in PR #106 with no visible difference. Desktop can keep framer-motion as it is.
- **Non-composited animations (P2-2).** Some hover and shadow effects are rebuilt with `transform`/`opacity`. Tuned well, the difference is almost invisible.

**Visual risk if done wrong**
- **Inline CSS (P1-3).** Next's built-in `inlineCss` option changes nothing visible. A hand-made "critical CSS only" split can briefly show unstyled content if something above the fold is left out. That is why the proposal starts with the built-in option.
- **Mega-menu and below-the-fold sections (P2-1).** On desktop, mega-menu thumbnails would load when the menu opens and could take a split second to appear. Sections that render later need their space reserved, so the page does not jump (CLS).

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
