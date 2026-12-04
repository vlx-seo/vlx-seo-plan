# Proposal: Re-optimization of the VLX service pages

**Date:** December 4, 2026 · **Market:** United States · **Scope:** 22 service pages (VLX Home, the `/digital-inspections-software/` hub, 18 industry and use-case pages, KYPiT and COUNTiT)

**Sources:** service-page audits of Nov 30 and Dec 1, 2026 (GSC, GA4, Bing Webmaster Tools, Ranki US volumes, live crawl), §2.4–2.5 of the work plan, the Financial sub-pages proposal (Oct 22), and a fresh live read of every page on Dec 4, 2026 (titles, H1s, meta descriptions, H2s, FAQs, schema). Volumes are Ranki US monthly searches.

---

## 1. Why we need to re-optimize

- **The 21 service pages earned about 17 organic clicks from the US in 16 months.** All organic traffic to the site today is branded.
- **They are technically fine.** Every page returns 200, is self-canonical and indexable, has one H1, a FAQ with `FAQPage` (except KYPiT and COUNTiT) and 1,500–2,600 words. The problem is not technical.
- **The 18 industry pages share one section template:** "The Old Way vs. The VLX Way", "Why X Need VLX", "How X Use VLX", "Related", "More Than Software", "FAQ", "Ready to…?". A repeated template at scale is the pattern the November 2026 core update penalized. Almost every industry page lost 15–50 positions on Nov 13–14. Only `/field-operations/` and `/manufacturing/` held.
- **Several pages target a keyword nobody searches for in that form.** The real demand is in another wording: "field inspection app", "workplace safety inspection", "loss control", "cargo inspection", "vehicle inspection app", "property inspection app".
- **Pages compete with each other.** "home inspection software", "digital inspection software" and "virtual / remote inspection software" are each used on several pages, so Google splits the signals.
- **Title and H1 are identical or nearly identical on most industry pages.** Our convention is keyword first in both, with different wording, and both ≤60 characters.
- **Almost no blog post or checklist links to a service page.** Most get 0–1 editorial links.

## 2. Rules applied to every proposal in this document

1. **Title and H1:** main keyword at the start, different wording between the two, both ≤60 characters. Titles below include the ` | VLX` suffix.
2. **Meta description:** `Primary keyword → description → CTA`, 140–160 characters.
3. **One conversion keyword per page.** It is used prominently only on its own page. Other pages link to it with a descriptive anchor.
4. **Two industry-only sections per industry page.** They cover regulations, asset types, real workflows or a customer case, and only make sense for that industry. H2 titles and section order change between pages.
5. **Only claims VLX supports.** Every feature named below already appears on vlx.ai. Customer figures are used only when VLX confirms them.
6. **`SoftwareApplication` schema on every page except the hub.** It uses the template in §5.3 and `offers` from `/pricing/` (lowest paid plan: $29/user/month).

## 3. Priority and order of work

| Priority | Pages | Why first |
|---|---|---|
| **P0** | `/home-inspection-software/` + `/home-inspectors/`, `/field-operations/` | The two biggest keywords on the site (1,300/mo and 480/mo, KD 0–21) |
| **P1** | Hub, `/inspection-companies/`, `/safety/`, `/vehicle/`, `/quality/`, `/manufacturing/`, `/oil-and-gas/`, `/construction/` | Mid-volume keywords; manufacturing is a quick win (pos. 22) |
| **P2** | `/virtual/`, `/insurance/`, `/transportation-logistics/`, `/real-estate/`, `/financial-institutions/`, COUNTiT, KYPiT | Lower volume, good positions before the update |
| **P3** | `/mining/`, `/hospitality/`, `/asset-verification/`, `/service-companies/` | Very low volume |

**Suggested delivery:** the cross-page changes in §5 (keyword overlaps, H1s, schema) go in one PR because they touch every page. Page-specific content goes in batches by priority. The hub rewrite and the card labels are already built in the local branch `seo/hub-reoptimize-card-anchors` (not yet committed).

## 4. Decisions needed before starting

| # | Decision | Recommendation |
|---|---|---|
| D1 | `/home-inspectors/`: merge into `/home-inspection-software/` with a 301, or keep it only for "home inspector software" | **Merge with a 301.** Both keywords are 1,300/mo and describe the same product; one strong page beats two weak ones. |
| D2 | `/service-companies/`: 301 into `/field-operations/`, or keep it for sales without targeting keywords | **301 into `/field-operations/`.** It has no keyword of its own and only competes with other pages. |
| D3 | `/virtual/`: one page for virtual + remote (Option A) or two pages (Option B) | **Option A.** "remote inspection software" has 10/mo; a second page would split an already small topic. |
| D4 | Financial Institutions: build the two sub-pages (collateral / compliance) from the Oct 22 proposal | **Yes, after P1.** Until then, the parent page carries "asset based lending software" (see page 15). |
| D5 | Customer cases with figures for each industry page | Input from VLX: which customers can be named and which numbers are confirmed. |

---

## 5. Changes that apply to all service pages

### 5.1 Remove keyword overlaps

| Keyword | Keep only on | Remove from |
|---|---|---|
| digital inspection software | Hub `/digital-inspections-software/` (stays in every breadcrumb) | Body copy, H2s and card titles of every other page. Includes the H2 "Digital Inspection Software by Industry & Use Case" on `/inspection-companies/`. |
| virtual / remote / video inspection software | `/virtual/` | `/home-inspection-software/`, `/home-inspectors/`, `/inspection-companies/` (card "Remote Inspection Software"), `/service-companies/`, `/real-estate/` |
| ai property inspection software | `/home-inspection-software/` | `/real-estate/` |
| fleet inspection | `/vehicle/` | `/transportation-logistics/` (keep the word "fleet" in context, not in H2s or the H1) |
| home inspection software | `/home-inspection-software/` | `/home-inspectors/` (until the 301), `/real-estate/`, `/construction/`, `/inspection-companies/` |

Cross-links between service pages use descriptive anchors, such as "inspections for lenders" or "see how adjusters use VLX", never the other page's main keyword.

### 5.2 Break the shared template

On every industry page:

- **Rename the template H2s** so each one names the industry's own problem. The proposed H2 for each page is in §6.
- **Add two sections that only make sense for that industry** (listed per page in §6).
- **Change the section order** so no two industry pages follow the same sequence.
- **Drop the "More Than Software – A Connected Platform" block** where it repeats word for word across pages (real-estate, service-companies, vehicle, safety, hospitality, inspection-companies). Replace it with a one-line link to `/features/` inside another section.

### 5.3 `SoftwareApplication` schema

Keep the existing `Service` node and point its `isRelatedTo` to the new node. The hub keeps the main entity `https://vlx.ai/#software`.

```json
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "@id": "https://vlx.ai/digital-inspections-software/{slug}/#software",
  "name": "{name from §6}",
  "applicationCategory": "BusinessApplication",
  "applicationSubCategory": "{main keyword of the page}",
  "operatingSystem": "Web, iOS, Android",
  "url": "https://vlx.ai/digital-inspections-software/{slug}/",
  "description": "{page meta description}",
  "featureList": ["{3–6 features shown on the page}"],
  "offers": { "@type": "Offer", "price": "29", "priceCurrency": "USD", "url": "https://vlx.ai/pricing/" },
  "provider": { "@id": "https://vlx.ai/#organization" },
  "isPartOf": { "@id": "https://vlx.ai/#software" }
}
```

Add `aggregateRating` only if real reviews are shown on the same page.

### 5.4 Editorial links into service pages

Every blog post and checklist is mapped to one service page and gets **one contextual link with a descriptive anchor in the first third of the text**. The sources for each page are listed in §6. This is done together with the post-update content clean-up, so posts that will be retired are not linked.

### 5.5 Measurement

- Mark `generate_lead` as a key event in GA4 property p436220375, so we can see which page converts.
- Re-measure each page in GSC 4–6 weeks after its change and again after the December core update.

---

## 6. Page-by-page changes

Each page lists: the keyword it targets, the metadata (current → proposed), the H2s to rename or add, the industry-only sections, the FAQs to add, what to remove, the links to add, and the schema.

### P0

#### 1. `/home-inspection-software/` (VLX Home), absorbing `/home-inspectors/`

**Target:** home inspection software (1,300/mo, KD 21) + home inspector software (1,300/mo, KD 27).
**Why:** the highest-volume keywords on the site. Google ranks `/home-inspectors/` for "home inspection software" (pos. 66) and not this page. 16 months: 0 clicks here, 5 on `/home-inspectors/`.

| Field | Current | Proposed |
|---|---|---|
| Title | `Home Inspection Software for Inspectors \| VLX Home` | `Home Inspection Software for Home Inspectors \| VLX Home` |
| H1 | `Home inspection software, powered by AI. Get your evenings back.` (64 in total) | `Home inspection software, powered by AI.` (40). Keep "Get your evenings back." on screen, but outside the H1 (as the subtitle). |
| Meta | `Home inspection software built for residential inspectors: online booking, scheduling, AI Walkthrough, and branded reports, in one app.` | `Home inspection software for home inspectors: online booking, scheduling, AI Walkthrough and branded reports in one app. Book a 30-minute demo.` |

**Merge of `/home-inspectors/` (D1):**
- Move into this page what `/home-inspectors/` has and VLX Home lacks:
  - The "Integrations & Ecosystem" block (ISN and other platforms).
  - Its FAQs "Does VLX integrate with home inspection platforms like ISN?" and "How long does setup take?".
- Redirect `/home-inspectors/` → `/home-inspection-software/` with a 301. Update the internal links, the menu and the sitemap.

**H2 changes:**
- Rename "Every inspection you run, in one account." → **"Home inspector software for every inspection you run"**.

**FAQ to add:**
- "What is the best home inspector software for a solo inspector?" (answer with VLX Home's booking, AI Walkthrough and reports, without naming competitors).
- "Does VLX Home integrate with ISN?" (moved from `/home-inspectors/`).

**Remove:** the "virtual", "remote" and "video inspection" wording from the copy (§5.1). Keep "video" only where it describes capture during the walkthrough.

**Links in:**
- The Spectora, HomeGauge and AI home inspection posts: link in the first paragraph with the anchor "home inspection software".
- The home, mobile home, pre-drywall and new construction checklists.

**Schema:** the existing `SoftwareApplication` ("VLX Home") gets `offers` (VLX Home pricing), `featureList` and `applicationSubCategory: "Home inspection software"`.

#### 2. `/field-operations/`

**Target:** field inspection app (480/mo, KD 0) + field inspection software (70/mo, KD 0).
**Why:** the only page that did not drop with the update (pos. 9.1 → 8.1), and "field inspection app" is the biggest unclaimed keyword on the site. The word "app" never appears on the page.

| Field | Current | Proposed |
|---|---|---|
| Title | `Field Inspection Software for Operations & Site Audits \| VLX` | `Field Inspection App & Software for Site Audits \| VLX` |
| H1 | `Field Inspection Software for Operations & Audits` | `Field Inspection App for Operations Teams` |
| Meta | `Field inspection software with offline inspections, free-form walkthroughs, image editing, tasks and daily activity reports. Book a demo.` | `Field inspection app and software for operations teams: offline inspections, free-form walkthroughs, photo markup, tasks and daily reports. Book a demo.` |

**H2 changes:**
- "The Old Way vs. The VLX Way" → **"Paper forms vs. a field inspection app"**.
- "Field Inspection Software for Boots on the Ground" → **"A field inspection app that works offline"**.

**Industry-only sections:**
- **"Daily activity reports from the field"**: what the supervisor receives at the end of each shift.
- **"From work order to closed task"**: how a finding becomes an assigned task with a due date.

**FAQ to add:**
- "Is VLX a field inspection app or web software?" (both: iOS, Android and web).
- "Can I use the field inspection app without a signal?"

**Intro:** the first paragraph uses "field inspection app".

**Hub:** links here with the anchor "inspection app".

**If D2 = 301:** absorb from `/service-companies/` the per-client branding and project grouping blocks.

**Schema:** name "VLX Field Inspection App", `applicationSubCategory: "Field inspection app"`.

### P1

#### 3. `/digital-inspections-software/` (hub)

**Target:** digital inspection software (50/mo, KD 2) + inspection app (390/mo, KD 6).
**Why:** 12.2K impressions and 2 clicks in 16 months. Only 833 words. Fell from pos. 21 to 59.7 after the update.
**Status:** built in the local branch `seo/hub-reoptimize-card-anchors` (not committed). Missing: real screenshots and the Proof section.

| Field | Current | Proposed |
|---|---|---|
| Title | `Digital Inspection Software for Audits & Compliance \| VLX` | `Digital Inspection Software & Mobile Inspection App \| VLX` |
| H1 | `Digital Inspections Software for inspections, audits, and compliance` | `Digital Inspection Software for Audits, QA and Compliance` |
| Meta | `Digital inspection software to run audits, QA and compliance on one platform – checklists, photo evidence and locked reports. Book a demo.` | `Digital inspection software and mobile inspection app for audits, QA and compliance: checklists, photo evidence and locked reports. Book a demo.` |

**New structure (1,200–1,500 words):**
1. What is digital inspection software?
2. How VLX works in 4 steps (real screenshots).
3. Key features of the inspection app.
4. Digital vs. paper inspections (table).
5. Inspection software by industry, with 1–2 original lines per industry.
6. Proof (customer logos and confirmed figures).
7. How to choose digital inspection software.
8. FAQ with `FAQPage`.

**Card labels:** no longer carry "X Inspection Software" (already in the branch).

**Links:**
- A section linking to `/blog/digital-inspection-vs-physical-inspection/`. In that post, move the link to the hub higher and use the anchor "digital inspection software".
- Re-angle `/blog/data-collection-through-digital-inspection-tool/` toward data collection, and link to the hub in its first paragraph.

**Schema:** add `offers` to the main `SoftwareApplication`.

#### 4. `/inspection-companies/`

**Target:** inspection management software (170/mo, KD 5).
**Why:** pos. 46 for its keyword (534 impressions). It also ranks for "digital inspection software" (pos. 72) and remote queries (pos. 16.6), which belong to other pages.

| Field | Current | Proposed |
|---|---|---|
| Title | `Inspection Management Software for Inspection Teams \| VLX` | Keep |
| H1 | `Inspection Management Software for Inspection Companies` | `Inspection Management Software for Inspection Firms` |
| Meta | `Inspection management software to schedule, capture and deliver field inspections – checklists, photo evidence and branded reports. Book a demo.` | `Inspection management software for inspection firms: schedule and dispatch inspectors, QA every report and deliver white-label PDFs. Book a demo.` |

**H2 changes:**
- "Explore by Use Case" → **"Explore VLX by Industry & Use Case"** (already in the branch). Keep the cards without the keyword in their labels.
- Remove the H2 "Digital Inspection Software by Industry & Use Case".
- Rename the card "Remote Inspection Software" to "Third-party inspections" and link it to `/virtual/`.

**Industry-only sections:**
- **"Scheduling and dispatch across your inspectors"**: workload per inspector, assignments, status.
- **"Report QA before the client sees it"**: review, locking and white-label delivery.

**FAQ to add:**
- "What is inspection management software?"
- "How does VLX help an inspection company scale from 5 to 50 inspectors?"

**Schema:** name "VLX Inspection Management Software", `applicationSubCategory: "Inspection management software"`.

#### 5. `/safety/`

**Target:** safety inspection software (70/mo, KD 0, **CPC $286, the highest on the site**) + workplace safety inspection software + ehs inspection software (20/mo).
**Why:** fell from 38 to 72. Real impressions for "workplace inspection software" (212, pos. 45), "health and safety inspection software" (261, pos. 60) and "workplace safety inspection software" (133, pos. 39). The page never says "workplace inspection".

| Field | Current | Proposed |
|---|---|---|
| Title | `Safety Inspection Software for EHS & Compliance Teams \| VLX` | `Safety Inspection Software for Workplace & EHS Teams \| VLX` |
| H1 | `Safety Inspection Software for EHS Teams` | `Safety Inspection Software for Workplace Safety` |
| Meta | `Safety inspection software with standardized checklists, photo evidence, scoring and OSHA-ready reporting for EHS teams. Book a demo.` | `Safety inspection software for workplace safety and EHS teams: standardized checklists, photo evidence, scoring and OSHA-ready reports. Book a demo.` |

**H2 changes:**
- "Why EHS Teams Need VLX" → **"Workplace safety inspections that close the loop"**.
- New H2 **"Health and safety inspection software for every site"**.

**Industry-only sections:**
- **"OSHA recordkeeping and inspection records"**: what VLX keeps (locked record, photos, signatures) and how it supports OSHA documentation. Claim no certification.
- **"Corrective actions from a failed item"**: a failed item creates a task with an owner and a due date, tracked until closed.

**FAQ to add:**
- "What is workplace inspection software?"
- "Can we run workplace safety inspections across several sites and compare them?"

**Links in:** the OSHA compliance, PPE, warehouse safety, fire safety and fire extinguisher checklists, and the OSHA 300A and OSHA warehouse NEP posts.

**Schema:** name "VLX Safety Inspection Software", `applicationSubCategory: "Safety inspection software"`.

#### 6. `/vehicle/`

**Target:** digital vehicle inspection software (140/mo, KD 10) + vehicle inspection app (170/mo) + car inspection app (210/mo).
**Why:** 7.8K impressions, pos. 52 (43 → 76 after the update). The SERP is repair-shop software. VLX is strong with fleets, dealers and lenders, and the page never says "app" or "DVI".

| Field | Current | Proposed |
|---|---|---|
| Title | `Digital Vehicle Inspection Software for Fleets & Dealers \| VLX` (62) | `Digital Vehicle Inspection Software & DVI App \| VLX` |
| H1 | `Digital Vehicle Inspection Software` | `Digital Vehicle Inspection Software for Fleets & Dealers` |
| Meta | `Digital vehicle inspection software with GPS-stamped photos, damage documentation and branded reports – offline-ready for fleets and dealers. Book a demo.` | `Digital vehicle inspection software and DVI app for fleets, dealers and lenders: GPS-stamped photos, damage markup and condition reports. Book a demo.` |

**H2 changes:**
- "Why Vehicle Teams Need VLX" → **"A vehicle inspection app for fleets, dealers and lenders"**.
- New H2 **"Car inspection app for condition reports"**.

**Industry-only sections:**
- **"Fleet, dealer and lender workflows"**: pre-trip and fleet checks, dealer condition reports, floorplan audits for lenders with KYPiT.
- **"Damage documentation that holds up"**: GPS-stamped photos, photo markup, a locked record.

**FAQ to add:**
- "What is a DVI (digital vehicle inspection)?"
- "Is there a vehicle inspection app for iPhone and Android?"

**Links in:** the truck inspection, CDL pre-trip and pre-purchase inspection checklists.

**Schema:** name "VLX Digital Vehicle Inspection Software", `applicationSubCategory: "Digital vehicle inspection software"`.

#### 7. `/quality/`

**Target:** quality inspection software (140/mo, KD 0).
**Why:** almost invisible (63 impressions in 16 months at pos. 57). Our own posts outrank it (packaging QC, pos. 19; QA process, pos. 18). The SERP and AI Overview expect corrective actions / non-conformance, standards and integrations.

| Field | Current | Proposed |
|---|---|---|
| Title | `Quality Inspection Software for Compliance & Audits \| VLX` | `Quality Inspection Software for QA & Audits \| VLX` |
| H1 | `Quality Inspection Software` | `Quality Inspection Software for QA and Compliance` |
| Meta | `Quality inspection software with scoring, auto-flagging, conditional logic, custom statuses and audit trails for compliance teams. Book a demo.` | `Quality inspection software for QA teams: scoring, auto-flagging, corrective action tasks, locked audit trails and ERP/QMS exports. Book a demo.` |

**H2 changes:**
- "The cost of inconsistent quality checks" → **"Non-conformances caught at the inspection"**.

**Industry-only sections:**
- **"Non-conformance and corrective actions"**: a failed item is flagged, a corrective action task is assigned and tracked to closure. Use the wording "corrective action" and "non-conformance"; don't present it as a full CAPA/QMS module.
- **"ISO 9001, GMP and your ERP"**: replicate ISO and Six Sigma checklists, keep a locked history for auditors, and export to ERP/MES/QMS through Excel or the REST API.

**FAQ to add:**
- "Can VLX track non-conformances and corrective actions?"
- "Does VLX integrate with our ERP or QMS?"

**Links in:** the packaging QC and QA process posts link here with the anchor "quality inspection software", and their commercial angle is toned down.

**Schema:** name "VLX Quality Inspection Software", `applicationSubCategory: "Quality inspection software"`.

#### 8. `/manufacturing/`

**Target:** manufacturing inspection software (20/mo, KD 0).
**Why:** the closest to page 1 (pos. 22), the best industry page on Bing (pos. 4.4), and it gets no editorial links. A quick win.

| Field | Current | Proposed |
|---|---|---|
| Title | `Manufacturing Inspection Software for Quality & Safety \| VLX` | Keep |
| H1 | `Manufacturing Inspection Software for Quality & Safety` (same as the title) | `Manufacturing Inspection Software for the Production Floor` |
| Meta | `Manufacturing inspection software for production QA and safety – real-time tolerance checks, automated scoring and ERP-ready exports. Book a demo.` | Keep |

**H2 changes:**
- "Manufacturing Inspection Software for the Production Floor" (becomes the H1) → **"Inspections at every production stage"**.

**Industry-only sections:**
- **"Layered process audits, Gemba and 5S walks"**: shift-based templates and scoring.
- **"Multi-stage production inspections"**: incoming material, in-process and final inspection, with per-question scoring.
- A **confirmed customer case** (Pipe Exchange or ITI), if VLX approves it (D5).

**Links in:** the packaging, steel pipe, LPA, 5S/6S, Gemba walk and ISO 9001 posts and checklists.

**Schema:** name "VLX Manufacturing Inspection Software", `applicationSubCategory: "Manufacturing inspection software"`.

#### 9. `/oil-and-gas/`

**Target:** oil and gas inspection software (+ the "oil & gas" variant).
**Why:** 26.2K impressions and pos. 21, but no industry depth and no editorial links. "oil & gas inspection software" fell from 18 to 40.

| Field | Current | Proposed |
|---|---|---|
| Title | `Oil and Gas Inspection Software for Field Operations \| VLX` | Keep |
| H1 | `Oil and Gas Inspection Software for Field Operations` (same as the title) | `Oil & Gas Inspection Software from Wellsite to Refinery` |
| Meta | `Oil and gas inspection software with offline mode, hazard scoring and GPS-verified, tamper-proof audit records for energy field teams. Book a demo.` | Keep |

**Industry-only sections:**
- **"Upstream, midstream and downstream inspections"**: well sites; pipelines, right-of-way and compressor stations; refineries and tanks.
- **"Compliance records for OSHA PSM, EPA and PHMSA"**: how the locked record supports documentation. Claim no certifications, and mention API 510/570/653 only if VLX templates cover them.

**FAQ:**
- Fix the typo "oil and gas inspections software".
- Add "Can VLX connect to our CMMS or SAP?" (answer: REST API and exports, as stated on the page).

**Links in:** the boiler maintenance checklist, the steel pipe guide, the crane checklist and the container inspections post.

**New supporting posts:** "oil and gas safety audit checklist" and "oilfield equipment inspection".

**Schema:** name "VLX Oil and Gas Inspection Software", `applicationSubCategory: "Oil and gas inspection software"`.

#### 10. `/construction/`

**Target:** construction inspection software (110/mo, KD 0, CPC $62) + draw inspection (170/mo, KD 0).
**Why:** 0 clicks in 16 months and almost gone since the update. The SERP is Procore and Fieldwire; VLX needs the owner, lender and third-party inspector angle.

| Field | Current | Proposed |
|---|---|---|
| Title | `Construction Inspection Software for Jobsite Safety & QA \| VLX` (62) | `Construction Inspection Software for Safety & QA \| VLX` |
| H1 | `Construction Inspection Software for Jobsite Safety & QA` | `Construction Inspection Software for Owners and Lenders` |
| Meta | `Construction inspection software for jobsite safety and QA – offline punch lists, photo evidence and instant site reports. Book a demo today.` | `Construction inspection software for owners, lenders and inspectors: draw inspections, GPS-verified progress photos and jobsite QA reports. Book a demo.` |

**Industry-only sections:**
- **"Draw inspections and verified progress for lenders"**: GPS- and KYPiT-verified progress photos, and records the contractor can't edit.
- **"OSHA 1926, daily site reports and inspection test plans"**: safety walks, daily reports, and QA/QC against ITPs.
- Replace the generic trust badges with a **construction customer case** (D5).

**FAQ:**
- Change the answer to "Does VLX integrate with project management software?" so it says what VLX offers (REST API and exports) and doesn't imply a native Procore integration.
- Add "What is a draw inspection?"

**Links in:** the commercial building, crane and pre-drywall checklists, the winter construction safety use case, and the construction trends and efficiency posts.

**New content:** a "draw inspection" post or page (170/mo, KD 0, nearly doubled in a year).

**Schema:** name "VLX Construction Inspection Software", `applicationSubCategory: "Construction inspection software"`.

### P2

#### 11. `/virtual/`

**Target:** virtual inspection software (50/mo, KD 0) + remote inspection software (10/mo) + remote video inspection.
**Why:** pos. 28.6 for "remote" and 34.7 for "virtual", with five other pages competing for these queries. The page never says "video", even though VLX captures video.

| Field | Current | Proposed |
|---|---|---|
| Title | `Virtual Inspection Software for Remote & Field Teams \| VLX` | `Virtual Inspection Software for Remote Inspections \| VLX` |
| H1 | `Virtual Inspection Software` | `Virtual Inspection Software for Third-Party Inspections` |
| Meta | `Virtual inspection software with third-party sharing, geolocation verification, KYPiT photo validation and real-time report delivery. Book a demo.` | `Virtual inspection software for remote inspections: third-party sharing, photo and video capture, geolocation checks and KYPiT validation. Book a demo.` |

**Option A (D3):** "remote inspection software" goes into the intro, one H2 and the FAQ, so the page matches its "remote" breadcrumb.

**New H2 "Remote video inspections":** a third party records photos and video on site, and VLX validates location and authenticity. Don't describe it as live video streaming.

**FAQ to add:** "What is remote inspection software?"

**Links in:** the on-site vs. virtual inspection and inspection methods posts, with the anchor "virtual inspection software".

**Schema:** name "VLX Virtual Inspection Software", `applicationSubCategory: "Virtual inspection software"`.

#### 12. `/insurance/`

**Target:** insurance inspection software (30/mo, KD 0) + loss control inspection software + claims inspection.
**Why:** pos. 22 for its keyword and 11 for "claims inspect software" before the update; the page fell from 25.6 to 74.2. "loss control" has impressions (pos. 43) and never appears on the page.

| Field | Current | Proposed |
|---|---|---|
| Title | `Insurance Inspection Software for Claims & Adjusters \| VLX` | `Insurance Inspection Software: Claims & Loss Control \| VLX` |
| H1 | `Insurance Inspection Software for Claims & Adjusters` (same as the title) | `Insurance Inspection Software for Adjusters and Underwriters` |
| Meta | `Insurance inspection software for claims and adjusters – damage markup, KYPiT photo validation and claim-ready reports. Book a demo.` | `Insurance inspection software for claims and loss control: damage markup, policyholder photo capture, KYPiT validation and claim-ready reports. Book a demo.` |

**Industry-only sections:**
- **"Loss control inspections"**: underwriting surveys, risk recommendations and follow-up tasks.
- **"Policyholder self-inspections, validated"**: the policyholder submits photos, and KYPiT checks location, device and image authenticity.

**FAQ to add:** "Can VLX be used for loss control inspections?"

**Links in:** the house insurance inspection checklist and the insurance fraud post.

**Schema:** name "VLX Insurance Inspection Software", `applicationSubCategory: "Insurance inspection software"`.

#### 13. `/transportation-logistics/`

**Target:** cargo inspection software + transportation inspection software.
**Why:** the best average position of the industry pages (14.7); 17 → 65 after the update. Real queries are about cargo and freight ("cargo inspection software" pos. 25.5, "perishables cargo inspection", "virtual freight inspection"). The page already says "cargo" 15 times, but its title and H1 lead with fleets.

| Field | Current | Proposed |
|---|---|---|
| Title | `Transportation Inspection Software for Logistics & Fleets \| VLX` (63) | `Cargo & Transportation Inspection Software \| VLX` |
| H1 | `Transportation Inspection Software for Logistics & Fleets` | `Cargo Inspection Software for Freight and Logistics` |
| Meta | `Transportation inspection software for logistics and fleet teams – VIN scanning, offline pre-trip checks and daily activity reports. Book a demo.` | `Cargo and transportation inspection software for logistics teams: photo and video evidence at pickup and delivery, barcode scans, offline use. Book a demo.` |

**H2 changes:**
- "Transportation Inspection Software for Fleet, Cargo & Yard Operations" → **"Cargo & freight inspection software"**.
- Fleet and vehicle checks go to `/vehicle/`. Here, keep a one-line link to it.

**Industry-only sections:**
- **"Perishables, containers and cross-dock"**: condition at each handoff, temperature notes, multi-load templates.
- **"Chain of custody for damage claims"**: photo and video evidence at pickup, in transit and at delivery.

**FAQ:** change "What transportation inspection software features does VLX offer for fleet operations?" to cover cargo.

**Links in:** the container inspections and supply chain posts.

**Schema:** name "VLX Transportation & Cargo Inspection Software", `applicationSubCategory: "Cargo inspection software"`.

#### 14. `/real-estate/`

**Target:** property inspection software (140/mo, KD 28) + property inspection app (170/mo, KD 14).
**Why:** pos. 35.5 (15 → 29 after the update). The page never says "app". Its SERP is property-manager software, so VLX should lead with portfolios and lenders.

| Field | Current | Proposed |
|---|---|---|
| Title | `Property Inspection Software for Real Estate Teams \| VLX` | `Property Inspection Software & App for Portfolios \| VLX` |
| H1 | `Property Inspection Software for Real Estate` | `Property Inspection App for Real Estate Portfolios` |
| Meta | `Property inspection software for real estate teams – move-in/out checklists, image annotations and branded condition reports. Book a demo.` | `Property inspection software and app for real estate portfolios: move-in/move-out checklists, before/after photos and branded condition reports. Book a demo.` |

**H2 changes:**
- "Property Inspection Software for Managers and Portfolio Operators" → **"A property inspection app for every unit in the portfolio"**.

**Industry-only sections:**
- **"Move-in and move-out with before/after comparison"**.
- **"Property inspections for lenders and investors"**: walkthroughs and verification for loans.

**Remove:** "ai property inspection" wording (belongs to `/home-inspection-software/`) and "home inspection software".

**Links in:** the rental, apartment and commercial property checklists.

**Schema:** name "VLX Property Inspection Software", `applicationSubCategory: "Property inspection software"`.

#### 15. `/financial-institutions/`

**Target:** field exam software for banks and ABL + asset based lending software (70/mo, KD 0), until the collateral sub-page exists (D4).
**Why:** pos. 15.9 over 16 months (17.6 → 51.8 after the update). "abl field exam software" pos. 29.5. "asset based lending" never appears. The title is 66 characters, and the H1 repeats it.

| Field | Current | Proposed |
|---|---|---|
| Title | `Virtual Field Inspection Software for Financial Institutions \| VLX` (66) | `ABL Field Exam & Collateral Inspection Software \| VLX` |
| H1 | `Virtual Field Inspection Software for Financial Institutions` | `Field Exam Software for Banks and ABL Lenders` |
| Meta | `Virtual field inspection software for financial institutions – KYPiT validation, tamper-evident evidence, API integration for banks and ABL. Book a demo.` | `ABL field exam software for banks and lenders: collateral inspections, KYPiT validation, tamper-evident evidence and API integration. Book a demo.` |

**H2 changes:**
- Remove the duplicate H2 "Virtual Field Inspection Software for Financial Institutions" (it repeats the H1).
- New H2 **"Asset based lending software for faster field exams"**. It moves to the collateral sub-page when that page is built.

**Industry-only sections:**
- **"The field exam, step by step"**: request, third-party capture, validation, report to credit.
- Keep the savings calculator (unique to this page).

**FAQ to add:** "Is VLX asset based lending software?"

**Schema:** name "VLX Field Exam & Collateral Inspection Software", `applicationSubCategory: "Asset based lending software"`.

#### 16. `/app/countit/`

**Target:** AI object counting app (object counting app 10/mo; queries "object counting ai", "image counting software", "ai object counter").
**Why:** the 2nd most-visited service page in GA4, but it ranks poorly. The H1 has no keyword, and the 5 FAQs have no `FAQPage`. The product name appears three ways.

| Field | Current | Proposed |
|---|---|---|
| Title | `COUNTiT – AI-Powered Object Counting \| VLX` | `AI Object Counting App for Inventory – COUNTiT \| VLX` |
| H1 | `Snap, Count & Share` | `COUNTiT: AI Object Counting App for Inventory` |
| Meta | `COUNTiT uses AI to count objects from photos – inventory, assets, pallets, equipment. Snap a photo, get a verified count. Built into every VLX inspection.` | `AI object counting app that counts inventory, pallets and equipment from a photo. Snap, get a verified count, share it. COUNTiT by VLX. Book a demo.` |

**Fixes:**
- Use one name, **COUNTiT**, everywhere. Today the page also says "CountIt" and "Instacount". If Instacount is the in-inspection feature, name it "COUNTiT inside VLX inspections".
- Add `FAQPage` to the existing FAQ.
- Add the FAQ "How accurate is AI object counting?" (answer only with figures VLX confirms).

**Links in:** the inventory / COUNTiT posts of the Inventory–Collateral cluster.

**Schema:** complete the existing `SoftwareApplication` with `offers`, `featureList`, `applicationSubCategory: "AI object counting app"`, and the App Store / Google Play links in `sameAs`.

#### 17. `/app/kypit/`

**Target:** photo and location verification for inspections. The exact keyword comes from research before the rewrite: "photo fraud detection" has no measured volume, so compare "photo verification software", "image authentication software" and "inspection fraud".
**Why:** it only ranks for the brand. It is VLX's main differentiator and the most citable page for AI answers.

| Field | Current | Proposed |
|---|---|---|
| Title | `KYPiT – AI-Powered Fraud Detection \| VLX` | `Photo Verification Software for Inspections – KYPiT \| VLX` |
| H1 | `KYPiT: Know Your Product` | `KYPiT: AI Photo & Location Verification for Inspections` |
| Meta | `KYPiT detects fraud on every inspection – validating image authenticity, identity, device, location, and behavior with zero extra steps.` | `Photo verification software for inspections: KYPiT checks image authenticity, identity, device, location and behavior with zero extra steps. Book a demo.` |

The title and meta use "photo verification software" as a working keyword, to be replaced by whatever the research confirms.

**Add a FAQ with `FAQPage`:**
- "How does KYPiT detect a fake or recycled photo?"
- "What happens when an inspection gets a low KYPiT score?"
- "Which plans include KYPiT?" (Enterprise, as stated on the page)

**Schema:** complete the existing `SoftwareApplication` with `offers` (Enterprise), `featureList` (the 5 validation categories) and the chosen `applicationSubCategory`.

### P3

#### 18. `/mining/`

**Target:** mining inspection software (pos. 21) + mining safety software and mining compliance software (31 impressions each).

| Field | Current | Proposed |
|---|---|---|
| Title | `Mining Inspection Software for Mine Safety & Compliance \| VLX` (61) | `Mining Inspection Software for Safety & MSHA \| VLX` |
| H1 | `Mining Inspection Software for Safety & Compliance` | `Mining Inspection Software for MSHA Compliance` |
| Meta | Keep (155 characters, keyword first, CTA) | Keep |

**H2 changes:**
- "Why Mining Teams Need VLX" → **"Mining safety software for underground and surface crews"**.
- New H2 **"Mining compliance software for MSHA Part 46 and Part 48"** (already answered in the FAQ; promote it to a section).

**Links in:** a new MSHA checklist that links to the page.

**Schema:** name "VLX Mining Inspection Software", `applicationSubCategory: "Mining inspection software"`.

#### 19. `/hospitality/`

**Target:** hotel inspection software (10/mo) + housekeeping inspection software for hotels (pos. 49) + hotel quality assurance software (pos. 69).

| Field | Current | Proposed |
|---|---|---|
| Title | `Hospitality Inspection Software for Hotels & Brands \| VLX` | `Hotel Inspection Software for Brand Standards \| VLX` |
| H1 | `Hospitality Inspection Software for Brand-Standard Audits` | `Hotel Inspection Software for Housekeeping and QA` |
| Meta | `Hospitality inspection software for hotels and brands – room QA, housekeeping audits, food-safety logs and brand-standard reports. Book a demo.` | `Hotel inspection software for hospitality teams: room QA, housekeeping inspections, food-safety logs and brand-standard reports. Book a demo.` |

**H2 changes:**
- "Hospitality Inspection Software for Every Property" → **"Housekeeping inspection software for every room type"**.

**FAQ to add:** "What is hotel quality assurance software?"

**Links in:** the hotel mystery audit post, the hotel housekeeping use case and the hotel maintenance checklist. Check first that the clean-up (§5.4) does not retire them.

**Schema:** name "VLX Hotel Inspection Software", `applicationSubCategory: "Hotel inspection software"`.

#### 20. `/asset-verification/`

**Target:** asset verification software (20/mo, KD 3); the only query with impressions is "what is asset verification software" (pos. 32).

| Field | Current | Proposed |
|---|---|---|
| Title | `Asset Verification Software for Vendor & Equipment Checks \| VLX` (63) | `Asset Verification Software for Lenders \| VLX` |
| H1 | `Asset Verification Software for Vendor & Equipment Checks` (same as the title) | `Asset Verification Software for Equipment and Vendors` |
| Meta | Keep | Keep |

**Changes:**
- New first section **"What is asset verification software?"**: a 40–60-word definition for AI Overviews.
- Rename the H2 "Forensic vs. Pre-rensic" → **"Catch collateral fraud before funding, not after"**.
- Rename the FAQ "What is "pre-rensic" verification?" → "How does VLX catch collateral fraud before funding?" (same answer, without the jargon).
- Revisit in 3 months. If it still gets no traffic, merge it into `/financial-institutions/`.

**Schema:** name "VLX Asset Verification Software", `applicationSubCategory: "Asset verification software"`.

#### 21. `/service-companies/`

**Recommendation (D2):** 301 into `/field-operations/` and move its per-client branding and project grouping blocks there (see page 2).

**If it stays:**
- Remove all "digital", "virtual" and "video inspection software" wording.
- Remove the H2 "More Than Software – A Connected Platform".
- Make the page `noindex` if it is only used by sales.

---

## 7. Summary of metadata changes

| # | Page | Title | H1 | Meta |
|---|---|---|---|---|
| 1 | home-inspection-software | change | keep | change |
| 2 | field-operations | change | change | change |
| 3 | hub | change | change | change |
| 4 | inspection-companies | keep | change | change |
| 5 | safety | change | change | change |
| 6 | vehicle | change | change | change |
| 7 | quality | change | change | change |
| 8 | manufacturing | keep | change | keep |
| 9 | oil-and-gas | keep | change | keep |
| 10 | construction | change | change | change |
| 11 | virtual | change | change | change |
| 12 | insurance | change | change | change |
| 13 | transportation-logistics | change | change | change |
| 14 | real-estate | change | change | change |
| 15 | financial-institutions | change | change | change |
| 16 | countit | change | change | change |
| 17 | kypit | change | change | change |
| 18 | mining | change | change | keep |
| 19 | hospitality | change | change | change |
| 20 | asset-verification | change | change | keep |
| 21 | home-inspectors | 301 → page 1 | — | — |
| 22 | service-companies | 301 → page 2 (recommended) | — | — |

## 8. What VLX needs to provide

- Decisions D1–D5 (§4).
- Confirmed customer cases with figures for: manufacturing, construction, oil & gas, and any other industry where one exists.
- Real product screenshots for the hub's "How VLX works in 4 steps".
- VLX Home pricing for the `offers` on page 1.
