# VLX — Work Summary & Pending Tasks

_Last updated: 2026-12-01_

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

_Source: service-page audits of 2026-11-30 / 2026-12-01 (GSC, GA4, Bing Webmaster Tools, Ranki, live crawl). US data. Volumes are Ranki US monthly searches._

**What applies to every service page**

- Together, the 21 service pages earned about **17 organic clicks from the US in 16 months**. All organic traffic to the site today is branded.
- Technically they are fine: 200 status, self-canonical, indexable, one H1, FAQ with `FAQPage`, and 1,480–2,100 words. KYPiT and COUNTiT are the exceptions (see below).
- **All 18 industry pages use the same section template** ("The Old Way vs. The VLX Way", "Why X Need VLX", "How X Use VLX", "Related", "More Than Software", "FAQ", "CTA"). A repeated template at scale is the pattern the November 2026 core update penalized. Almost every industry page lost 15–50 positions on Nov 13–14; only `/field-operations/` and `/manufacturing/` held.
- **Almost no blog post or checklist links to a service page** (0–1 editorial in-content links per page; see §2.5).

**Priority order:** P0 → `/home-inspection-software/`, `/field-operations/` · P1 → hub, `/safety/`, `/inspection-companies/`, `/vehicle/`, `/quality/`, `/manufacturing/`, `/oil-and-gas/`, `/construction/` · P2 → `/insurance/`, `/transportation-logistics/`, `/real-estate/`, `/financial-institutions/`, `/virtual/`, COUNTiT, KYPiT · P3 → `/mining/`, `/hospitality/`, `/asset-verification/`, `/service-companies/`.

#### Cross-page: break the shared template

- [ ] Give each industry page at least **two sections that only make sense for that industry**: regulations, asset types, real workflows, and a customer case with figures. Vary the H2 titles and section order between pages. This is the main defence before the December 2026 core update.
- [ ] Add one confirmed customer case per industry page where one exists. Never publish unconfirmed figures.

#### Cross-page: `SoftwareApplication` schema on every service page (except the hub)

The hub `/digital-inspections-software/` already holds the main product entity (`@id: https://vlx.ai/#software`) and keeps it unchanged. Every other service page gets its own `SoftwareApplication` node that points back to that main entity. Today only VLX Home, KYPiT and COUNTiT have one, and none of the three has `offers`. The industry pages only have `Service`.

- [ ] Use this template on each page and fill in the per-page values listed in the sections below. Keep the existing `Service` node, and change its `isRelatedTo` to the new page node.

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "@id": "https://vlx.ai/digital-inspections-software/{slug}/#software",
  "name": "VLX {Industry} Inspection Software",
  "applicationCategory": "BusinessApplication",
  "applicationSubCategory": "{main keyword of the page}",
  "operatingSystem": "Web, iOS, Android",
  "url": "https://vlx.ai/digital-inspections-software/{slug}/",
  "description": "{page meta description}",
  "featureList": ["{3-6 features shown on the page}"],
  "offers": { "@type": "Offer", "price": "{lowest paid plan from /pricing/}", "priceCurrency": "USD", "url": "https://vlx.ai/pricing/" },
  "provider": { "@id": "https://vlx.ai/#organization" },
  "isPartOf": { "@id": "https://vlx.ai/#software" }
}
```

- [ ] Add `aggregateRating` only if real reviews are shown on the same page. Never copy them from Capterra or invent them. Without `offers` plus ratings or reviews, Google won't show the software rich result, but the schema still helps entity understanding and AI answers.
- [ ] Validate every page with the Rich Results Test and the Schema Markup Validator, then check GSC > Enhancements after deploy.

#### `/home-inspection-software/` ↔ `/home-inspectors/` (P0)

_Why: "home inspection software" (1,300/mo, KD 21) is the highest-volume keyword on the site, but Google ranks `/home-inspectors/` for it (pos. 66) and not the VLX Home page. Over 16 months the VLX Home page had 86 US impressions; `/home-inspectors/` had 722 and 5 clicks. "home inspector software" is also 1,300/mo (KD 27)._

- [ ] **Merge `/home-inspectors/` into `/home-inspection-software/`.** Both pages cover very similar topics, and `/home-inspectors/` is older with more authority, so it takes almost all the traffic. To centralize that traffic on the home-inspection page:
  - Move the useful content from `/home-inspectors/` into `/home-inspection-software/`.
  - 301-redirect `/home-inspectors/` to `/home-inspection-software/`.
  - Update internal links and the sitemap.
- [ ] After the merge, add "home inspector software" to one H2 and the FAQ of `/home-inspection-software/`, so it captures both 1,300/mo keywords.
- [ ] Remove "virtual / remote / video inspection software" wording from both pages. Today they rank for those queries (pos. 48–89), which belong to `/virtual/`.
- [ ] Make the Spectora, HomeGauge and AI home inspection posts link to `/home-inspection-software/` in their first paragraph, with "home inspection software" as the anchor.
- [ ] **Schema:** `/home-inspection-software/` already has `SoftwareApplication` ("VLX Home"); complete it with `offers` (VLX Home pricing), `featureList` and `applicationSubCategory: "Home inspection software"`. Not needed on `/home-inspectors/`, because it will be 301-redirected.

#### `/digital-inspections-software/field-operations/` (P0)

_Why: the only page that did not drop with the update (pos. 9.1 → 8.1). "field inspection app" (480/mo, KD 0) is the biggest unclaimed opportunity on the site, and the page never uses the word "app". "field inspection software" has 70/mo (KD 0)._

- [ ] Change the title and H1 to target `Field Inspection App & Software` (keyword at the start).
- [ ] Add "field inspection app" to one H2, the intro and the FAQ.
- [ ] Use this page as the target for "inspection app" queries. The hub links to it with that anchor.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Field Inspection App", `applicationSubCategory: "Field inspection app"`.

#### `/digital-inspections-software/` (parent page) (P1)

_Why: 2 clicks from the US in 16 months (12.2K impressions, pos. 29). The page has only 333 words and the main keyword appears once. "digital inspection software" fell from pos. 21 to 59.7 after the update. It has only 50 searches/mo (KD 2), and the SERP is mostly automotive DVI tools plus "best … 2026" listicles._

- [ ] Rewrite the H1 so it doesn't read "digital inspection software for inspections". Proposed: `Digital Inspection Software for Audits, QA and Compliance`.
- [ ] Use the main keyword more often: right now it appears very little. Add it to more body copy and at least one H2.
- [ ] Add a section that links to [`/blog/digital-inspection-vs-physical-inspection/`](https://vlx.ai/blog/digital-inspection-vs-physical-inspection/), so the cluster's parent page is clear.
- [ ] In that blog post, change the anchor that links to this page to the page's **main keyword**, since it currently uses a different keyword, and move the link higher up in the content.
- [ ] Expand the page to 1,200–1,500 words of useful copy, with these sections:
  - What is digital inspection software?
  - How VLX works in 4 steps, with real screenshots
  - Key features of the inspection app
  - Digital vs paper, as a table
  - Industries, with 1–2 original lines each
  - Proof
  - How to choose
  - FAQ with `FAQPage`
- [ ] New title: `Digital Inspection Software & Mobile Inspection App | VLX`. Add "inspection app" as a secondary keyword (390/mo, KD 6).
- [ ] Add `offers` (from `/pricing/`) to the `SoftwareApplication` schema.
- [ ] Re-angle `/blog/data-collection-through-digital-inspection-tool/` toward data collection: it outranked the hub for the main keyword before the update. Add a link to the hub in its first paragraph.
- [ ] Publish a "Best Digital Inspection Software 2026" comparison post linking to the hub. Before that, decide whether `/blog/best-digital-audit-software-for-inspections-audits/` is re-angled or replaced.

#### `/digital-inspections-software/inspection-companies/` (P1)

_Why: "inspection management software" (170/mo, KD 5) is at pos. 46 (534 impressions). The page also ranks for "digital inspection software" (pos. 72), cannibalizing the hub. Only one page links to it from in-content copy._

- [ ] Remove the hub-like "Explore by Use Case" section and the "digital inspection software" wording.
- [ ] Strengthen "inspection management software": scheduling, dispatch, report QA and invoicing for inspection firms.
- [ ] Remove the "Remote Inspection Software" card name: it ranks at pos. 16.6 for remote queries that belong to `/virtual/`.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Inspection Management Software", `applicationSubCategory: "Inspection management software"`.

#### `/digital-inspections-software/safety/` (P1)

_Why: "safety inspection software" (70/mo, KD 0) has the **highest CPC on the site ($286)**. The page fell from pos. 38 to 72. There is real demand it doesn't cover: "workplace inspection software" (212 impr., pos. 45) and "workplace safety inspection software" (133 impr., pos. 39). "ehs inspection software" is already at pos. 35.6._

- [ ] Add an H2 and FAQ entries for "workplace safety inspection" and "health and safety inspection software".
- [ ] Link to it from the OSHA compliance, PPE, warehouse safety, fire safety and fire extinguisher checklists. Today only one editorial page links to it.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Safety Inspection Software", `applicationSubCategory: "Safety inspection software"`.

#### `/digital-inspections-software/vehicle/` (P1)

_Why: 7.8K US impressions in 16 months but pos. 52 (43 → 76 after the update). The keywords are "digital vehicle inspection software" (140/mo, KD 10), "vehicle inspection app" (170) and "car inspection app" (210). The page never says "app" or "DVI", and the SERP is shop tools (Tekmetric, AutoVitals, Bolton)._

- [ ] Add "vehicle inspection app" and "DVI" to one H2 and the FAQ.
- [ ] Separate the fleet / dealer / lender use case (condition reports, floorplan audits, KYPiT) from the repair-shop case, and lead with VLX's real strength.
- [ ] Link from the truck inspection, CDL pre-trip and pre-purchase inspection checklists.
- [ ] Keep "digital inspection software" in the breadcrumb only.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Digital Vehicle Inspection Software", `applicationSubCategory: "Digital vehicle inspection software"`.

#### `/digital-inspections-software/quality/` (P1)

_Why: the page is indexed but almost invisible. "quality inspection software" (140/mo, KD 0) earned 63 impressions in 16 months at pos. 57. Our own blog posts outrank it: packaging QC (pos. 19) and the QA process post (pos. 18). The AI Overview and the top results (GoAudits, Fulcrum, roo.ai, QT9, ComplianceQuest) cover CAPA/NCR, ISO/GMP/FDA and ERP/MES integrations; the page has zero mentions of CAPA or NCR._

- [ ] Add sections on CAPA / non-conformance (NCR) workflows, standards (ISO 9001, GMP, FDA) and ERP/MES integrations. Include only what VLX supports.
- [ ] Make the packaging QC and QA process posts link to `/quality/` with "quality inspection software" as the anchor, and tone down their commercial angle.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Quality Inspection Software", `applicationSubCategory: "Quality inspection software"`.

#### `/digital-inspections-software/manufacturing/` (P1)

_Why: it is the closest to page 1 (pos. 22 for "manufacturing inspection software"). It is also the best industry page on Bing (151 impressions, pos. 4.4), and it has no editorial links. Volume is low (20/mo, KD 0), but this is a quick win._

- [ ] Add links from the packaging, steel pipe, LPA, 5S/6S, Gemba walk and ISO 9001 posts and checklists.
- [ ] Add a confirmed manufacturing customer case (Pipe Exchange or ITI, if applicable).
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Manufacturing Inspection Software", `applicationSubCategory: "Manufacturing inspection software"`.

#### `/digital-inspections-software/oil-and-gas/` (P1)

_Why: in 16 months it has 1 US click, 26.2K impressions and pos. 21. Roughly half of the impressions are third-party brand noise ("enagás"). After the update, "oil & gas inspection software" fell from 18 to 40, while "oil and gas inspection software" improved from 20.8 to 17.4. The on-page is good (1,695 words, FAQ, customer logos), but it lacks the industry depth the SERP and AI Overview expect. No blog post or checklist links to it._

- [ ] Add an H2 covering upstream (well sites), midstream (pipelines, ROW, compressor stations) and downstream (refineries, tanks).
- [ ] Add an H2 on compliance frameworks (OSHA PSM, EPA, PHMSA, API 510/570/653). Include only what VLX templates actually support, and claim no certifications.
- [ ] Use the "oil & gas" variant in the intro or an H2.
- [ ] Fix the FAQ typo "oil and gas inspections software". Add questions on API/pressure vessels (only if supported) and SAP/CMMS integration.
- [ ] Link from the boiler maintenance checklist (it already ranks for "oil" queries), the steel pipe guide, the crane checklist and the container inspections post.
- [ ] Plan 2 supporting posts from GSC demand: "oil and gas safety audit checklist" and "oilfield equipment inspection".
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Oil and Gas Inspection Software", `applicationSubCategory: "Oil and gas inspection software"`.

#### `/digital-inspections-software/construction/` (P1)

_Why: 0 US clicks in 16 months (1.37K impressions, pos. 45.5), and it has almost disappeared since the update. "construction inspection software" (110/mo, KD 0, CPC $62) is dominated by Procore and Fieldwire. VLX needs its own angle: owners, lenders and third-party inspectors._

- [ ] Add an H2 for owners, lenders and third-party inspectors: draw inspections, GPS/KYPiT-verified progress, and records the contractor can't edit.
- [ ] Cover OSHA 1926, daily site reports and QA/QC with inspection and test plans (ITP). Clarify Procore integration in the FAQ.
- [ ] Replace the generic trust badges with a construction customer case.
- [ ] Create a "draw inspection" page or post: "draw inspection" (170/mo, KD 0, nearly doubled in a year), "what is a draw inspection" (40/mo) and "construction draw inspection services" (30/mo).
- [ ] Link from the commercial building, crane and pre-drywall checklists, the winter construction safety use case, and the construction trends and efficiency-in-construction posts.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Construction Inspection Software", `applicationSubCategory: "Construction inspection software"`.

#### `/digital-inspections-software/virtual/` (P2)

_Why: "remote inspection software" is at pos. 28.6 and "virtual inspection software" (50/mo, KD 0) at pos. 34.7. Five other pages compete for these queries: home-inspectors, home-inspection-software, inspection-companies, service-companies and real-estate. The page never mentions "video"._

- [ ] **Make the page consistent.** The breadcrumb says "remote", but the page is only optimized for "virtual". There are two options:
  - **Option A:** add remote-related keywords to the copy, H2s and FAQ.
  - **Option B:** split virtual and remote into separate pages and update the breadcrumbs so each one matches its intent.
- [ ] In the blog posts about virtual/remote inspections, link to this page with its main keyword as the anchor.
- [ ] Add an H2 "Remote video inspections", since "remote video inspection software" and "video inspection software" have impressions.
- [ ] Remove virtual / remote / video wording from the five competing pages (see §2.5).
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Virtual Inspection Software", `applicationSubCategory: "Virtual inspection software"`.

#### `/digital-inspections-software/insurance/` (P2)

_Why: "insurance inspection software" (30/mo, KD 0) was at pos. 22 and "claims inspect software" at pos. 11 before the update. Overall the page fell from 25.6 to 74.2. "loss control inspection software" has impressions (pos. 43), but the page never mentions loss control._

- [ ] Add an H2 and FAQ entries for loss control inspections.
- [ ] Link from the house insurance inspection checklist and the insurance fraud post. Today it has no editorial links.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Insurance Inspection Software", `applicationSubCategory: "Insurance inspection software"`.

#### `/digital-inspections-software/transportation-logistics/` (P2)

_Why: it has the best average position of the industry pages (14.7 over 16 months; 17 → 65 after the update). The real queries are about cargo and freight ("cargo inspection software" pos. 25.5, "perishables cargo inspection", "virtual freight inspection"), but the page talks about fleets._

- [ ] Add an H2 "Cargo & freight inspection software" covering perishables, containers and cross-dock.
- [ ] Leave "fleet" queries to `/vehicle/`.
- [ ] Link from the container inspections and supply chain posts.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Transportation & Cargo Inspection Software", `applicationSubCategory: "Transportation inspection software"`.

#### `/digital-inspections-software/real-estate/` (P2)

_Why: pos. 35.5 (15 → 29 after the update). "property inspection software" has 140/mo (KD 28) and "property inspection app" 170/mo (KD 14); the page never uses "app". Its SERP is property-manager tools (zInspector, SnapInspect, Property Inspect)._

- [ ] Add "property inspection app" to one H2 and the FAQ.
- [ ] Lead with the portfolio and lender angle: walkthroughs, move-in/move-out, and lending verification.
- [ ] Remove "ai property inspection" wording that overlaps with `/home-inspection-software/`.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Property Inspection Software", `applicationSubCategory: "Property inspection software"`.

#### `/digital-inspections-software/financial-institutions/` (P2)

_Why: pos. 15.9 over 16 months (17.6 → 51.8 after the update). "abl field exam software" is at pos. 29.5. "asset based lending software" (70/mo, KD 0) never appears on the page. The title is 66 characters and gets truncated._

- [ ] Shorten the title (≤60 characters), for example `ABL Field Exam & Collateral Inspection Software | VLX`.
- [ ] Add "asset based lending software" to one H2 and the FAQ.
- [ ] Reconcile with the earlier sub-page decision (collateral / compliance inspection software) before building anything new.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Field Exam & Collateral Inspection Software", `applicationSubCategory: "Asset based lending software"`.

#### `/digital-inspections-software/app/countit/` (P2)

_Why: it is the second most-visited service page in GA4 (52 views in 28 days), but it ranks poorly ("object counting ai" pos. 49, "image counting software" pos. 34). The H1 is "Snap, Count & Share" (no keyword), and there are 5 visible FAQs with no `FAQPage` schema._

- [ ] New H1: `COUNTiT: AI Object Counting App for Inventory & Stockpiles`.
- [ ] Add `FAQPage` schema to the existing FAQ.
- [ ] Use one product name: the page mixes "COUNTiT", "CountIt" and "Instacount".
- [ ] Link from the inventory / COUNTiT blog cluster.
- [ ] **Schema:** `SoftwareApplication` ("COUNTiT") already exists; complete it with `offers`, `featureList` and `applicationSubCategory: "AI object counting app"`. Also link the App Store / Google Play listings with `sameAs` or `downloadUrl`.

#### `/digital-inspections-software/app/kypit/` (P2)

_Why: it only ranks for the brand ("kypit"). The H1 "KYPiT: Know Your Product" has no keyword, and there is no FAQ. It is VLX's main technical differentiator and the most citable page for AI answers._

- [ ] Research keywords before rewriting: "photo fraud detection" has no measured volume, so test "photo verification software", "image authentication" and "inspection fraud".
- [ ] Use a descriptive H1, for example `KYPiT: AI Photo & Location Verification for Inspections`.
- [ ] Add a FAQ with `FAQPage`.
- [ ] **Schema:** `SoftwareApplication` ("KYPiT", `SecurityApplication`) already exists; complete it with `offers` (Enterprise plan), `featureList` (the 5 validation categories) and the `applicationSubCategory` chosen after the keyword research.

#### `/digital-inspections-software/mining/` (P3)

- [ ] "mining inspection software" is at pos. 21, but volume is very low. Add "mining safety software" and "mining compliance software" to the H2s (31 impressions each).
- [ ] Publish one MSHA checklist that links to the page (it has no editorial links today).
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Mining Inspection Software", `applicationSubCategory: "Mining inspection software"`.

#### `/digital-inspections-software/hospitality/` (P3)

- [ ] Add "hotel inspection" and "housekeeping inspection software" to the H2s and FAQ. The real queries are "housekeeping inspection software for hotels" (pos. 49) and "hotel quality assurance software" (pos. 69). Low volume (hotel inspection software: 10/mo).
- [ ] Link from the hotel mystery audit post, the hotel housekeeping use case and the hotel maintenance checklist.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Hospitality Inspection Software", `applicationSubCategory: "Hotel inspection software"`.

#### `/digital-inspections-software/asset-verification/` (P3)

- [ ] Add a "What is asset verification software?" definition block. That is the only query with real impressions (pos. 32); the keyword has 20/mo (KD 3).
- [ ] Rename the "Forensic vs. Pre-rensic" H2 (in-house jargon nobody searches for).
- [ ] Revisit in 3 months. If it still gets no traffic, merge it into `/financial-institutions/`, because both overlap with KYPiT on collateral fraud.
- [ ] **Schema:** add `SoftwareApplication`: name "VLX Asset Verification Software", `applicationSubCategory: "Asset verification software"`. If the page is later merged, move the node with it.

#### `/digital-inspections-software/service-companies/` (P3)

_Why: no keyword of its own ("field service inspection software" is 10/mo). Everything it ranks for belongs to other pages: "digital inspection software" (pos. 67), "virtual inspection software" and "video inspection software"._

- [ ] Decide with Laura whether to 301 it into `/field-operations/` or keep it for sales use without targeting those keywords. If it stays, remove the hub and virtual wording.
- [ ] **Schema:** if the page is kept, add `SoftwareApplication`: name "VLX Inspection Software for Service Companies", `applicationSubCategory: "Field service inspection software"`. Skip it if the page is 301-redirected.

### 2.5 Cross-page internal linking with conversion keywords (all service pages)

- [ ] **Review and fix every service page.** Some pages have sections that link to other service pages using those pages' **conversion keywords**. This sends ranking signals to the wrong page; for example, `/inspection-companies/` takes traffic that belongs to the remote page.
  - Each conversion keyword should be used prominently only on its own target page.
  - Cross-links should use descriptive or secondary anchors.
- [ ] **Remove these overlaps first:**
  - "digital inspection software": appears on every industry page. Keep it only on the hub; on the other pages leave it in the breadcrumb.
  - "virtual / remote / video inspection software": appears on home-inspectors, home-inspection-software, inspection-companies, service-companies and real-estate. Keep it only on `/virtual/`.
  - "ai property inspection": appears on both real-estate and home-inspection-software. Keep it on `/home-inspection-software/`.
- [ ] **Add editorial links to service pages.** Today most service pages get 0–1 in-content links from blog posts or checklists.
  - Map every post and checklist to one service page.
  - Add one contextual link with a descriptive anchor in the first third of the copy.
  - Do this together with the content clean-up, so retired posts are not linked.

### 2.6 Content clean-up after the November 2026 core update

_Why: the update hit on Nov 13–14, 2026, and every non-brand page roughly doubled its position with no recovery so far. For example, "digital inspection software" went from 24 to 63 and "inspection management software" from 36 to 77. The code changes shipped in that period are not the cause. The most likely cause is a site-wide quality signal: of the 252 URLs in the sitemap, only about 25 are commercial, and much of the editorial content is about topics outside VLX's business._

- [ ] **Review the ~120 editorial URLs** (blog, checklists, use cases, forms, reports) and decide for each one whether to keep, improve, merge or retire it (301 or noindex).
  - Start with off-topic content: pools, termites, HR, house renting, cleaning services, hotels, senior safety, QAPI/healthcare…
  - Use the "Reoptimize" tab of the Ranki + GSC keyword sheet as the starting point for traffic and positions per post.
  - Don't add internal links to anything that will be retired (see §2.5).

### 2.7 Blog technical fixes

- [ ] **Fix the frozen blog pagination and sitemap.**
  - `/blog/` is rendered on every request, but `/blog/page-2/` … `/blog/page-11/` and the category pages are prerendered at build time. `revalidatePostPaths` in `src/lib/revalidate.ts` doesn't revalidate those routes. Every new post pushes one post off page 1, and that post then disappears from the listing.
  - Today 2 posts are only reachable through their category: `/blog/ai-inspection-reporting-software/` and `/blog/best-digital-audit-software-for-inspections-audits/`.
  - `sitemap.xml` is also stale (last `lastmod` Nov 19): it is missing `/blog/homegauge-software-alternative/` and `/use-case/health-inspection-software-mock-restaurant-inspections/`.
  - Fix: revalidate `/blog/page/[page]`, `/blog/category/[slug]/page/[page]` and the sitemap on every post write, or render those routes dynamically like `/blog/`. Then confirm on production after the next publish.
- [ ] **Make `/checklists/` link to every checklist.** The page doesn't link to any of the 34 checklists today. They are only reachable through the noindexed blog pagination, sometimes 6–10 clicks deep. Add a listing with an industry filter.
- [ ] **Recategorize the blog around the service lines.**
  - Today there are 3 live categories: Industry Trends (56 posts, a catch-all), Perspectives (8, all company news) and Use Cases (11). Another 10 `/blog/` posts have no category, including the Spectora, HomeGauge and VLX Home launch posts. Checklists, forms and reports aren't categorized at all.
  - Proposed categories: Home Inspection · Quality & Manufacturing · Safety & Compliance (EHS) · Financial & Fraud Prevention · Fleet & Logistics · Comparisons · Company News. Each category should link to its service page.
  - Create the categories in Payload and add the slugs to `LIVE_CATEGORY_SLUGS` in `src/lib/blog-categories.ts`.
  - Do this together with the clean-up in §2.6: off-topic posts get retired, not recategorized.
- [ ] **Merge the two "7 modern inspection methods" posts.** `/blog/7-modern-inspection-methods/` and `/blog/7-modern-inspection-methods-that-boost-efficiency-save-costs/` are both live (200) and split citations, including on Copilot. Keep the stronger one and 301 the other.

### 2.8 Bing Webmaster Tools and `llms.txt` clean-up

- [ ] Remove the old WordPress sitemaps (`video-sitemap.xml`, `category-sitemap.xml`, `page-sitemap.xml`; they return 308) and the `www` sitemap from Bing Webmaster Tools. Keep only `https://vlx.ai/sitemap.xml`.
- [ ] Keep `app.dev.vlx.ai` and `app.qa.vlx.ai` out of search engine indexes. Both show up in Bing's Site Explorer without noindex. Add `X-Robots-Tag: noindex` or a blocking `robots.txt` on those hosts, coordinated with the app team.
- [ ] Update `llms.txt`:
  - Change the VLX Home link from `/vlx-home/` (redirect) to `/home-inspection-software/`.
  - Review the "Currently in Early Access; pricing is discussed directly rather than published" line against the current VLX Home pricing.
  - `/llms.txt` is one of the most-cited URLs on Copilot (432 citations in 3 months).

### 2.9 Other technical fixes

- [ ] **Add schema to `/pricing/`.** It still has no `SoftwareApplication` or `AggregateOffer` (confirmed live on 2026-12-01; task O6 of the Oct 2026 deep audit). Reuse the main product entity (`@id: https://vlx.ai/#software`) with an `AggregateOffer` built from the published plans. These plans are also the `offers` source for the service pages in §2.4.
- [ ] **Finish the `help.vlx.ai` → `/help/` migration.** The redirects are live and verified (57/57 OK as of 2026-11-20). Still pending:
  - Move `/whats-new/` content into the CMS.
  - Decide what happens with `status.vlx.ai`.
  - Update the links inside the app that still point to `help.vlx.ai`.

### 2.10 Planned blog content

- [ ] **Publish the 5 rewritten posts delivered on 2026-09-25** (6 articles).
  - The posts: Pre-drywall inspection checklist, Fire safety inspections, Home safety (general + seniors, as two pieces), Mold inspection checklist, Termite inspection (full rewrite).
  - Confirm which ones are already live in the CMS, and publish the rest in the agreed order: Pre-drywall → Fire safety → Home safety → Mold → Termite.
  - Before publishing any of them, check it against the clean-up decisions in §2.6.
- [ ] **Quality blog cluster.** Source: [AUDIT-VLX-Quality-Blog-Cluster-2026-10-01.md](https://github.com/vlx-seo/vlx-seo-plan/blob/main/AUDIT-VLX-Quality-Blog-Cluster-2026-10-01.md).
  - Decide whether posts #2 and #3 are consolidated or differentiated (today they cannibalize each other and their titles are swapped).
  - Add `FAQPage` schema to the posts that already have a FAQ.
  - Replace the internal links to legacy URLs that 301.
  - Add internal links inside the cluster and to `/quality/`.
  - Add content images.
- [ ] **Inventory / collateral blog cluster.** Source: [AUDIT-VLX-Inventory-Collateral-Blog-Cluster-2026-10-01.md](https://github.com/vlx-seo/vlx-seo-plan/blob/main/AUDIT-VLX-Inventory-Collateral-Blog-Cluster-2026-10-01.md).
  - Rebuild P5 (currently a stub) and build P6 as the pillar, with a table of contents and links.
  - Expand P1 and P4.
  - Add internal links across the cluster, images with alt text, and FAQ with schema. Fix the redirect hops.
  - Decide whether the counting topics move to a dedicated COUNTiT page.
- [ ] **Keyword sheet backlog** (Ranki + GSC sheet in Drive).
  - "Reoptimize" tab: 88 existing posts flagged for optimization (re-point commercial → informational, quick wins at pos. 11–20, expand, merge duplicates, etc.).
  - "New posts" tab: the new-topic proposals.
  - Prioritize both lists after the §2.6 clean-up, so effort only goes to posts that stay.

### 2.11 Other pending items

- [ ] **Long-tail keyword research for AI:** find the conversational, question-style queries people use in AI search.
- [ ] **KPI redefinition:** update the project KPIs to match the current priorities: AI visibility, comparison content and service-page consolidation.
