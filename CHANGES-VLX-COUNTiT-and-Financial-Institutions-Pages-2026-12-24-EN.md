# Changes: COUNTiT and Financial Institutions pages

**Date:** December 24, 2026 (updated December 28, 2026)
**Pull request:** [Visualogyx/VLX-Marketing#235](https://github.com/Visualogyx/VLX-Marketing/pull/235), branch `seo/countit-financial-reoptimize` into `dev`
**Status:** merged into `dev`, not live yet
**Based on:** pages 15 and 16 of the [service pages proposal](PROPOSAL-VLX-Service-Pages-Reoptimization-2026-12-04-EN.md)

| Page | URL (no change) | Main keyword |
|---|---|---|
| COUNTiT | https://vlx.ai/digital-inspections-software/app/countit/ | AI object counting app |
| Financial Institutions | https://vlx.ai/digital-inspections-software/financial-institutions/ | field exam software (can be replaced, see [section 4](#4-alternative-keywords-for-financial-institutions)) |

## 1. Summary

- **Each page now leads with its own keyword** in the title, H1, meta description and first sentence.
- **New content:** use cases on COUNTiT; a four-step field exam and a collateral section on Financial Institutions; two new FAQs on each page.
- **Bug fixed:** the Google Play buttons on the COUNTiT page lead to a 404 on the live site. They now open the correct listing.
- **Internal links:** both pages link to the hub with the anchor "digital inspections software", and to each other.
- **Open option:** "field exam software" describes one use case. Section 4 lists broader keywords that can replace it.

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

### Metadata

| Field | Before | After |
|---|---|---|
| Title | Virtual Field Inspection Software for Financial Institutions \| VLX (66) | ABL Field Exam & Collateral Inspection Software \| VLX (53) |
| H1 | Virtual Field Inspection Software for Financial Institutions (60) | Field Exam Software for Banks and ABL Lenders (45) |
| Meta description | Virtual field inspection software for financial institutions — KYPiT validation, tamper-evident evidence, API integration for banks and ABL. Book a demo. (153) | ABL field exam software for banks and lenders: collateral inspections, KYPiT validation, tamper-evident evidence and API integration. Book a demo. (146) |

### Hero

![Financial Institutions hero before and after](countit-financial-pages-2026-12/financial-01-hero-before-after.jpg)

### Rewritten section: the field exam layer

This section explains where VLX fits: the lending software calculates borrowing bases and VLX covers the on-site part. It also holds the new link to the hub.

![The field exam layer section, with the hub link](countit-financial-pages-2026-12/financial-03-field-exam-layer.jpg)

### Process: from three steps to four

"Dispatch, Inspect, Verify" is now "Request the exam, Capture on site, Validate the evidence, Report to credit". The last step is new.

![The field exam in four steps](countit-financial-pages-2026-12/financial-04-steps.jpg)

### New section: collateral by asset type

Each card links to the page that covers that asset: COUNTiT, Asset Verification, Vehicle and Real Estate.

![Collateral validation section](countit-financial-pages-2026-12/financial-05-collateral.jpg)

### FAQs: from 10 to 12

**New:** "Is VLX asset based lending software?"

![FAQ about asset based lending software](countit-financial-pages-2026-12/financial-06-faq-asset-based-lending.jpg)

**New:** "What is an ABL field exam?"

![FAQ about ABL field exams](countit-financial-pages-2026-12/financial-07-faq-abl-field-exam.jpg)

### Rewritten headings

| Before | After |
|---|---|
| The Old Way vs. The VLX Way | Paper field exams vs. digital field exams |
| Why Financial Institutions Need VLX | Where collateral verification breaks down |
| The VLX Solution | The field exam layer for your asset based lending software |
| Virtual Field Inspection Software for Financial Institutions (H2, same text as the H1) | Field exam software features for lenders |
| How Financial Institutions Use VLX | The field exam, step by step |
| Related Use Cases | Related inspections for lenders |
| Ready to Modernize Your Field Exams? | Run your next field exam in VLX |

![Comparison section](countit-financial-pages-2026-12/financial-02-comparison.jpg)

![Closing call to action](countit-financial-pages-2026-12/financial-08-cta.jpg)

The service schema now uses "Field exam software" as its type and the new description. The savings calculator, testimonials and existing FAQ answers did not change.

## 4. Alternative keywords for Financial Institutions

**"Field exam software" was kept because it was convenient:** it is the keyword in the December 4 proposal and it is already in `dev`. It can be replaced by any option below.

The reason to change it is scope. A field exam is one use case, mainly in asset based lending. The page also covers collateral by asset type, evidence validation, reporting and integrations.

### Options that cover the whole page

| Option | Keyword | What it covers | What Google shows (US) | Fit |
|---|---|---|---|---|
| **A (recommended)** | financial services inspection software | Every use case and every type of institution | General inspection software lists. A VLX blog post about asset based lending inspections is already second | Best |
| B | inspection software for financial institutions | Same scope as A, and matches the URL and page name | Not checked | Very good |
| C | inspection software for banks | All use cases, but names banks only | Mostly construction draw inspection companies | Good |
| D | inspection software for lenders | All use cases, but names lenders only | Mostly construction draw and property inspection tools, checked with "lender inspection software" | Good |
| E | collateral inspection software | The main job of the page, less about reporting and integrations | Collateral and property data companies, checked in September | Medium |
| F | virtual field inspection software for financial institutions | The keyword before this change. "Virtual" leaves out on-site inspections | Not checked | Medium |

**Search demand:** the keyword tool (Ranki, December 28, 2026) shows no measurable US volume for options A to D. Earlier checks found none for E and F, or for "field exam software". The choice should therefore depend on how well each keyword describes the page, not on expected traffic.

### Ready-to-use copy

| Option | Title | H1 | Meta description |
|---|---|---|---|
| A | Financial Services Inspection Software \| VLX (44) | Financial Services Inspection Software for Banks and Lenders (60) | Financial services inspection software for banks and lenders: verify collateral on site with KYPiT checks and tamper-evident evidence. Book a demo. (147) |
| B | Inspection Software for Financial Institutions \| VLX (52) | Inspection Software for Financial Institutions and Lenders (58) | Inspection software for financial institutions: verify collateral, run field exams and keep tamper-evident evidence with KYPiT checks. Book a demo. (147) |
| C | Inspection Software for Banks and Lenders \| VLX (47) | Inspection Software for Banks, Lenders and ABL Teams (52) | Inspection software for banks and lenders: verify collateral, run field exams and send tamper-evident reports to your loan systems. Book a demo. (144) |
| D | Inspection Software for Lenders and Banks \| VLX (47) | Inspection Software for Lenders, Banks and ABL Teams (52) | Inspection software for lenders: verify inventory, equipment, vehicles and property with KYPiT checks and tamper-evident evidence. Book a demo. (143) |
| E | Collateral Inspection Software for Lenders \| VLX (48) | Collateral Inspection Software for Banks and Lenders (52) | Collateral inspection software for banks and lenders: verify inventory, equipment, vehicles and property with tamper-evident evidence. Book a demo. (147) |
| F | Virtual Field Inspections for Financial Institutions \| VLX (58) | Virtual Field Inspection Software for Financial Institutions (60) | Virtual field inspection software for financial institutions: KYPiT validation, tamper-evident evidence and API integration for banks. Book a demo. (147) |

### Recommendation

Use **option A** as the main keyword. Keep "field exam" and "collateral inspection" as secondary terms in the sections that already cover them, so no content is lost.

### Overlaps to avoid

- **Option E** is close to the blog post about collateral asset inspections. If it is chosen, that post should link to this page.
- **Option F** is close to the Remote Inspections page (`/digital-inspections-software/virtual/`).

### Checked and not recommended

| Keyword | US searches per month | Why not |
|---|---|---|
| lender inspection | 590 | Most related searches come from tenants asking about apartment inspections |
| asset based lending software | 90 | Google shows borrowing base systems, and VLX is not one |
| collateral management software | 20 | A different type of product |
| loan monitoring software | 10 | A different type of product |
| bank audit software | 10 | Refers to internal audit and compliance tools |

### What would change

A small pull request would update the title, H1, meta description, social title, first sentence, hero image alt text, features heading, service schema and the hub card label. The sections, FAQs, images and links stay the same.

## 5. Mobile

![Both heroes on mobile](countit-financial-pages-2026-12/08-mobile-heroes.jpg)

## 6. Changes on other pages

| Where | Change |
|---|---|
| Hub, `/digital-inspections-software/` | The financial card label changed from "Virtual Field Inspection Software" to "Field Exam Software", to match the page it opens |
| `/features/` | "CountIt app" is now "COUNTiT app" |
| Shared service page template | One text block can now contain links. Other pages look the same |

![Hub card with the new label](countit-financial-pages-2026-12/09-hub-card.jpg)

No URLs, redirects or analytics labels changed.

## 7. Decisions

1. **COUNTiT H1:** the December 4 proposal started with the brand. The new H1 starts with the keyword, following our title and H1 rule.
2. **"Asset based lending software":** Google shows borrowing base systems for this search, and VLX is not one. The page says that VLX works alongside that software.
3. **"Collateral validation" heading:** if a separate collateral page is built later, this heading should move there so the two pages do not compete.
4. **Financial Institutions keyword:** "field exam software" stays for now. It can be changed to one of the options in section 4.

## 8. Checks

- The production build, type check and the repo's SEO checks (internal links, canonical, URL format and SEO signals) pass on the current `dev`.
- Titles and hub links were confirmed in the built HTML.
- "Before" images come from vlx.ai and "After" images from the branch, both taken on December 24, 2026.

## 9. Next steps

- [x] Merge the pull request into `dev`
- [ ] Decide whether to keep "field exam software" or use an option from section 4, ideally before the release
- [ ] Review both pages on the dev site, on desktop and mobile
- [ ] After release, check that the Google Play buttons open the COUNTiT listing on vlx.ai
- [ ] After release, request indexing for both URLs in Search Console
- [ ] Add links from related blog posts to both pages in the CMS
