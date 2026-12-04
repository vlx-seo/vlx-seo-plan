# `SoftwareApplication` schema on the service pages: change log

**Date:** December 4, 2026
**Branch:** `seo/software-application-schema` (from `dev`) · **PR:** [Visualogyx/VLX-Marketing#196](https://github.com/Visualogyx/VLX-Marketing/pull/196)
**Source:** §5.3 and §6 of the service-page re-optimization proposal (Dec 4, 2026). Every value was checked against the live code and the rendered JSON-LD of each page on a local server.

---

## 1. What the schema type is

`SoftwareApplication` ([schema.org](https://schema.org/SoftwareApplication)) describes a piece of software: its name, category, operating systems, features and price.

Google uses it for the **Software App rich result** ([Google docs](https://developers.google.com/search/docs/appearance/structured-data/software-app)):

| Google property | Status | What VLX sends |
|---|---|---|
| `name` | Required | One name per page (table below) |
| `offers.price` | Required | `29` USD (Pro, per user per month, billed annually). `0` for the free COUNTiT app. |
| `aggregateRating` **or** `review` | Required (one of the two) | **Not sent** (see §4) |
| `applicationCategory` | Recommended | `BusinessApplication` (KYPiT: `SecurityApplication`) |
| `operatingSystem` | Recommended | `Web, iOS, Android` |

Without a rating, the pages are **not eligible for the star rich result**. The schema still tells Google and AI search engines which product each page is about, which category it belongs to, what it does and what it costs. That is the goal of this change: a clear entity per page, linked to the VLX platform.

Other schema.org properties used:

| Property | Meaning | Value |
|---|---|---|
| `applicationSubCategory` | Subcategory of the application | The page's main keyword |
| `featureList` | Features or modules of the application | The Feature section titles shown on the page (3–6) |
| `isPartOf` | The item this one belongs to | The VLX platform node `https://vlx.ai/#software` |
| `provider` | Who offers it | The VLX organization node `https://vlx.ai/#organization` |

---

## 2. How it fits in the site's graph

```
Organization  https://vlx.ai/#organization
   │ provider
SoftwareApplication "VLX"  https://vlx.ai/#software          ← hub, home, /product/ (unchanged)
   ▲ isPartOf
SoftwareApplication "VLX Safety Inspection Software"  {pageUrl}#software   ← NEW, one per service page
   ▲ isRelatedTo
Service "VLX for Safety & EHS"                                ← already existed
```

- Each page has its **own `@id`** (`{pageUrl}#software`). The old template reused `https://vlx.ai/#software` on all 17 industry pages, which created `@id` collisions and a wrong price (audit P0-6a/b). That mistake is not repeated.
- The `Service` node that already existed now points (`isRelatedTo`) to the page's own node instead of the platform node.

---

## 3. Record of what is added, page by page

### 3.1 New node on the 18 industry / use-case pages

All 18 share: `applicationCategory: BusinessApplication`, `operatingSystem: Web, iOS, Android`, `offers` = $29 Pro (link to `/pricing/`), `provider` = VLX, `isPartOf` = VLX platform. `description` = the page's existing Service description.

| # | URL | `name` | `applicationSubCategory` | `featureList` |
|---|---|---|---|---|
| 1 | `/digital-inspections-software/field-operations/` | VLX Field Inspection App | Field inspection app | Offline Mode with Auto-Sync; AI Walkthrough Inspections; Advanced Photo Markup and Editing Tools; Tasks & Work Orders; Branded Client-Ready Reports |
| 2 | `/digital-inspections-software/inspection-companies/` | VLX Inspection Management Software | Inspection management software | Tasks & Work Orders; Field Evidence Capture; Branded Client Reports; Team Management |
| 3 | `/digital-inspections-software/safety/` | VLX Safety Inspection Software | Safety inspection software | Safety Checklist Templates; Scoring & Failure Flagging; Incident Documentation; OSHA & Compliance Reporting |
| 4 | `/digital-inspections-software/vehicle/` | VLX Digital Vehicle Inspection Software | Digital vehicle inspection software | Vehicle Inspection Templates; GPS-Stamped Photo Capture; Branded PDF Reports; Offline Mode |
| 5 | `/digital-inspections-software/quality/` | VLX Quality Inspection Software | Quality inspection software | Scoring & Auto-Flagging; Conditional Logic Branching; Custom Statuses & Inspection Locking; Timestamped Audit Trail; Report Presets & Custom Word Templates |
| 6 | `/digital-inspections-software/manufacturing/` | VLX Manufacturing Inspection Software | Manufacturing inspection software | Scoring & Pass/Fail Logic; Custom Statuses & Workflows; Branded Reports & Data Exports |
| 7 | `/digital-inspections-software/oil-and-gas/` | VLX Oil and Gas Inspection Software | Oil and gas inspection software | Offline Mode for Remote Sites; Scoring & Safety Flagging; Branded Operator & Regulator Reports; Inspection Locking & Audit Trail |
| 8 | `/digital-inspections-software/construction/` | VLX Construction Inspection Software | Construction inspection software | Jobsite Safety Inspections; Progress Documentation; Punch Lists & Deficiency Tracking; Offline Mode |
| 9 | `/digital-inspections-software/virtual/` | VLX Virtual Inspection Software | Virtual inspection software | Third-Party Sharing with 3 Permission Roles; Geolocation Verification; KYPiT Photo & Data Validation; Real-Time Report Delivery; Inspection Locking & Chain of Custody |
| 10 | `/digital-inspections-software/insurance/` | VLX Insurance Inspection Software | Insurance inspection software | KYPiT Claims Evidence Validation; Photo Annotation & Damage Markup; Inspection Sharing with Policyholders & Third Parties; Two-Way API Integration with Claims Systems & CRMs |
| 11 | `/digital-inspections-software/transportation-logistics/` | VLX Transportation & Cargo Inspection Software | Cargo inspection software | Advanced Cargo & Vehicle Evidence Capture; Dynamic Templates for Multi-Load Capture; Offline Mode with Auto-Sync; Branded Trip & Customer Reports |
| 12 | `/digital-inspections-software/real-estate/` | VLX Property Inspection Software | Property inspection software | Property Inspection Templates; Photo Capture & Annotation; Third-Party Inspector Sharing; Custom Reports |
| 13 | `/digital-inspections-software/financial-institutions/` | VLX Field Exam & Collateral Inspection Software | Asset based lending software | KYPiT fraud detection; Custom inspection reports; API & workflow integration; Inspection locking |
| 14 | `/digital-inspections-software/mining/` | VLX Mining Inspection Software | Mining inspection software | Pre-Shift Equipment Inspections; MSHA Safety Compliance; Underground & Surface Audits; Offline Mode |
| 15 | `/digital-inspections-software/hospitality/` | VLX Hotel Inspection Software | Hotel inspection software | Room Quality Inspections; Kitchen & Food Safety; Maintenance Rounds & Work Orders; Branded Reports & Brand Audits |
| 16 | `/digital-inspections-software/asset-verification/` | VLX Asset Verification Software | Asset verification software | Inspection sharing with third parties; Barcode and field data capture; KYPiT data validation; Custom Word reports |
| 17 | `/digital-inspections-software/home-inspectors/` | VLX Home Inspector Software | Home inspector software | Smart Inspection Templates; Assign Inspections to Your Team; Evidence Capture & Photo Markup; Custom Report Outputs |
| 18 | `/digital-inspections-software/service-companies/` | VLX Inspection Software for Service Companies | Inspection software for service companies | Inspection Templates; Capture Data in the Field; Branded Client Reports; Tasks & Work Orders; Offline Mode |

`featureList` is read automatically from the page's Feature section, so it changes when the page changes. Four pages set it by hand because a section title alone said too little ("Reports", "Gather Data", "VLX AI"): asset-verification, financial-institutions, home-inspectors and inspection-companies.

Pages 17 and 18 may be redirected (decisions D1 and D2 of the proposal). If they are, their schema disappears with them; nothing else needs changing.

### 3.2 Existing nodes completed (4 pages)

| URL | `@id` (unchanged) | Added | Not added, and why |
|---|---|---|---|
| `/home-inspection-software/` (VLX Home) | `#vlx-home-software` | `applicationSubCategory: Home inspection software`; `featureList`: AI Walkthrough, Branded inspection reports, Online booking, Scheduling and job management; `offers`: **$69** per seat per month billed annually, link to `/home-inspection-software/pricing/` | The price is read from `VLX_HOME_PRICE`, the same constant the pricing page uses, so it cannot drift. The old code comment said there was no public pricing page; there is one now. |
| `/digital-inspections-software/app/countit/` | `#countit-software` | `applicationSubCategory: AI object counting app`; `featureList` (4); `offers`: **$0** (the page says "Free to download") | `sameAs` with App Store / Google Play: the store links are not on the site, so they are not invented. |
| `/digital-inspections-software/app/kypit/` | `#kypit-software` | `applicationSubCategory: Photo verification software` (working keyword from the proposal); `featureList`: the 5 validation categories as titled on the page | `offers`: KYPiT is included in Enterprise, which has no public price. An Offer without a price is useless to Google. |
| `/digital-inspections-software/` (hub) | `#software` | Nothing | It already has `offers` (AggregateOffer $29–$55), `featureList` and the other fields. |

---

## 4. What is NOT added, and why

- **`aggregateRating` / `review`.** The testimonials on the service pages are VLX platform reviews from Capterra and G2. They have no on-page `Review` markup, and they are not reviews of "VLX Safety Inspection Software". Marking them up would be a self-serving rating claim, which Google can treat as a manual action. The rating was removed from the platform node for the same reason in June. To add it later, the page must show the reviews with `Review` markup that matches the real Capterra/G2 counts.
- **A new `@id` for the platform.** The platform node `https://vlx.ai/#software` is still defined in a single place (`softwareApplicationSchema()` in `src/lib/schema.ts`).

---

## 5. Code changes

| File | Change |
|---|---|
| `src/lib/schema.ts` | New `VLX_PLATFORM_ENTRY_OFFER` ($29 Pro) and `serviceSoftwareApplicationSchema()`, which builds the per-page node. |
| `src/components/sections/SuperTemplate.tsx` | `industrySchema` gets `softwareName`, `applicationSubCategory` (both required) and `featureList` (optional). Emits the new node. The `Service` now points to it. |
| 18 `*Content.tsx` files | Each page's `softwareName` and `applicationSubCategory` (plus `featureList` on 4 pages). |
| `home-inspection-software/page.tsx`, `app/countit/page.tsx`, `app/kypit/page.tsx` | Fields from §3.2. |

Because `softwareName` and `applicationSubCategory` are required in the type, a new SuperTemplate page with `industrySchema` will not build without them.

---

## 6. Checks done

- `tsc --noEmit`: no errors.
- `verify-seo-invariants.js` (18/18) and `verify-canonical-url.js` (14/14): OK.
- Local server: the 22 pages above were fetched and their JSON-LD parsed. Every page outputs exactly one `SoftwareApplication` with the expected `@id`, name, subcategory, price and `isPartOf`. No page repeats an `@id`. Every `Service` points to its own page's node.

## 7. After deploy

- Run 2–3 pages through the [Rich Results Test](https://search.google.com/test/rich-results) and the [Schema Markup Validator](https://validator.schema.org/). Expected result: valid `SoftwareApplication`, with a Google warning that `aggregateRating` or `review` is missing. That warning is expected (§4).
- When the proposal's metadata changes land (titles and meta descriptions), update `applicationSubCategory` only if a page's main keyword changes.
