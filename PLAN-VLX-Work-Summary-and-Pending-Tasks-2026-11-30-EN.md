# VLX — Work Summary & Pending Tasks

_Last updated: 2026-11-30_

## 1. Work completed

| # | Workstream | Status | Blocked by / Owner |
|---|---|---|---|
| 1.1 | PostHog review | 🟡 Pending validation | Sebastián |
| 1.2 | ASO (VLX & COUNTiT apps) | 🟡 Pending team handoff | SEO team → Dev/Product team |
| 1.3 | Blog template embeds inventory | ✅ Done | — |
| 1.4 | Cross-domain measurement | 🟡 In progress | Miki |
| 1.5 | PageSpeed review | 🟡 Diagnosed, fix blocked | Miki (measurement tests) |
| 1.6 | ChatGPT Business Hub optimization | 🟡 Partially done | SEO team |

### 1.1 PostHog review

- **What was done:** Reviewed the PostHog implementation on the site. The tracking code is implemented correctly.
- **Finding:** Since the code is fine, the most likely reason events are not being recorded is a configuration inside the PostHog tool itself — the domain may not be included in the project's allowed/authorized domains.
- **Next step:** Review the PostHog project settings with Sebastián to confirm whether the domain is included and add it if missing.

### 1.2 ASO (App Store Optimization)

- **What was done:** Created a document with all the information the team needs to apply the pending fixes:
  - Updating the app store links/URLs.
  - General listing optimization.
- **Guide:** [ASO-VLX-COUNTiT-App-Store-URLs-and-Listing-Optimization-2026-11-20-EN.md](https://github.com/vlx-seo/vlx-seo-plan/blob/main/ASO-VLX-COUNTiT-App-Store-URLs-and-Listing-Optimization-2026-11-20-EN.md)
- **Next step:** Share the guide with the team so they can implement the changes.

### 1.3 Blog posts that need templates (re)implemented

- **What was done:** Built the list of blog posts that need their templates re-implemented (broken embeds from the migration) or implemented for the first time.
- **Plan:** [PLAN-VLX-Blog-Template-Embeds-2026-11-25-EN.md](https://github.com/vlx-seo/vlx-seo-plan/blob/main/PLAN-VLX-Blog-Template-Embeds-2026-11-25-EN.md)
- **Next step:** Execute the plan in the CMS.

### 1.4 Cross-domain measurement

- **Status:** Work still needs to be finished.
- **Blocked by:** Pending on Miki's side.
- **Next step:** Close it out once Miki completes their part.

### 1.5 PageSpeed review

- **What was done:** Reviewed PageSpeed performance.
- **Finding:** The likely cause of the performance drop is the **duplicate implementation of measurement scripts** (the same tracking loaded more than once).
- **Blocked by:** The fix depends on Miki finishing their measurement tests, so we don't break tracking while cleaning up the duplicate scripts.
- **Next step:** Once Miki's tests are done, remove the duplicate scripts and re-run PageSpeed to confirm the improvement.

### 1.6 ChatGPT Business Hub optimization

- **What was done:** Optimized the site/business description in the ChatGPT Business Hub profile.
- **Pending:**
  - Add images to the profile.
  - Decide whether we need to create products within the profile.

## 2. Pending tasks

_Dates will be added in a later version._

### 2.1 HeyDay — VLX in Google AI Search

- **Source plan:** [PLAN-VLX-Google-AI-Search-Work-Plan-2026-11-19-EN.md](https://github.com/vlx-seo/vlx-seo-plan/blob/main/PLAN-VLX-Google-AI-Search-Work-Plan-2026-11-19-EN.md)
- **Context:** VLX is visible for brand searches but does not appear in AI answers for category queries.

**Quick fixes and baseline**

- [ ] Fix the "savings vs Spectora" claim on `/home-inspection-software/` so it compares annual vs annual pricing ($262/yr).
- [ ] Update the InterNACHI blog post link to `/internachi/`.
- [ ] In Google Search Console, confirm *Search generative AI* is set to Include and export the first Generative AI baseline.
- [ ] Send VLX the decisions memo (D1–D8).
- [ ] Add App Store, Capterra and Software Advice to the Organization `sameAs`.
- [ ] Run the AI Mode / AI Overview query tests: 6 category, 4 specialty and 2 "VLX vs Spectora" queries.
- [ ] Resolve the overlap between the two rebrand URLs: choose the primary one, then canonicalize or differentiate the other.
- [ ] Push the KYPiT / AI-tier claims fix.
- [ ] Align the founding year: `/about-us/` says 2018 and the schema says 2020. Needs decision D1.
- [ ] Check that "formerly Visualogyx" appears consistently across all listings. Needs decision D4.

**Comparison pages and reporting**

- [ ] Send legal the list of claims on the `/compare` and `/vs` pages.
- [ ] Publish the monthly AI visibility report (GSC Generative AI data plus the query-test log).
- [ ] For `/compare/vlx-vs-safetyculture/` and `/compare/vlx-vs-goaudits/`, either 301 them to the new blog posts or refresh and index them after legal review.
- [ ] Re-run the full test and compare it with the 2026-11-12 snapshot.

**Mentions, reviews and video**

- [ ] Build a pitch list of home-inspector roundups and enterprise listings.
- [ ] Write a video brief for each priority category.
- [ ] Create the official InterNACHI forum profile and start participating (HD).
- [ ] Write a community plan for r/homeinspectors and Inspector Outlet (HD).
- [ ] Set up the review-invitation program and send the first wave of invites. Needs decision D5.
- [ ] Embed the videos HD publishes, with `VideoObject` markup.

**Expert content**

- [ ] Shortlist the first 6 templates and write their briefs: SOP, fire extinguisher, incident report, vehicle inspection, RCA and risk assessment.
- [ ] Publish the templates in two batches of 3 pages.
- [ ] Create the wind mitigation inspection software specialty page and turn on its hub link.
- [ ] Create the TREC inspection software specialty page, only if Texas is in scope (decision D2).
- [ ] Refresh the enterprise pillar pages ("inspection audit software" / "field inspection software") with first-hand examples.
- [ ] Hold a quarterly review to decide which categories to keep or adjust and plan the next content wave.

### 2.2 Mitti (SafetyCulture) competitor plan

- **Source:** [COMPETITOR-AUDIT-Mitti-SafetyCulture-EN.md](https://github.com/vlx-seo/vlx-seo-plan/blob/main/COMPETITOR-AUDIT-Mitti-SafetyCulture-EN.md)
- **Context:** SafetyCulture rebranded as Mitti. Its SEO advantage comes from three things: a large programmatic template/checklist library, a commercial "best X software" / "X alternative" layer, and strong hub-and-spoke internal linking with schema.

**Quick wins**

- [ ] **QW1:** Complete the `Organization` block (logo, `sameAs`, contactPoint, foundingDate) and add `WebSite` schema with `SearchAction`. This overlaps with the HeyDay `sameAs` and founding-year tasks.
- [ ] **QW2:** Add `FAQPage` and `BreadcrumbList` schema to the `/checklists/` pages and the key blog pages.
- [ ] **QW3:** Reformat the checklist titles to `Free [X] Template | PDF | Visualogyx`.
- [ ] **QW4:** Add contextual internal links and visible breadcrumbs inside each cluster.
- [ ] **QW5:** Decide the AI-bot policy in `robots.txt` (GPTBot / ClaudeBot / PerplexityBot) and align it with how the ALB handles bots.
- [ ] **QW6:** Rework the commercial pages that get about 0 clicks into the comparison format: table, pricing and FAQ.
- [ ] **QW7:** Serve images as WebP/AVIF and confirm they lazy-load.

**Roadmap**

- [ ] Measure the gap: count VLX's checklist, app and comparison URLs and compare them with Mitti's.
- [ ] Define reusable page templates for checklists, "best X software" pages and comparisons, with the H2 structure and schema built in.
- [ ] Build the nested `/checklists/{category}/{slug}` structure with breadcrumbs and long-form pages that include a downloadable PDF.
- [ ] Add a commercial layer of "best X software" listicles and "{competitor} alternative" pages (see §2.3).
- [ ] Publish Spanish-language technical and compliance content where Mitti only has English.

### 2.3 Comparison content (weekly blog posts)

**Already live:** CompanyCam, AI home inspection platforms, Spectora, HomeGauge.

**Pending posts**

- [ ] SafetyCulture / Mitti alternative: the draft is ready; re-verify Mitti's prices before publishing.
- [ ] GoAudits alternative: the draft is ready; re-verify it before publishing.
- [ ] Home Inspector Pro alternative.
- [ ] ScribeWare alternative.
- [ ] Lumiform alternative.
- [ ] TapInspect / Inspector Toolbelt alternative.
- [ ] GoCanvas alternative.
- [ ] Fulcrum alternative (field inspection).
- [ ] "Best home inspection software" listicle.
- [ ] Fluix / EHS Insight alternative.
- [ ] Refresh the published posts (Spectora, HomeGauge, CompanyCam, Mitti, GoAudits): re-verify competitor prices and features.

**Rules:**
- Validate each post's main keyword in Ranki before writing. It must have measured search volume.
- If a keyword has no measured volume, replace the post with the next competitor on the HeyDay list: InterNACHI Practice Software, 1factory, Xenia or MaintainX.

### 2.4 Service page corrections

#### `/home-inspection-software/` ↔ `/home-inspectors/`

- [ ] **Merge `/home-inspectors/` into `/home-inspection-software/`.** Both pages cover very similar topics, and `/home-inspectors/` is older with more authority, so it takes almost all the traffic. To centralize that traffic on the home-inspection page:
  - Move the useful content from `/home-inspectors/` into `/home-inspection-software/`.
  - 301-redirect `/home-inspectors/` to `/home-inspection-software/`.
  - Update internal links and the sitemap.

#### `/digital-inspections-software/` (parent page)

- [ ] Rewrite the H1 so it doesn't read "digital inspection software for inspections".
- [ ] Use the main keyword more often: right now it appears very little. Add it to more body copy and at least one H2.
- [ ] Add a section that links to [`/blog/digital-inspection-vs-physical-inspection/`](https://vlx.ai/blog/digital-inspection-vs-physical-inspection/), so the cluster's parent page is clear.
- [ ] In that blog post, change the anchor that links to this page to the page's **main keyword**, since it currently uses a different keyword, and move the link higher up in the content.

#### `/digital-inspections-software/virtual/`

- [ ] **Make the page consistent.** The breadcrumb says "remote", but the page is only optimized for "virtual". There are two options:
  - **Option A:** add remote-related keywords to the copy, H2s and FAQ.
  - **Option B:** split virtual and remote into separate pages and update the breadcrumbs so each one matches its intent.
- [ ] In the blog posts about virtual/remote inspections, link to this page with its main keyword as the anchor.

### 2.5 Cross-page internal linking with conversion keywords (all service pages)

- [ ] **Review and fix every service page.** Some pages have sections that link to other service pages using those pages' **conversion keywords**. This sends ranking signals to the wrong page; for example, `/inspection-companies/` takes traffic that belongs to the remote page.
  - Each conversion keyword should be used prominently only on its own target page.
  - Cross-links should use descriptive or secondary anchors.

### 2.6 Other pending items

- [ ] **Long-tail keyword research for AI:** find the conversational, question-style queries people use in AI search.
- [ ] **KPI redefinition:** update the project KPIs to match the current priorities: AI visibility, comparison content and service-page consolidation.
