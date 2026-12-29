# Changes: COUNTiT and Financial Institutions pages

**Date:** December 24, 2026 (updated December 28, 2026)
**Pull requests:** [Visualogyx/VLX-Marketing#235](https://github.com/Visualogyx/VLX-Marketing/pull/235), merged into `dev`, plus a follow-up from branch `seo/home-inspection-urls-and-financial-keyword` that keeps the original Financial Institutions keyword
**Status:** follow-up pending review, nothing live yet. This document shows the pages with both applied
**Based on:** pages 15 and 16 of the [service pages proposal](PROPOSAL-VLX-Service-Pages-Reoptimization-2026-12-04-EN.md)

| Page | URL (no change) | Main keyword |
|---|---|---|
| COUNTiT | https://vlx.ai/digital-inspections-software/app/countit/ | AI object counting app |
| Financial Institutions | https://vlx.ai/digital-inspections-software/financial-institutions/ | virtual field inspection software for financial institutions (no change) |

## 1. Summary

- **COUNTiT now leads with its keyword** in the title, H1, meta description and first sentence.
- **Financial Institutions keeps its original keyword**, title, H1 and meta description, so the page covers every use case and not only field exams.
- **New content:** use cases on COUNTiT; a four-step process and a collateral section on Financial Institutions; two new FAQs on each page.
- **Bug fixed:** the Google Play buttons on the COUNTiT page lead to a 404 on the live site. They now open the correct listing.
- **Internal links:** both pages link to the hub with the anchor "digital inspections software", and to each other.

## 2. COUNTiT

### Metadata

| Field | Before | After |
|---|---|---|
| Title | COUNTiT — AI-Powered Object Counting \| VLX (42) | AI Object Counting App for Inventory – COUNTiT \| VLX (52) |
| H1 | Snap, Count & Share | AI Object Counting App: Snap, Count & Share with COUNTiT (56) |
| Meta description | COUNTiT uses AI to count objects from photos — inventory, assets, pallets, equipment. Snap a photo, get a verified count. Built into every VLX inspection. (154) | AI object counting app that counts inventory, pallets and equipment from a photo. Snap, get a verified count, share it. COUNTiT by VLX. Book a demo. (148) |
| Social sharing image | None | Photo of the pipe bundle |

### Hero

The H1 starts with the keyword and the intro explains what the app counts.

![COUNTiT hero before and after](countit-financial-pages-2026-12/countit-01-hero-before-after.jpg)

### New section: use cases

Four situations where people count from a photo. The loan collateral card links to Financial Institutions.

![New use cases section](countit-financial-pages-2026-12/countit-03-use-cases.jpg)

### New link to the hub

The "COUNTiT inside VLX inspections" section now links to `/digital-inspections-software/`.

![COUNTiT inside VLX, with the hub link](countit-financial-pages-2026-12/countit-05-inside-vlx.jpg)

### FAQs: from 5 to 6

- **New:** "Is there a free app to count objects?"
- **Reworded as a search query:** "How accurate is the count?" is now "How accurate is AI object counting?", and "Can I use it for inventory audits?" is now "Can I use COUNTiT as an inventory counting app?".
- **New FAQPage schema**, built from the same text the page shows.

![COUNTiT FAQs](countit-financial-pages-2026-12/countit-07-faq.jpg)

### Rewritten headings

| Before | After |
|---|---|
| Manual Counting vs CountIt | Manual counts vs. counting from a photo |
| Why Teams Need CountIt | Why manual inventory counts go wrong |
| The CountIt App | Count objects from a photo with the COUNTiT app |
| Instacount — Inside VLX Inspections | COUNTiT inside VLX inspections |
| How It Works | How to count objects with your phone camera |
| Get the CountIt app | Get the COUNTiT app |
| Try Instacount in VLX | Try COUNTiT inside VLX |

![Comparison section](countit-financial-pages-2026-12/countit-02-comparison.jpg)

![COUNTiT app section](countit-financial-pages-2026-12/countit-04-app.jpg)

![How it works section](countit-financial-pages-2026-12/countit-06-how-it-works.jpg)

### One product name

The page mixed CountIt, COUNTiT and Instacount. It now says **COUNTiT** throughout. "Instacount" stays only as the name of the field inside VLX, because users see that name in the app and on the pricing page.

### Google Play link

| | Listing ID | Result |
|---|---|---|
| Before | `com.VLX.countit` | 404 |
| After | `com.visualogyx.countit.app` | Opens the COUNTiT listing |

Both store listings were also added to the page's schema (`sameAs`).

## 3. Financial Institutions

### Metadata: no change

| Field | Text |
|---|---|
| Title | Virtual Field Inspection Software for Financial Institutions \| VLX (66) |
| H1 | Virtual Field Inspection Software for Financial Institutions (60) |
| Meta description | Virtual field inspection software for financial institutions — KYPiT validation, tamper-evident evidence, API integration for banks and ABL. Book a demo. (153) |

### Hero

The H1 stays the same. Only the end of the intro changed: it now says that inspections feed the loan origination and portfolio monitoring systems.

![Financial Institutions hero before and after](countit-financial-pages-2026-12/financial-01-hero-before-after.jpg)

### Rewritten section: the inspection layer

This section explains where VLX fits: the lending systems track the loan and VLX covers the on-site part. It also holds the new link to the hub.

![The inspection layer section, with the hub link](countit-financial-pages-2026-12/financial-03-inspection-layer.jpg)

### Process: from three steps to four

"Dispatch, Inspect, Verify" is now "Request the inspection, Capture on site, Validate the evidence, Report to credit". The last step is new.

![The process in four steps](countit-financial-pages-2026-12/financial-04-steps.jpg)

### New section: collateral by asset type

Each card links to the page that covers that asset: COUNTiT, Asset Verification, Vehicle and Real Estate.

![Collateral validation section](countit-financial-pages-2026-12/financial-05-collateral.jpg)

### FAQs: from 10 to 12

**New:** "Is VLX asset based lending software?"

![FAQ about asset based lending software](countit-financial-pages-2026-12/financial-06-faq-asset-based-lending.jpg)

**New:** "What is an ABL field exam?" Field exams stay on the page as one use case among others.

![FAQ about ABL field exams](countit-financial-pages-2026-12/financial-07-faq-abl-field-exam.jpg)

### Rewritten headings

| Before | After |
|---|---|
| The Old Way vs. The VLX Way | Paper inspections vs. digital inspections |
| Why Financial Institutions Need VLX | Where collateral verification breaks down |
| The VLX Solution | The inspection layer for your lending systems |
| Virtual Field Inspection Software for Financial Institutions (H2, repeated the H1) | Virtual field inspection features for financial institutions |
| How Financial Institutions Use VLX | How financial institutions use VLX, step by step |
| Related Use Cases | Related inspections for lenders |
| Ready to Modernize Your Field Exams? | Run your next field inspection in VLX |

![Comparison section](countit-financial-pages-2026-12/financial-02-comparison.jpg)

![Closing call to action](countit-financial-pages-2026-12/financial-08-cta.jpg)

The service schema, savings calculator, testimonials and existing FAQ answers did not change. The calculator keeps its original heading, "Calculate Your Field Exam Savings".

## 4. Mobile

![Both heroes on mobile](countit-financial-pages-2026-12/08-mobile-heroes.jpg)

## 5. Changes on other pages

| Where | Change |
|---|---|
| `/features/` | "CountIt app" is now "COUNTiT app" |
| Shared service page template | One text block can now contain links. Other pages look the same |

No URLs, redirects or analytics labels changed.

## 6. Decisions

1. **COUNTiT H1:** the December 4 proposal started with the brand. The new H1 starts with the keyword, following our title and H1 rule.
2. **"Asset based lending software":** Google shows borrowing base systems for this search, and VLX is not one. The page says that VLX works alongside that software.
3. **"Collateral validation" heading:** if a separate collateral page is built later, this heading should move there so the two pages do not compete.
4. **Financial Institutions keyword:** the original keyword stays. The December 4 proposal suggested "field exam software", but it would limit the page to one use case.

## 7. Checks

- The production build, type check and the repo's SEO checks (internal links, canonical, URL format and SEO signals) pass on the follow-up branch, which is up to date with `dev`.
- Titles and hub links were confirmed in the built HTML.
- "Before" images come from vlx.ai and "After" images from the branch, taken on December 24 and 28, 2026.

## 8. Next steps

- [x] Merge pull request #235 into `dev`
- [ ] Merge the follow-up from `seo/home-inspection-urls-and-financial-keyword` before the next release
- [ ] Review both pages on the dev site, on desktop and mobile
- [ ] After release, check that the Google Play buttons open the COUNTiT listing on vlx.ai
- [ ] After release, request indexing for both URLs in Search Console
- [ ] Add links from related blog posts to both pages in the CMS
