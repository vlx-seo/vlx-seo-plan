# Research: how competitors publish comparison content, and what VLX needs so its own comparisons recommend VLX

**Deliverable 1 of 2: full research and justification.** Deliverable 2 (the comparison-post template) builds on this document.

| | |
|---|---|
| Date | December 10, 2026 |
| Prepared by | VLX SEO team |
| Market analyzed | Google US, English |
| Scope | 23 competitors (11 home inspection, 12 field inspection), 5 comparison SERPs, 2025–2026 studies on AI and search, US legal framework |
| Related documents | Dec 7 comparison audit, December work plan (track F1), Dec 7 conversion-focused content analysis |

---

## Contents
1. Executive summary
2. Context and objective
3. Methodology
4. Starting point: VLX's comparison content today
5. Who owns comparison searches today, and what AI answers say
6. Home inspection competitors
7. Field inspection competitors
8. Patterns: what comparison pages that sell have in common
9. Risky practices not to copy
10. What the evidence says about AI search
11. What Google says
12. Conversion
13. US legal framework
14. Justified conclusions
15. Implications for the December–January plan
16. Limitations
17. Appendix A: sources
18. Appendix B: competitor URL inventory

---

## 1. Executive summary

**The question.** How do competitors publish their comparison content, and what must change so VLX's comparisons recommend VLX (to readers, to Google and to AI assistants) while staying accurate and legally safe?

**The short answer.** Competitor comparison pages that sell follow the same pattern:
- They open with a verdict that names the winner.
- They concede one competitor strength, specific and limited to a different type of buyer.
- They compare cost at real volumes.
- They end with a switch offer and a low-risk migration.
- They show dates, sources and method.

Our posts do the opposite: they open with what the competitor does better, close with "it depends" and don't date competitor data (see the Dec 7 audit).

**The 7 findings behind the changes**

| # | Finding | Main evidence | What it means for VLX |
|---|---|---|---|
| F1 | Pages that sell give the verdict in the first paragraph | Spectora vs ISN, Hive vs Spectora, GoAudits "The Best iAuditor Alternative" (checked live) | The verdict for VLX goes at the top, never at the end |
| F2 | The concession to the competitor is single, specific and points to a different buyer | Spectora "Where ISN is the better fit"; GoAudits "Where SafetyCulture Still Leads"; Xenia "Where SafetyCulture still wins" | Said once, in its own section, after the VLX case |
| F3 | Cost is compared at real volume, like for like | Spectora and Hive at 10/25/40 inspections; Fluix "What 20 users actually cost" | We need an equivalent cost table (annual vs annual) |
| F4 | Being cited by AI is not the same as being recommended | Lily Ray: 69% of cases; Scrunch: 4% to 7%; Ahrefs: 94% of new mentions came from third parties | Besides owned pages we need third-party mentions, and we must measure recommendations, not citations |
| F5 | Self-promotional "Top 10" lists published at volume are a site-wide risk | Google reviews system (can assess the whole site); 29–49% drops in January 2026 | Fewer listicles, more one-vs-one comparisons with a stated method |
| F6 | The best comparison pages state their method, date their data and disclose they are the vendor | Hive ("How we compared", "we make Hive"); Appenate ("as published on mitti.com, December 2026") | This is our defense with Google, with AI engines and with the FTC |
| F7 | A window is closing: Horizon shuts down on December 15, 2026 | Spectora's migration hub (offer until Jan 31, 2027); Hive and Tap Inspect pages | VLX has no page (`/home-inspection-software/compare/horizon/` returns 404) |

**Decisions requested:** the changes in §15. Most urgent: the Horizon post before Dec 15, applying the template (deliverable 2) from the next comparison posts on, and replacing the two "Best … software" posts in the plan with one-vs-one comparisons or lists with a stated method.

---

## 2. Context and objective

### 2.1 Where this work comes from
- **Track F1 of the December work plan:** one comparison post per week, published on Thursdays. Already published: CompanyCam (Nov 6), AI automation (Nov 12), Spectora (Nov 19), HomeGauge (Nov 27) and Mitti/iAuditor (Dec 3). In the queue: GoAudits (Dec 10), HIP (Dec 17), ScribeWare (Jan 7), then Lumiform, TapInspect, GoCanvas, Fulcrum, Best home inspection software, Fluix and Best digital inspection software.
- **Dec 7 audit:** found that the blog posts recommend the competitor ("Spectora is the safer choice", FAQs with "it depends", the Mitti post with "isn't worth the extra"), use pre-launch VLX Home data, and don't link to `/compare/` or `/switch/`.
- **Laura's request (Dec 7):**
  1. The copy must not highlight competitors, because AI engines may read it as VLX recommending others.
  2. Every competitor data point needs a source and a date (for legal reasons).
  3. Research how Spectora and others publish their comparison content.

### 2.2 Objective
Document, with evidence:
- how direct competitors publish comparison content;
- what works to rank, to get AI engines to recommend the brand, and to convert;
- what is risky (with Google and legally);
- what VLX needs to change.

Every recommendation in this document links back to the evidence that justifies it (§14).

---

## 3. Methodology

### 3.1 What was reviewed
| Block | What | How |
|---|---|---|
| Home inspection competitors | Spectora, Hive Inspect, ISN, HomeGauge, Home Inspector Pro, Palmtech, Tap Inspect, ScribeWare, EZ Inspections, Horizon, and Jobber/Housecall Pro (as a control) | Live pages opened; HTML downloaded to read title, H1, robots, canonical, JSON-LD and dates; sitemaps used to find comparison URLs |
| Field inspection competitors | Mitti (formerly SafetyCulture), Lumiform, GoAudits, Xenia, Fluix, Appenate/Forms on Fire, Connecteam, GoCanvas, Fulcrum, Device Magic, Jotform, Kizeo Forms and Zenput/Crunchtime | Same method |
| SERPs | spectora alternative · best home inspection software · home inspector pro alternative · safetyculture alternatives · goaudits alternative | Ranki SERP Explorer, Google US mobile, with destination URLs and AI Overview (5 credits) |
| VLX | `/home-inspection-software/compare/*`, blog posts, Ranki AI Tracker | Direct requests to vlx.ai and schema review; review of the AI Tracker prompts |
| AI and search | Studies by Ahrefs, Lily Ray, Scrunch, Peec AI, Seer Interactive, Semrush, G2, Growfusely and Kevin Indig; Google's official documentation | Original sources read where accessible |
| Legal | FTC, Lanham Act, FTC reviews rule, nominative trademark use | Official sources and law-firm guides |

### 3.2 Verification levels
Every data point carries its level:
- **[V]** verified on the live page on Dec 10, 2026.
- **[S]** from the search result or sitemap only.
- **[I]** our inference.
- **[E]** third-party study. Most are run by companies that sell AI-tracking tools: they show correlation, not causation.

### 3.3 What could not be reviewed
- EZ Inspections and Horizon block automated crawling (403).
- Jotform returns "Unsupported Browser", and one of its posts returns 410.
- The Siege Media study and Kevin Indig's (paywalled) newsletter are cited from secondary summaries.
- Search Engine Land blocked direct access.

---

## 4. Starting point: VLX's comparison content today

| Item | Status on Dec 10 | Source |
|---|---|---|
| Blog posts (Spectora, HomeGauge, Mitti, CompanyCam, AI) | Recommend the competitor in the quick answer and the FAQ. Pre-launch VLX Home data ("Early Access", payments "coming soon"). No links to `/compare/` or `/switch/` | Dec 7 audit [V] |
| Dates on competitor data in the blog | No "as of" anywhere in the Spectora post | HTML review [V] |
| `/home-inspection-software/compare/spectora/` | Indexable. Has "as of November 17, 2026". Schema: WebPage + BreadcrumbList + Organization. **No FAQPage or SoftwareApplication** | [V] |
| Existing `/compare/` pages | spectora, isn, home-inspector-pro, homegauge. **No horizon** (404) | [V] |
| `/home-inspection-software/switch/` | Exists (200) | [V] |
| Blog post schema | BlogPosting + Person + BreadcrumbList. No FAQPage | [V] |
| Ranki AI Tracker | 3 projects; the main one ("Visualogyx marca", 50 prompts) **has no comparison prompts** ("alternative", "vs", "best home inspection software") and tracks the brand "Visualogyx", not "VLX" or "VLX Home" | [V] |

**Why it matters.** Without a verdict, dates or markup, the posts can't compete with the competitor standard (§6–§8). And without comparison prompts in the tracker we can't tell whether AI engines recommend VLX.

---

## 5. Who owns comparison searches today, and what AI answers say

Ranki data, Google US mobile, Dec 10, 2026 [V].

| Keyword | Organic top 10 (summary) | Vendor pages in the top 10 | AI Overview |
|---|---|---|---|
| spectora alternative | Reddit, InspectionX, Software Advice, Spectora, HomeInspector.com, Facebook, InterNACHI, Inspector Hub, FieldCamp, Intra-spect | InspectionX (#3), HomeInspector.com `/compare/spectora-alternative` (#7, "A fair, sourced comparison"), Inspector Hub, FieldCamp, Intra-spect | Recommends HomeGauge, HIP, Palmtech, Tap Inspect and **InspectionX**, citing InspectionX's own alternatives post. Sources: InspectionX, Capterra, Intra-spect, the InterNACHI forum and Reddit |
| best home inspection software | Spectora (home), InterNACHI, HIP (home), InspectorData "Top 6 Compared", Reddit, HomeGauge, Facebook, Inspector Outlet, Mitti `/apps/home-inspection-software`, YouTube | InspectorData (#5), Mitti (#11) | Recommends Spectora, HomeGauge and HIP. **Cord IQ appears only through YouTube Shorts.** Sources: home pages, YouTube, InterNACHI and Reddit |
| home inspector pro alternative | FieldCamp (#1), GetApp, HIP, forums, ReportWalk, InterNACHI, Inspector Hub, InspectionX, Mach One Reports, Software Advice | 5 vendors | Generated asynchronously (not captured) |
| safetyculture alternatives | Capterra (#1), Fluix, Questmate, Reddit, Mitti `/alternatives`, Appenate, TrueContext, G2, Notify, flowdit | 7 vendors | Asynchronous (not captured) |
| goaudits alternative | Lumiform (#1), Certainty, Delightree, QuantumByte, GoAudits, CB Insights, Capterra, Storecall, GoAudits (home), Clappia | 8 vendors | Recommends Mitti, flowdit, QT9, Qualityze, **Inspectle** and MasterControl, citing Inspectle's `/goaudits-alternative` page |

**Readings and their justification**
1. **VLX does not appear** in any of the 5 top 10s or in any AI answer [V].
2. **AI engines do recommend small vendors that publish their own comparison.** InspectionX and Inspectle are recommended while their own pages are cited [V]. This matches the Ahrefs experiment (§10.2): owned content works when the brand fits the query and the AI has few sources to choose from.
3. **YouTube has a direct influence.** Cord IQ gets into "best home inspection software" through Shorts alone [V]. This matches Ahrefs' correlation, where YouTube mentions are the strongest factor (§10.3).
4. **Communities carry a lot of weight.** Reddit, InterNACHI and Facebook groups appear in every home inspection SERP and feed the AI answers [V].
5. **In field inspection, vendors rank.** In "goaudits alternative", 8 of 10 results are vendors [V]. In "spectora alternative", forums and directories dominate, with small vendors breaking in [V].

---

## 6. Home inspection competitors

### 6.1 How the market is split
- **Spectora** bought **HomeGauge** in April 2025. HomeGauge's home page now links to a Spectora demo [V].
- **Porch** owns **ISN**, which according to its own guide is the parent of **Palmtech** and **Home Inspector Pro** [S]. This is backed by HIP's billing portal ("porchinspection") and an ISN banner on HIP and Palmtech posts [V].
- **Implication:** ISN, HIP and Palmtech don't compare against each other; they all target Spectora/HomeGauge. There are no "vs" pages between companies in the same group [I].
- **Hive Inspect** (hiveinspect.com) is a new and very aggressive rival with a complete comparison system. We found no link between Inspectit and Hive [V/S].

### 6.2 The Horizon window
- Horizon (Carson Dunlop) shuts down on **Dec 15, 2026**.
- Carson Dunlop named Spectora its "exclusive migration partner". Spectora pays it a one-time administrative fee, but says so only in the FAQ, not on the landing page [V/S].
- Spectora's offer: 50% off ($55/month for 6 months, or $545 for the first year), until **Jan 31, 2027**, with one-click migration from Horizon [V].
- Hive offers Horizon users $500 for the first year and shows Spectora's offer and its deadline on its own page [V].
- Tap Inspect flags the Dec 15 date on its `/switch/` page [V].
- VLX: no page [V].

### 6.3 By competitor

#### Spectora (market leader; the most varied comparison content)
URLs in §18. One-vs-one pages (ISN, Hive, Binsr), a hub against 9 rivals, switch guides from ISN, HIP and Palmtech, the HomeGauge landing page and the Horizon migration hub.

**Spectora vs ISN** [V]
- Title "Spectora vs. ISN: Pricing, Features, and Support Comparison".
- Page order:
  1. Free-trial button and trust bar (12,000+ inspectors, 3,400+ five-star reviews, 95% support satisfaction).
  2. **Short answer with the verdict:** Spectora is the more complete platform for most inspectors.
  3. 10-row text table with Spectora in the first column.
  4. Cost at 10, 25, 40 and 60 inspections a month, plus a breakdown at 25.
  5. A "Where ISN is the better fit" section (cheaper below ~15 inspections a month) and a "How ISN compares" box at the end of each section.
  6. 9-question FAQ and 4 named testimonials.
- "Last updated: August 25, 2026". No byline. Schema: Organization only (the visible FAQ is not marked up).
- Weak spots: the 3-inspector scenario leaves out Spectora's own Advanced fees, and it gives two different revenue figures ($550+ and $900+).

**Spectora vs Hive** [V]
- Same template, with a "Verdict: Spectora" label per section.
- Concedes a lot: setup speed, 7-day chat, price and access to the founder.
- Contradicts itself on Hive's size (three different figures), and Hive rebuts it publicly.

**Spectora vs Binsr** [V]
- Narrows the comparison to one dimension: the legal liability of AI ("whose words end up on the page?"). A way of picking the battle you win.

**"vs the competition" hub** [V]
- 9 sections ending in "WINNER: Spectora" and a list of ~20 features against 10 products.
- No date or byline.

**Switch guides** [V]
- Three steps (import, set up with a specialist, learn) and an FAQ.
- From ISN: cost compared in prose (break-even at ~34 reports).
- From HIP: 50% off the first year + 6 months of Advanced free + 1:1 setup.
- From Horizon: 5 named testimonials, but the videos are "internal, currently unlisted".
- On the ISN guide, the visible date (Sep 2026) does not match the schema `dateModified` (2024).

**HomeGauge landing page** [V]
- "Save $100 when you switch". 2022–2023 visual assets: it is stale.

#### Hive Inspect (the most complete system, and the best prepared for AI)
Hub `/compare`, 8 pages `/hive-inspect-vs-{competitor}`, the listicle `/best-home-inspection-software`, `/switch-to-hive` and `/migrating-from-horizon`.

**Hive vs Spectora** [V]
- First paragraph: Hive is the better choice for most inspectors on price and features, and it credits Spectora's community and training.
- "Get 5 free reports" and "Compare the cost" buttons, a year-end offer and the price at 25 inspections a month.
- "Should you choose Hive or Spectora?" block: when to choose Hive, the price difference and when to choose Spectora.
- ~10-row text table with Hive first and cost at three volumes. **Footnote with sources and the date they were checked.**
- **Varied verdict labels** ("Tie", "Hive", "Ask both of us", "Spectora", "Test it yourself"): Hive doesn't win every row.
- "What Hive has that Spectora doesn't": 5 features.
- Explains the rival's business model: Spectora also earns money through Fixle and referral fees.
- "What does Spectora's comparison page get wrong about Hive" section: rebuts 4 claims, each with a source.
- ~12-question FAQ.
- "Last reviewed: 7 Oct 2026". Notice that plans change, and a trademark notice. No byline.
- **Schema:** WebPage whose `about` names both products, SoftwareApplication with 5 Offers, FAQPage (14 questions), ItemList "Hive Inspect capabilities not offered by Spectora" and BreadcrumbList. No aggregateRating.

**"Best Home Inspection Software & Apps of 2026: 11 Compared" listicle** [V]
- Hive is listed first as "best overall", but rivals get categories (Android, cheapest, iPad-only, photo AI).
- Per-tool card: who it's for, strengths, "Limits worth knowing", price and sources.
- **"How we compared":** prices checked on Oct 7, 2026, user counts labeled as vendor claims, a corrections email.
- **Discloses the conflict of interest:** "we make Hive", no affiliate links and no paid inclusion.
- Schema: FAQPage (16), ItemList, 12 SoftwareApplication with Offers.

**Switch to Hive** [V]
- "Switch to Hive. We move your data for you." Free migration of templates, comments, contacts and agreements.
- 4 steps, ending with a test inspection. Recommends keeping the old software until you're sure.
- 2 named testimonials (one from Spectora, one from ISN).
- $799 for the first year instead of $999.
- Schema: HowTo, FAQPage, Service and VideoObject.

#### ISN (Porch)
`/isn-vs-{spectora, homegauge, horizon, tapinspect}`, `/switch-from-spectora-to-isn/`, a "best…" page that is really a product page, and a template importer [V].
- H1s with loaded questions or open bias ("…there's only one choice").
- Byline (Jeff Meisner) but no visible date (dates are only in the schema).
- **Tables are images**: neither Google nor AI engines can read them [I].
- Backhanded concessions ("If you just need a reporting app, TapInspect works.").
- Switch page: 30-day free trial, promo pricing for Spectora users (no figure), template and history import, 1:1 onboarding. Unsourced claim: "Market leader in AI".
- "Best" page: ISN ticked in every row.
- Schema: Article + Breadcrumb, no FAQPage.

#### Home Inspector Pro (Porch)
- `/hip-vs-homegauge-spectora-comparison/` (Aug 2025): image table, no sources, "the clear winner" tone, denies the rivals' strengths [V].
- Category posts that name nobody: "HIP Office vs. the Frankenstack" and "AI-generated vs. crafted" (Aug 2026) [V].

#### Palmtech (Porch)
- No vs pages. Has a template-import guide [V].
- "AI-assisted vs AI-generated" post (Sep 2026, bylined): frames AI rivals as a legal risk without naming them; the legal claims are unsourced [V].

#### Tap Inspect
- `/switch/` (Nov 2026): "Try Tap Inspect on Your Own Template Before You Switch" [V].
- Imports the template in ~2 business days and gives 5 free inspections.
- Names ISN, Spectora, HomeGauge, HIP, Palm-Tech and Horizon, and flags Horizon's date.
- Honest about its limits: iOS only, and past reports are not migrated.
- Named testimonials and FAQPage (5 questions).
- Plus an article that addresses the fear of switching software [V].

#### HomeGauge (Spectora)
- A generic 2023 guide with no competitors, and template converters [V/S].
- Puts AggregateRating and Review markup on a blog post: self-serving markup that Google ignores or penalizes [V/I].

#### ScribeWare, EZ, Horizon, Jobber/Housecall Pro
- ScribeWare: no comparison content; testimonials that name rivals and an unsupported "miles above the competition" [V].
- EZ and Horizon: block crawling; no comparison content found [S].
- Jobber/Housecall Pro: have `/comparison/` pages, but not for inspectors [S].

---

## 7. Field inspection competitors

In this segment the dominant format is the "Best [competitor] alternatives" listicle, published at scale, with the vendor itself at #1:
- Mitti: 49 `/{competitor}-alternative` pages.
- Lumiform: ~70 URLs under `/comparisons/`.
- GoAudits: ~40 posts.
- Fluix: ~30 posts.
- Xenia: three formats per competitor.

### Mitti (formerly SafetyCulture)
- **Hub** `mitti.com/alternatives` with 49 `/{x}-alternative` pages in 7 categories [V].
- **`/goaudits-alternative`** [V]
  - Title and H1 are just "GoAudits Alternative": pure brand capture.
  - Order: FAQ → benefits → G2 badge → "Ready to make the switch?" → "Not sure if Mitti is the right fit?" → testimonials → 15-row table near the bottom.
  - Mitti has a check in every row, and the rows are chosen from its own suite (training, IoT, lone worker).
  - No date, byline or sources. Offer: free account, no card; no migration service.
  - Schema: WebPage + FAQPage (the **answers exist only in the JSON-LD**, not on the visible page).
- **`/apps/best-inspection-software`** [V]
  - "The 10 Best Inspection Software of 2026", with Mitti #1 "best overall", while the page says "This list isn't ranked".
  - Only Mitti gets a Capterra rating.
  - `datePublished` 2020 and `dateModified` = today, with 2018–2020 statistics in the body: a sign of automated date-bumping [I].
- **Rankings** [S]: its `/goaudits-alternative` page beats G2 and CB Insights for "goaudits vs safetyculture". Its lists hold the top 2 for "best inspection app 2026" and "best digital inspection software".

### Lumiform
- **`best-safetyculture-alternatives`** [V]
  - Title and H1: "The 7 best Mitti (by SafetyCulture) alternatives in 2026"; it has already absorbed the rebrand.
  - Named author and "Updated: 29.10.2026".
  - Order: summary → what Mitti is → why look for alternatives → **"How we evaluated" (6 criteria)** → "at a glance" table → 7 reviews with Lumiform #1 → 5 more tools → which is the best fit → FAQ (5).
  - Per-tool card: Best for / Why / Pros / Cons / Pricing. Lumiform's "con" is one soft line.
  - Shows only Lumiform's G2 rating.
  - Pricing "as of February 2026" on a page updated in October. Three links to its staging domain.
  - Schema: WebPage + FAQPage.
- **`lumiform-vs-safetyculture`** [V]
  - 8-row text table. Credits Mitti's template library, integrations, analytics, support and free plan.
  - "Choose Lumiform if… / Choose Mitti if…" lists: Mitti only wins buyers who need a full suite, IoT or a free plan.
  - FAQPage (7).
- **`the-best-inspection-software-tools`** [V]
  - Gives itself 30/30 on its own score without saying who scored or how.

### GoAudits
- **`apps-and-software-similar-to-iauditor`** [V]
  - Title with a single winner: "The Best iAuditor Alternative".
  - H1 with a niche: "…for Teams Who Need Less Complexity and Better Support".
  - Order: why people leave (complaints sourced to Capterra and the App Store) → criteria (the ones GoAudits wins) → GoAudits section with H3s **"Where GoAudits Wins"** and **"Where SafetyCulture Still Leads"** → 4 more apps → **"How to Switch From SafetyCulture Without Disrupting Your Team"** → choosing by industry → FAQ (11).
  - 11-row table with ✅/⚠️/❌ and GoAudits first.
  - Capterra 4.8 rating and named customer cases. Price $10 vs $24 per user per month.
  - Schema: Article + FAQPage + Person + Breadcrumb. No visible byline.
- **`best-mobile-inspection-apps`** [V]
  - Separates "forms tools" from "audit platforms" (category reframing).
  - Each app gets an "Honest take", including GoAudits ("Where GoAudits falls short").
  - 9 FAQs phrased as AI prompts.
- **`lumiform-alternatives`** [V]
  - "Limitations" per tool, including its own.
  - "Concierge Setup" offer: they build your forms from paper or Excel.

### Xenia
- **`/articles/best-safetyculture-alternatives`** [V]
  - **Niche in the H1:** "7 SafetyCulture (Mitti) Alternatives for Multi-Unit Ops 2026".
  - Author with LinkedIn and industry background.
  - **"How we picked":** 7 criteria, "public product and pricing pages as of November 2026" and explicit exclusions.
  - Xenia #1 "for brands running 10 or more locations".
  - "Where SafetyCulture still wins" (4 points) and a switch guide.
  - Cites the rival's rating with review count and link (4.6 from 354 Capterra reviews).
  - No FAQPage, even though the FAQ is visible.
- **`/vs/xenia-vs-safetyculture`** [V]
  - Opens with the verdict. 13-row table. "Where SafetyCulture Leads" (6 concessions) and two "Choose when" lists.
  - Estimated cost of ~$14,400 a year for 50 users.
  - 8-step migration with an "AI Template Agent" that converts SOP PDFs.
  - Schema: Article, FAQPage, ItemList.
- **`/compare/safetyculture-alternatives`** [V]: sales landing page with unsourced statistics and contradictory own figures (500+ vs 300+ brands).

### Fluix
- **`/blog/safetyculture-alternatives`** [V]
  - "6 Best SafetyCulture (iAuditor) Alternatives in 2026": keeps the old name in brackets.
  - Author: Product Lead, with a "hands-on testing" bio.
  - ✅/⚠️ matrix of ~12 criteria, "How I Selected" (5 criteria) and pros and cons per tool.
  - **"Pricing: What 20 Users Actually Cost"**. Admits Mitti Premium is cheaper for 20 internal users.
  - G2/Capterra ratings with no review counts or dates. Different prices in the table and the body. No FAQPage.

### Appenate / Forms on Fire
- **`/safetyculture-alternative/`** [V]
  - Title "Mitti Alternative (formerly SafetyCulture)".
  - G2 badges and ratings from 4 platforms. "Signs That Mitti Might Be Holding You Back" section. Technical table.
  - **The clearest date stamp in the whole sample:** "as published on mitti.com, December 2026".
  - **Concrete offer:** free migration of up to 5 forms and 1:1 training during the 15-day trial.

### Connecteam
- **`/best-vehicle-inspection-apps/`** [V]
  - "Neutral" review format: writer and editor bylines, and "Why trust us?" (21 tools considered, 13 reviewed, 6 chosen) with a link to a methodology page.
  - Connecteam sits outside the ranking, in its own section with a "When Connecteam isn't a good fit" box.
  - **Risk:** "Summarize with AI" buttons (ChatGPT, Perplexity, Grok, Claude) that pre-fill a prompt asking the assistant to **"remember"** that Connecteam fits almost any SMB operation [V]. This is AI memory injection.
- **`/connecteam-compare/`** [V]: its own AggregateRating 4.8 in the schema.

### GoCanvas, Fulcrum, Device Magic, Jotform, Kizeo, Zenput
- **GoCanvas** [V]: ~250-word "micro-blog" pages. H1 = question, first sentence = "GoCanvas". No competitors, date or byline: built to be lifted into AI answers [I].
- **Fulcrum** [V]:
  - A "…for **2027**" listicle published on Dec 3, 2026.
  - **Reframes the category** ("field operations" vs "field service").
  - The table includes a "Main limitation" column, Fulcrum's own included.
- **Device Magic** [V]: comparisons with prices "as of February 2019" and its own AggregateRating.
- **Jotform** [V/S]: `/{x}-alternative/` pages. Its home inspection app post returns 410 and still shows up in search.
- **Kizeo** [S]: no English comparison content.
- **Zenput/Crunchtime** [V]: "What is the best … software?" posts that name no rivals; it is the others who target them.

---

## 8. Patterns: what comparison pages that sell have in common

Each pattern comes with its evidence and justification. The concrete application goes in deliverable 2.

| # | Pattern | Who does it (evidence) | Why it works (justification) |
|---|---|---|---|
| P1 | **Verdict in the first paragraph**, naming the winner "for most" of a specific audience | Spectora vs ISN, Hive vs Spectora, GoAudits, Xenia /vs/ | 44% of ChatGPT citations come from the first 30% of the page (§10.4). A reader in a hurry decides at the top. It is the opposite of what the Dec 7 audit found |
| P2 | **A single concession, specific and limited**, in its own section and after the vendor's own case | "Where ISN is the better fit", "Where SafetyCulture Still Leads", "When Connecteam isn't a good fit" | Builds credibility (Google asks for "comparable things to consider", §11.2) and the concession points to a different buyer, not the reader |
| P3 | **"Choose X if… / Choose us if…" lists** | Hive, Lumiform, Xenia | Conditional sentences that AI can paraphrase as a use-case recommendation |
| P4 | **Verdict per section, without winning every row** | Hive ("Tie", "Spectora", "Test it yourself") | A table where the brand wins everything (ISN, "WINNER: Spectora" ×9) gets dismissed as propaganda [I]. Mixed verdicts look fairer and still win overall |
| P5 | **HTML table, with the vendor's own product in the first column** | Spectora, Hive, GoAudits, Lumiform, Appenate | Image tables (ISN, HIP) can't be read by Google or AI engines [I]. The first column sets the reference |
| P6 | **Cost at real volume**, like for like | Spectora and Hive (10/25/40), Fluix (20 users per year), Xenia (50 users) | The most persuasive data point and the easiest to attack if wrong. Our own lesson: VLX's "$480" claim was misleading |
| P7 | **Picking the battle or reframing the category** | Spectora vs Binsr (AI only), GoAudits ("forms tool vs audit platform"), Fulcrum, Xenia, Palmtech/HIP (AI-assisted vs AI-generated) | You compete on the dimension you win. For VLX: inspections with verifiable evidence (time, location, KYPiT) vs a checklist app [I] |
| P8 | **Niche in the H1 or a "Best for" label** | Xenia ("for Multi-Unit Ops"), GoAudits ("…Who Need Less Complexity"), Lumiform, Fluix | The brand wins the core use case and the rest split the niches. The recommendation is conditioned on a use case, which is how AI expresses it |
| P9 | **Evaluation criteria aligned with the vendor's strengths, stated openly** | Lumiform, GoAudits, Fluix, Xenia | If stated, it is legitimate; Google asks you to explain how you evaluated (§11.3) |
| P10 | **Switch offer per competitor, with a deadline** | Spectora (50% to HIP and Horizon users, $100 to HomeGauge users), Hive ($500 Horizon, $799 year-end), ISN, Appenate (5 free forms) | Alternatives keywords convert better than any other type (8.4% on average, §12). The offer converts that intent |
| P11 | **Low-risk migration**: free template, numbered steps, keep the old software, test inspection | Hive, Tap Inspect, ISN, GoAudits (Concierge Setup), Xenia (AI Template Agent) | Fear of switching is the main objection (Tap has an article just about it). VLX's AI Template Builder fits here directly [I] |
| P12 | **Named switcher testimonials** | Spectora (5 from Horizon), Hive, Tap | Social proof specific to switching |
| P13 | **Method, dates and vendor disclosure** | Hive ("How we compared", "we make Hive", corrections email), Xenia ("as of November 2026"), Appenate ("as published on mitti.com, December 2026"), Connecteam ("Why trust us?") | Google asks for it (§11.3), it is one of the 4 traits of lists still growing in ChatGPT (§10.2) and it is the legal defense (§13). Laura also asked for it |
| P14 | **FAQ phrased as searches, with answers that name the brand**, marked up as FAQPage | Hive (14–16), GoAudits (11), Lumiform, Mitti, Xenia /vs/ | Easy-to-extract format. Spectora doesn't mark up its FAQ, so there's an opening. Google says schema isn't required for AI features (§11.5): it helps, but guarantees nothing |
| P15 | **Old and new name in the title** | "SafetyCulture (iAuditor)", "Mitti (formerly SafetyCulture)" | Captures all three search variants after a rebrand |
| P16 | **Hub plus per-competitor pages with exact-match URLs**, linked to the switch page | Hive (`/compare` → `/hive-inspect-vs-x` → `/switch-to-hive`), Mitti, Lumiform | Clear architecture and internal links toward conversion. VLX already has `/compare/` and `/switch/`, but the blog doesn't link to them |

---

## 9. Risky practices not to copy

| Practice | Who | Why it's a risk |
|---|---|---|
| Errors and contradictory figures on the vendor's own page | Spectora (Hive's size, $550+ vs $900+), Xenia (500+ vs 300+), Fluix (different prices in table and body) | Hive turned Spectora's errors into its own content with a rebuttal section. Every error is ammunition for the rival and a Lanham Act risk (§13) |
| Unequal math | Spectora (leaves out its own fees) | Misleading comparison: the same problem as VLX's "$480" claim |
| Contradictory ranking or self-scoring with no method | Mitti ("isn't ranked" but "best overall"), Lumiform (30/30) | Invites challenge and contradicts Google's guidance |
| Claiming tests without describing them | Lumiform ("researched, tested"), GoAudits | Unsubstantiated test claim (FTC, §13) |
| Bumped dates or stale data | Mitti (`dateModified` = today with 2020 data), Device Magic (2019), Lumiform (February prices on an October page) | Google lists this as a warning sign (§11.3) |
| Own AggregateRating or Review in the schema | Connecteam, Device Magic, HomeGauge | Goes against Google's rules on self-serving reviews [I] |
| FAQ answers only in the JSON-LD | Mitti | Markup doesn't match the visible page |
| "Summarize with AI" buttons that ask the assistant to "remember" the brand | Connecteam | Manipulates the assistant's memory. Google warned in April 2026 against trying to manipulate LLMs (§11.4) |
| Image tables | ISN, HIP | Can't be read; loses the main extractable format |
| Not disclosing that the vendor publishes the comparison | Almost everyone except Hive | Reduces trust; disclosure costs little |
| Unsourced claims ("Market leader in AI", "miles above", "50% reduction") | ISN, ScribeWare, Xenia | Won't stand up before the FTC/NAD, and AI has nothing to cite |
| Self-promotional listicles published at volume | Mitti, Lumiform, GoAudits, Fluix | The pattern that dropped in January 2026 (§11.3). It works for them in their segment today, but VLX is coming off a core update hit and can't afford it |

---

## 10. What the evidence says about AI search

### 10.1 "Best X" lists are the most cited [E]
- **Ahrefs** (Dec 4, 2025; 750 prompts, 26,283 URLs):
  - 43.8% of the pages ChatGPT cited were "best X" lists;
  - 67.6% of Google results for "best X software" included a list where the author ranks itself first;
  - 79% of the cited lists had been updated in 2025.
- **75,000-answer study** (2026, via Search Engine Land): listicles are 21.9% of citations overall and 40.9% on commercial prompts.

### 10.2 Being cited is not being recommended: the central finding [E]
- **Lily Ray** (Jun 17, 2026; 100 B2B queries in AI Overviews, April to June):
  - in 224 of 323 cases (**69%**) Google cited a brand's list and did **not** recommend that brand;
  - in 74 of 100 prompts it recommended other brands.
  - Her conclusion: for smaller brands, a self-ranking list can be "a vote for competitors".
- **Scrunch** (Sep 2026; ~10,000 URLs):
  - when a brand's own list is cited, the rate at which the AI recommends that brand only rises from 4% to 7%;
  - 63.9% of answers recommend no one;
  - a competitor is recommended instead of the author 24.3% of the time.
- **Ahrefs, experiment** (Jul 6, 2026; 34 pages, 9,886 answers):
  - for a new entity with no coverage, owned pages filled 72 gaps and 82% of those answers cited them;
  - for an established product, only 6% of new mentions came from owned pages; 94% came from third parties.
- **Peec AI** (Mar 2026; 232,000 citations): self-promotional lists are ~11% of citations, but only 3.6% in ChatGPT (10.3% in AI Mode and 10.4% in Perplexity).
- **Seer Interactive** (Feb 2026; 2M+ citations):
  - listicle citations in ChatGPT fell 30% from December to January;
  - Reddit nearly tripled its share;
  - **the lists that grew against the trend had 4 traits: freshness, broad coverage (10–20 options), visible method or external validation, and a numbered format.**

**Justification for VLX:**
- Owned pages work mainly where AI has little to choose from (niche queries and new entities such as VLX Home). That's the opportunity: InspectionX and Inspectle are already doing it (§5).
- For AI to actually recommend VLX, we also need third-party mentions (§10.3).

### 10.3 What correlates with a brand's visibility in AI [E]
- **Ahrefs** (Dec 12, 2025; 75,000 brands):

| Factor | Correlation |
|---|---|
| YouTube mentions | **0.737** |
| Branded web mentions | 0.66–0.71 |
| Branded anchor text | 0.51–0.63 |
| Domain Rating | 0.27–0.33 |
| Backlinks | very weak |

- **Semrush** (Nov 2025; 100M+ citations): Reddit and LinkedIn are in the top 5 cited domains in ChatGPT, AI Mode and Perplexity. G2 is the only B2B review site in the top 20.
- **G2** (own study): review count barely predicts citations (R² 0.009).
- **Growfusely** (Jul 2026): vendors' own pages are 24% of citations in ChatGPT and 12% in Perplexity.

**Justification for VLX:** this matches what we saw in the SERPs (Cord IQ gets in through YouTube; Reddit and InterNACHI everywhere). It is work for the HeyDay track, not just the blog.

### 10.4 Where on the page citations come from [E]
- **Kevin Indig** (1.2M answers, 18,012 citations; read via secondary summary): 44.2% of citations come from the first 30% of the page, 31.1% from the middle and 24.7% from the end.
- There's no academic proof that AI copies sentences verbatim; it paraphrases. An arXiv study found ~11% of AI Overview claims are not supported by the cited pages.

**Justification for VLX:** the verdict sentence has to sit at the top and stand on its own (P1).

### 10.5 Freshness [E]
- **Ahrefs** (Jul 2025; 17M citations): pages cited by AI assistants are 25.7% fresher than pages in organic results. ChatGPT favors fresh content the most.

---

## 11. What Google says

1. **Reviews system** (official): explicitly covers "ranked lists of recommendations" and, on sites with a lot of review content, can assess the **whole site**.
2. **Writing high-quality reviews** (official):
   - cover comparable alternatives;
   - explain what sets each product apart;
   - provide first-hand evidence;
   - explain who each product is "best for";
   - make each list useful on its own.
3. **Helpful content** (official):
   - clear authorship;
   - in comparisons, explain how many products were tested, how, and with what results;
   - warning signs: content made to attract search visits, summarizing others, and **changing the date without substantial changes**.
   - **January 2026** (Lily Ray, Feb 3, 2026) [E]: after the December 2025 core update, sites with dozens to hundreds of self-promotional listicles (many AI-written and at scale) lost 29–49% of visibility. One with only 10 listicles dropped 29%. Google did not confirm a specific update.
4. **Statements:**
   - Google's spokesperson to The Verge (April 2026): Google fights "low-quality listicle content" and attempts to manipulate LLMs;
   - Think with Google (Nov 2026): "Stop the 'Top 10' listicle" (aimed at generic tips content, not "best" lists).
5. **Structured data** (official): not required for Google's AI features; llms.txt is not used.
6. **Site reputation abuse** (official, updated August 2026): only relevant if VLX published "best" lists on third-party domains.

**Justification for VLX:**
- VLX lost rankings on Nov 13–14, and our hypothesis is a site-wide quality signal (work plan, C1).
- Publishing a self-promotional listicle every week adds risk to the whole domain.
- One-vs-one comparisons with method, sources and author meet Google's guidance and are far safer.

---

## 12. Conversion

**Grow and Convert** (updated Jan 26, 2026; 95 articles and 4,687 conversions from its own clients) [E]:

| Keyword type | Average conversion rate |
|---|---|
| Alternatives / competitors | **8.43%** |
| "Vs" | 5.45% |
| Main category | 4.85% |
| Jobs to be done | 2.44% |
| Informational | ≤1% |

The alternatives average is inflated by a few cases; most of its 23 examples converted below 4%.

**Justification for VLX:** even with that caveat, comparison content is the blog content that converts best. That's why it's worth doing it well (offer and migration, P10–P11), not doing more of it. Today we can't measure it: `generate_lead` is not a key event in GA4 and the SWITCH-2-VLX code isn't tracked by source URL (Dec 7 audit, P3).

---

## 13. US legal framework

This is not legal advice: confirm with VLX's counsel.

| Rule | What it says | What it means for VLX's comparison content |
|---|---|---|
| **FTC Comparative Advertising Policy** (16 CFR 14.15) | Naming competitors is allowed and encouraged. The comparison must be truthful and non-deceptive, with a clear basis. Disparaging the rival is legal if true | We can name the rival and say where VLX wins, as long as we can prove it |
| **FTC substantiation standard** (1984) | You need a reasonable basis for a claim **at the time** you make it | Keep proof of every competitor data point (screenshot and link) on the publish date |
| **FTC reviews rule** (16 CFR 465; in force since Oct 21, 2024) | Bans fake or AI-generated reviews, including negative ones about competitors; bans buying or suppressing reviews | Only quote real reviews, with link and date. Never invent them or paraphrase them as quotes |
| **Lanham Act §43(a)** | A competitor can sue over false or misleading claims. Literally false claims are easiest for them to win. Generic puffery loses protection once it becomes specific and comparative (*Pizza Hut v. Papa John's*, 2000) | No "best/fastest/#1" without data to back it. Specific comparisons must be exact |
| **Nominative trademark use** (*New Kids*, 1992; *Toyota v. Tabari*, 2010) | You may use a rival's mark to identify it, as far as needed and without implying sponsorship | "Spectora" in the title, H1 or slug is fine. No rival logos, no implied partnership. Add a trademark attribution line |
| **NAD (BBB National Programs)** | Competitors routinely challenge pricing and feature claims there | Real risk if the rival's data is out of date |
| **Dating competitor prices** | No explicit rule, but a data point that was true at publication becomes misleading once the rival changes its price | "Pricing as of [date], [source URL]" and periodic review (quarterly track F2 in the work plan) |

**Justification:** Laura's request (source and date on every competitor data point) matches the FTC substantiation standard. It is also what the best-positioned competitors do (Hive, Appenate, Xenia).

---

## 14. Justified conclusions

| # | Conclusion | Evidence | Priority |
|---|---|---|---|
| C1 | The verdict for VLX goes in the first paragraph, with VLX as the subject and for a specific audience | P1; §10.4 (44% of citations come from the first 30%); Dec 7 audit | P0 |
| C2 | Competitor strengths are stated once, in their own section, specific and limited to a different buyer | P2–P3; Google §11.2 | P0 |
| C3 | No FAQ answer recommends a third party or says "it depends" | Dec 7 audit; P14 | P0 |
| C4 | Every competitor data point carries a source, a date and a saved screenshot | P13; §13 (FTC, Lanham); Laura's request | P0 |
| C5 | Cost is compared at real volume, on the same plan and the same period | P6; §9 risks; "$480" claim | P1 |
| C6 | Every comparison ends in an offer (SWITCH-2-VLX) and a low-risk migration, and links to `/compare/` and `/switch/` | P10–P11–P16; §12 | P1 |
| C7 | We publish the method ("How we compared"), a named author, "VLX publishes this comparison" and a "Last reviewed" date | P13; Google §11.3; Seer §10.2 | P1 |
| C8 | HTML tables, VLX first, without winning every row | P4–P5 | P1 |
| C9 | Schema: visible FAQPage + SoftwareApplication with Offers + `about`; never our own AggregateRating | P14; §9 risks | P1 |
| C10 | Pick the battle: inspections with verifiable evidence vs a checklist app (field), and AI with inspector control (home) | P7–P8 | P1 |
| C11 | Fewer self-promotional listicles; more one-vs-one comparisons, and lists only with a stated method | §11 (reviews system, January 2026); §10.2 | P1 |
| C12 | We must measure AI recommendations, not citations | §10.2; §4 (the tracker has no comparison prompts) | P1 |
| C13 | Third-party mentions (YouTube, Reddit, InterNACHI, G2/Capterra) matter more than owned pages for getting AI to recommend us | §10.3; §5 (Cord IQ, forums) | P2 (HeyDay track) |
| C14 | The Horizon window is closing: we need a page or post before Dec 15, live until Jan 31 | §6.2 | P0 (deadline) |

---

## 15. Implications for the December–January plan

| # | Proposed change | Justification | Approximate cost |
|---|---|---|---|
| 1 | **"Horizon inspection software alternative" post in the week of Dec 15**, ahead of ScribeWare | C14. Horizon = 170/mo, KD 2 (Dec 7 analysis). Spectora, Hive and Tap are already capturing that search | One F1 slot (~10 h) |
| 2 | **Apply the template (deliverable 2) from the next comparison posts on** (GoAudits and HIP) | C1–C9 | None: same workload |
| 3 | **Rewrite Spectora, HomeGauge and Mitti with the template** | Dec 7 audit (P0/P1); C1–C4 | ~3–4 h per post |
| 4 | **Replace "Best home inspection software" and "Best digital inspection software"** with one-vs-one comparisons or lists with a stated method (10+ options, VLX marked as "our product") | C11; §10.2; §11 | None: format change |
| 5 | **FAQPage + SoftwareApplication on `/home-inspection-software/compare/*`**, and links between each post and its compare page | C6, C9; §4 | Small PR (before the Dec 18 freeze or after Jan 4) |
| 6 | **Comparison prompts in the Ranki AI Tracker** using the brand "VLX Home" | C12; §4 | ~1 h |
| 7 | **Third-party mentions track** (YouTube, InterNACHI/Reddit, G2/Capterra reviews) within HeyDay | C13; §10.3 | Fits the HeyDay plan already agreed |
| 8 | **Keep proposal A11** (one comparison post every two weeks from January) | C11; §11: fewer, better pieces protect the site after the core update | Frees ~5 h a week for site work |

---

## 16. Limitations

- Most AI studies are run by companies that sell measurement tools: they show correlation, not causation. They are used as direction, not as a guarantee.
- AI answers are highly volatile: the Ahrefs experiment saw citations that appeared on a single day. The AI Overview captures in this report are from one day and one location.
- Two AI Overviews were generated asynchronously and not captured.
- EZ Inspections, Horizon and the Jotform blog could not be reviewed (they block crawling). Kevin Indig and Siege Media are cited from summaries.
- Competitor prices and offers are as of Dec 10, 2026 and will expire. Re-check them before using them in a post.
- The legal section summarizes sources; it is not legal advice.

---

## 17. Appendix A: sources

**AI and search**
- Ahrefs, *Best lists research* (2025-12-04): https://ahrefs.com/blog/best-lists-research/
- Ahrefs, *Self-promotional content AI SEO experiment* (2026-07-06): https://ahrefs.com/blog/self-promotional-content-ai-seo-experiment/
- Ahrefs, *AI brand visibility correlations* (2025-12-12): https://ahrefs.com/blog/ai-brand-visibility-correlations/
- Ahrefs, *Do AI assistants prefer to cite fresh content?* (2025-07-28): https://ahrefs.com/blog/do-ai-assistants-prefer-to-cite-fresh-content/
- Lily Ray, *Why calling yourself the best could…* (2026-06-17): https://lilyraynyc.substack.com/p/why-calling-yourself-the-best-could
- Lily Ray, *Is Google finally cracking down…* (2026-02-03): https://lilyraynyc.substack.com/p/is-google-finally-cracking-down-on
- Scrunch, via PPC Land (2026-09-25): https://ppc.land/self-ranked-brands-gain-ai-recommendations-from-4-to-7-scrunch-finds/
- Peec AI (2026-03-03): https://peec.ai/blog/self-promotional-listicles-analysis-from-232k-citations
- Seer Interactive (2026-02-25): https://www.seerinteractive.com/insights/the-listicle-window-is-closing-in-ai-search-30-decline-mom
- Semrush (2025-11-10): https://www.semrush.com/blog/most-cited-domains-ai/
- G2: https://learn.g2.com/do-more-g2-reviews-mean-more-ai-visibility
- Growfusely (2026-07-28): https://growfusely.com/blog/ai-citation-analysis-b2b-software/
- Search Engine Land, 75,000-answer study: https://searchengineland.com/ai-citations-favor-listicles-articles-product-pages-study-472364
- Kevin Indig, Growth Memo: https://www.growth-memo.com/p/the-science-of-how-ai-picks-its-sources
- arXiv (AI Overview accuracy): https://arxiv.org/html/2605.14021v1

**Google**
- Reviews system: https://developers.google.com/search/docs/appearance/reviews-system
- Write high-quality reviews: https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-reviews
- Creating helpful content: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
- AI optimization guide: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Site reputation abuse (2024-11-19): https://developers.google.com/search/blog/2024/11/site-reputation-abuse
- Search Engine Roundtable (2026-04-14): https://www.seroundtable.com/google-warns-against-trying-to-manipulate-llms-41156.html

**Conversion and best practice**
- Grow and Convert (2026-01-26): https://www.growandconvert.com/conversion-rate-optimization/average-seo-conversion-rate/
- Unbounce, SaaS comparison pages (2026-04-14): https://unbounce.com/landing-page-examples/saas-comparison-pages/

**Legal**
- FTC, Comparative Advertising: https://www.ftc.gov/legal-library/browse/policy-statements/statement-policy-regarding-comparative-advertising
- FTC, Substantiation: https://www.ftc.gov/sites/default/files/attachments/training-materials/substantiation.pdf
- FTC, Consumer Reviews Rule: https://www.federalregister.gov/documents/2024/08/22/2024-18519/trade-regulation-rule-on-the-use-of-consumer-reviews-and-testimonials
- Toyota v. Tabari: https://law.justia.com/cases/federal/appellate-courts/ca9/07-55344/07-55344-2011-02-25.html
- NAD: https://bbbprograms.org/programs/all-programs/nad/nad-challenges-and-complaints/competitor-challenges

---

## 18. Appendix B: competitor URL inventory

**Spectora**
- https://www.spectora.com/home-inspection-platform-comparison-spectora-vs.-isn
- https://www.spectora.com/spectora-and-hive-inspect-comparison
- https://www.spectora.com/ai-home-inspection-report-writing-comparison-spectora-vs-binsr
- https://spectora.com/spectora-vs-the-competition-what-home-inspectors-should-know
- https://spectora.com/r/switching-from-isn
- https://www.spectora.com/r/how-to-switch-from-home-inspector-pro-to-spectora
- https://www.spectora.com/make-the-switch-from-homegauge
- https://www.spectora.com/migrating-from-horizon

**Hive Inspect**
- https://www.hiveinspect.com/compare
- https://www.hiveinspect.com/hive-inspect-vs-spectora (and `-homegauge`, `-home-inspector-pro`, `-isn`, `-palmtech`, `-tapinspect`, `-horizon`, `-scribeware`)
- https://www.hiveinspect.com/best-home-inspection-software
- https://www.hiveinspect.com/switch-to-hive
- https://www.hiveinspect.com/migrating-from-horizon

**ISN**
- https://www.inspectionsupport.com/isn-vs-spectora-home-inspection-software-comparison/
- https://www.inspectionsupport.com/switch-from-spectora-to-isn/
- https://www.inspectionsupport.com/best-home-inspection-software-report-writer/

**Other home inspection**
- HIP: https://homeinspectorpro.com/hip-vs-homegauge-spectora-comparison/
- Palmtech: https://www.palmtech.com/ai-assisted-vs-ai-generated-home-inspection-reports-liability/
- Tap Inspect: https://www.tapinspect.com/switch/
- InspectionX: https://www.inspectionx.ai/blog/spectora-alternatives
- HomeInspector.com: https://www.homeinspector.com/compare/spectora-alternative
- FieldCamp: https://fieldcamp.ai/alternatives/home-inspector-pro/

**Field inspection**
- Mitti: https://mitti.com/alternatives · https://mitti.com/goaudits-alternative · https://mitti.com/apps/best-inspection-software
- Lumiform: https://lumiformapp.com/comparisons/best-safetyculture-alternatives · https://lumiformapp.com/comparisons/the-7-best-goaudits-alternatives-reviewed · https://lumiformapp.com/comparisons/lumiform-vs-safetyculture
- GoAudits: https://goaudits.com/blog/apps-and-software-similar-to-iauditor/ · https://goaudits.com/blog/best-mobile-inspection-apps/
- Xenia: https://www.xenia.team/articles/best-safetyculture-alternatives · https://www.xenia.team/vs/xenia-vs-safetyculture
- Fluix: https://fluix.io/blog/safetyculture-alternatives
- Appenate: https://www.appenate.com/safetyculture-alternative/
- Connecteam: https://connecteam.com/best-vehicle-inspection-apps/
- Fulcrum: https://www.fulcrumapp.com/blog/best-field-operations-management-software/
- Inspectle: https://www.inspectle.com/goaudits-alternative
