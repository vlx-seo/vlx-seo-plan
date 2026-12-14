# vlx.ai cookie consent: plan for the US and the rest of the world

December 14, 2026

**Scope.** This plan covers behavior, legal requirements and who does what. It has **no visual proposals**: the design and the component of the banner and the preference center belong to Hans (PR #205, merged into `dev` on December 14). Where a requirement below affects the banner, it says *what* the banner must do, never how it should look.

**No lawyer: Termly is our legal tool.** VLX has no lawyer for this. The legal texts come from Termly, generated from the answers VLX gives in its questionnaire, so **the legal decisions in this plan are VLX's**, made through those answers (open decisions in Part 4). The legal points below summarize the rules as we understand them, to make those decisions. Termly isn't a law firm and its policies aren't legal advice: if a decision is unclear, Termly's help center and support are the first place to ask.

## Goal

| Visitors | Model | In practice |
|---|---|---|
| **United States** | Opt-out | Analytics and marketing load by default. The visitor can opt out of the "sale or sharing" of their data at any time. |
| **Rest of the world, or country unknown** | Opt-in (today's model) | Nothing optional loads before the visitor accepts. |

**Why:** today, every visitor who ignores or declines the banner is invisible to Google Ads, Meta, OpenAI Ads, GA4 and PostHog. US law doesn't require prior consent for this. It requires a clear notice and an easy way to opt out.

## Owners

| Who | What |
|---|---|
| **Hans** | Banner and preference center (design and component); Termly, together with David |
| **SEO (us)** | Consent logic by region, legal requirements, policy texts, GA4, measurement, documentation |
| **Christophe** | Server side: the visitor's country |
| **Miky** | Meta and Google Ads tags in GTM |
| **Hans and David** | Termly: questionnaire answers, publishing, settings |
| **VLX decision maker (Joseph)** | Takes the open decisions in Part 4 |
| **Joseph** | Owner of the idea; confirms the category split |

## Key dates

| Date | What |
|---|---|
| December 16 | Open decisions taken (Part 4) and Termly answers updated |
| December 18 | Last day to merge into `dev` |
| December 21 to January 4 | Code freeze |
| After January 4 | Fallback if legal or the server side isn't ready |

## Where we are (December 14)

**Hans's PR #205, on `dev` (not yet in production):**
- **Banner:** Accept, Decline and Preferences, with links to the Privacy Policy and the Cookie Policy.
- **Preference center** (a modal window) with three categories, plus Reject all, Save choices and Accept all:
  - *Strictly necessary*: always on.
  - *Analytics*: GA4 and PostHog. Starts off.
  - *Marketing*: Google Ads, Meta, OpenAI and the saved campaign tags. Starts off.
- **New page `/cookie-policy/`:** shows the Termly Cookie Policy (before, this URL redirected to the home page).
- **Footer:** two new links, "Cookie Policy" and "Cookie Preferences" (the second reopens the preference center).
- **`src/lib/consent.ts`:** stores the choice per category. It is still opt-in for everyone: no region, no GPC, no "Do Not Sell or Share".

**Termly (read-only audit, December 14):**
- **"Sell/share" contradiction.** The Privacy Policy says VLX has not sold or shared personal information. Termly's own settings say it does ("Do you sell personal information to third parties?" = Yes), and the policy itself mentions targeted advertising.
- **Missing tools.** The Privacy Policy is missing 11 of the 15 tools the site uses.
- **Cookie Policy almost empty.** It lists only 6 Zoho cookies, all "Unclassified". The scan covered a single page.
- **Termly's own banner is enabled** in all 7 regions but isn't installed on the site ("Not checked"). It is configured as opt-in everywhere, with "Do not sell or share" and "Respect GPC" off.
- **Old errors:**
  - the duplicated "doing business as VLX";
  - the Stripe link to India;
  - `support@visualogyx.com` and `visualogyx.com/contact/`;
  - blanks in section 13;
  - "Cookie Notice" mentioned without a link.
- **EULA:** last updated September 11, 2025, with 7 blanks and links to visualogyx.com.

---

# Part 1. General changes

These apply to every visitor, whatever the region.

## 1.1 The close button (X) in the preference center

**What it does today.** The X closes the preference center **without saving anything**. Escape and a click outside the window do the same. If the visitor hadn't chosen yet, the banner stays on screen: closing the panel is not taken as a choice. Accepting, rejecting or saving are the only ways to record a choice.

**Is it needed?**

| | Keep the X | Remove the X |
|---|---|---|
| Accessibility | A modal window needs a visible way to close it, plus Escape (WCAG 2.1, keyboard and dialog patterns) | Keyboard and screen reader users depend on Escape alone, which many don't know about |
| User experience | The visitor can go back to the banner without deciding | The visitor is forced to pick "Reject all", "Save choices" or "Accept all" just to leave the panel |
| GDPR (rest of the world) | No issue, **as long as closing never counts as consent** (true today) | A panel you can only leave by choosing can be read as pressure to accept |
| US (CCPA) | No issue | No benefit |

**Legal risk.**
- An X becomes a legal problem in two cases:
  - **When closing is treated as "Accept".** Under GDPR, consent must be an active, clear choice; closing or ignoring a banner is not consent (EDPB guidelines 05/2020; Court of Justice, *Planet49*).
  - **When the X sits on the main banner and does nothing,** so the visitor can hide the banner without deciding while trackers wait forever. In the EU this is acceptable only if nothing optional loads.
- Some regulators (for example the French CNIL) accept an X on the **main banner** when it means "continue without accepting", that is, a refusal.

**Recommendation: keep the X as it is,** with three rules for Hans's component:
1. The X never saves a choice and never turns anything on.
2. If no choice exists yet, the banner stays visible after the panel closes (true today).
3. Keep its accessible name ("Close cookie preferences", already in place) and the Escape key.

Don't add an X to the **main banner** in the rest of the world unless it records "Reject all". In the US, an X on the notice is fine (see 2.1).

## 1.2 Visitor country, on the server (Christophe)

**Why the server, and not only the browser.** The decision "US or not" has to be made before any tag runs: the Google Consent Mode defaults are set in the `<head>`, before GTM loads.
- The browser can guess the country from its time zone. That works most of the time, but:
  - it is a guess about the device, not about the visitor;
  - some browsers report UTC on purpose (privacy modes, Tor);
  - it isn't the standard method that consent platforms use and regulators expect.
- The standard method, used by consent platforms (Termly, OneTrust, Cookiebot), is **the country of the visitor's IP address**. The site can't get it alone: it needs the infrastructure in front of the app.

**What is asked of Christophe** (details in `TICKET-VLX-visitor-country-for-cookie-consent-2026-12-11-EN.md`):
1. Add a request header with the visitor's country, `x-vlx-country: US`.
2. Three options:

| Option | How | Pros | What it entails |
|---|---|---|---|
| **A. AWS WAF on the ALB (recommended)** | A geo-match rule that adds the header | No new service in front of the site, no change to caching, minutes to set up | Small monthly cost (AWS list prices: about $5 per web ACL, $1 per rule and $0.60 per million requests; to confirm); if the ALB already has a WAF, it's one more rule |
| B. CloudFront in front of the pages | `CloudFront-Viewer-Country` header | Also a CDN | Big change: pages are sent with `s-maxage=31536000`, so the cache would have to vary by country or pages would be served with the wrong region |
| C. Country lookup inside the app | GeoLite2 database | No AWS change | The database must be updated monthly; MaxMind license terms; middleware limits in Next.js 15.4 |

3. On our side: `src/middleware.ts` reads the header and stores a cookie, `vlx-geo=US` or `vlx-geo=other`. `consent.ts` and the Consent Mode script read that cookie.

**How to handle it:**
- **The HTML of the page doesn't change by country.** The country travels only in the cookie, and the browser picks the behavior. That way, no cache can serve a US page to someone in Europe.
- **No cookie or no header means opt-in** (the strictest model). A failure on the server side can never turn trackers on by mistake.
- **The cookie is only set if it doesn't exist yet,** so the middleware adds almost no work per request.
- **Production behavior depends only on the server country.** The time zone is kept only as a test override in `dev` (`?consent_region=us|eu`).
- **If it isn't live by December 18,** the US opt-out waits until after January 4, and Hans's opt-in for everyone ships alone.

**Legal points:**
- **An IP address is personal data under GDPR.** Using it to know the country, in order to apply the right privacy law, is a legitimate and expected use. Keep it minimal: the IP isn't stored, only the country. Add a line to the Privacy Policy: "We use your IP address to determine your approximate country, so we can apply the privacy choices that correspond to your region."
- **The `vlx-geo` cookie is strictly necessary** (it's used to comply with the law) and needs no consent. List it in the Cookie Policy under "Strictly necessary".
- **VPNs:** a European visitor using a US VPN would get the US model. This is accepted industry practice, and the visitor can still opt out (decision D5).
- **All US states are treated the same,** which covers California and the other states with privacy laws.

## 1.3 Termly (Hans and David)

Fixes from the audit, in priority order:

| # | Fix | Priority |
|---|---|---|
| T1 | Resolve the "sell/share" contradiction: the questionnaire answer and the policy text must match decision D1 | High |
| T2 | Turn off Termly's own consent banner (enabled in 7 regions, configured as opt-in with no GPC). The site uses Hans's banner; two banners must never load, and Termly's settings shouldn't describe a banner we don't use | High |
| T3 | Add the missing tools to the Privacy Policy: PostHog (including session recordings and heatmaps), Google Ads, Meta Pixel, OpenAI Ads pixel, Zoho SalesIQ, Calendly, YouTube, Cloudflare Turnstile, Ahrefs Web Analytics, Amazon SES, Slack | High |
| T4 | Complete the Cookie Policy: scan the whole site (depth 0 and 0 sitemap URLs today), classify the 6 Zoho cookies, and add the cookies the scanner can't see because they only appear after "Accept" (GA4, PostHog, Google Ads, Meta, OpenAI), plus `vlx-cookie-consent` and `vlx-geo` | High |
| T5 | Fill in or remove the blanks in section 13 ("Click redirects", "Social media plugins") | High |
| T6 | Update the EULA: September 2025, 7 blanks, visualogyx.com links | High |
| T7 | Change the legal name in Business Information to "Visualogyx, Inc." so "doing business as VLX" isn't duplicated (Privacy Policy and Terms) | Medium |
| T8 | Fix the Stripe link (`stripe.com/privacy`), `support@visualogyx.com` → `support@vlx.ai`, and `visualogyx.com/contact/` → `vlx.ai/about-us/contact/` | Medium |
| T9 | Link "Cookie Notice" to `/cookie-policy/` (or rename it to "Cookie Policy"), and link the Cookie Policy to the Privacy Policy | Medium |
| T10 | Remove the 32 literal "**" in the "Additional Terms" block of the Terms of Service | Medium |
| T11 | Confirm the retention period (now 120 months, 10 years) and where the Disclaimer is used | Low |
| T12 | Turn on automatic scans (every 3 months is saved but off) | Low |

**Publishing order:** the Privacy Policy and Cookie Policy texts for the US model (sections 2.1 and 1.4) are published on the same day as the release, not before.

## 1.4 Policy text that both models need

Proposed in the December 9 Google Doc, adjusted to Hans's names:
- Section 5 of the Privacy Policy: how the banner works, by region; "Cookie Preferences" (Hans's name) in place of "Cookie settings".
- The IP-country line from 1.2.
- Section 12: "We honor Global Privacy Control (GPC)".
- Section 13: replace "have not sold or shared" with the disclosure of what is shared and with whom (if decision D1 is "yes").

## 1.5 Tags and measurement

- **GA4 (us):** confirm it requires `analytics_storage`.
- **Meta, Google Ads and the Calendly conversions (request to Miky):**
  - they must require `ad_storage`, and also `ad_user_data` for enhanced conversions;
  - Meta's automatic advanced matching must be off;
  - after an opt-out, use Google's Restricted Data Processing and Meta's Limited Data Use.
- **PostHog session recordings:** only with an explicit opt-in, in every region, US included. Recordings are the most invasive tool on the site.
- **Before "Accept" in the rest of the world:** decide whether Zoho, YouTube and the saved campaign tags load. YouTube should move to youtube-nocookie.com either way.

---

# Part 2. Banner specifications by region

Both regions use **the same component by Hans**. What changes is the default state, some texts and what is turned on. Requirements only, no design.

## 2.1 United States (opt-out)

**What loads.** Analytics and Marketing are on from the first page view, unless:
- the visitor already opted out; or
- the browser sends a **Global Privacy Control (GPC)** signal, which turns Marketing off automatically.

PostHog session recordings stay off until the visitor turns them on.

**The notice (banner) must contain:**
1. **Notice at collection:** a short text saying that the site uses cookies and similar technologies for analytics and advertising, and that this may count as "selling" or "sharing" under US state laws.
2. A link to the **Privacy Policy** (the "notice at collection" under the CCPA must link to it) and to the **Cookie Policy**.
3. A way to **opt out** right there, or a link to "Your Privacy Choices" that does it in one step.
4. A button to close the notice. Closing keeps the defaults, which is allowed under an opt-out model. The X is fine here (see 1.1).

**Preference center in the US:**
- **Show the real state:** Analytics and Marketing on by default, not off as they appear for opt-in visitors.
- Label Marketing so a visitor understands it is the opt-out of the **sale or sharing of personal information and targeted advertising**. For example: "Sale or sharing of personal information / targeted advertising (Google Ads, Meta, OpenAI)".
- **Opting out must take no more steps than staying in.** The CCPA regulations forbid making the opt-out harder ("dark patterns").
- **With GPC:** Marketing appears off and locked, with a line saying the signal was honored. California's regulations encourage showing this.

**Footer:**
- **"Your Privacy Choices"** (or "Do Not Sell or Share My Personal Information") instead of "Cookie Preferences", with the official CPPA opt-out icon if VLX decides to use it (D3).
- It opens the new **Your Privacy Choices** page (below), not just the panel, so it also works without JavaScript and can be linked from the Privacy Policy.
- Keep "Privacy Policy" and "Cookie Policy".

**New page: `/your-privacy-choices/`** (the name and URL are a suggestion; Hans decides the design):
- **Notice of Right to Opt Out:** what VLX shares, with whom (Google, Meta, OpenAI) and why.
- A button that opens the preference center, and the current state ("You have opted out", "GPC signal honored").
- **How to opt out of anything that isn't a cookie** (for example, data shared by email or in the app): Termly's request form (`app.termly.io/notify/af47b28f…`, generated in "California Requirements") or support@vlx.ai.
- Links to the Privacy Policy and the Cookie Policy.
- **Who handles these requests, and in how many days** (to define; the law gives 15 business days to apply an opt-out).

**Privacy Policy (Termly):** the US texts from 1.4, published on release day.

## 2.2 Rest of the world, and unknown country (opt-in)

This is today's model: Hans's PR #205 already covers most of it.

**What loads.** Nothing optional before a choice. Analytics and Marketing only after "Accept all" or after turning on that category. PostHog session recordings follow the same rule.

**The banner must contain** (GDPR, ePrivacy and EDPB guidelines):
1. A short text on what is used and why, with links to the **Privacy Policy** and the **Cookie Policy**. ✓ already there.
2. **Accept and Reject at the same level:** rejecting must be as easy and as visible as accepting, from the first screen. ✓ "Decline" is already on the first screen. Whether it is "as visible" as Accept is a design point for Hans.
3. **Preferences** with categories, none of them pre-ticked. ✓ already there.
4. No tracker before a choice, and closing is not consent. ✓ (see 1.1).

**Preference center:** as Hans built it.
- **Mismatch to fix.** Termly's Cookie Policy text says that in "Preferences" the visitor "can also view the individual cookies set in each category", and Hans's panel doesn't list cookies. Fix either the Termly text (T4) or the panel (a link to the Cookie Policy per category would be enough).

**Footer:** "Privacy Policy", "Cookie Policy" and "Cookie Preferences". ✓ already there. Withdrawing consent is as easy as giving it.

**Other requirements:**
- **Proof of consent.** GDPR asks the company to be able to show that a visitor consented. Today the choice is stored only in the visitor's browser. Decide whether that's enough, or whether choices should be logged (anonymous ID, date, choice, banner version).
- **Renewing the choice.** Ask again after 6 to 12 months (a common recommendation, for example the CNIL suggests 6 months), and whenever new categories or tools are added.
- **GPC outside the US:** not required. Recommended to treat it as "Reject Marketing" anyway, so the behavior is the same everywhere.

**Pages:** Privacy Policy and Cookie Policy (existing). No new page.

## 2.3 Side by side

| | United States | Rest of the world / unknown |
|---|---|---|
| Before any choice | Analytics + Marketing on | Everything optional off |
| GPC | Marketing off, locked | Recommended: Marketing off |
| Session recordings | Opt-in only | Opt-in only |
| Banner | Notice + opt-out + close | Accept / Reject / Preferences |
| Panel default | On | Off |
| Footer | Your Privacy Choices, Privacy Policy, Cookie Policy | Cookie Preferences, Privacy Policy, Cookie Policy |
| New page | `/your-privacy-choices/` | None |
| How the country is known | `vlx-geo=US` (from the server) | `vlx-geo=other`, or no cookie |

---

# Part 3. Where Termly limits the legal side

| Limitation | Effect | How to handle it |
|---|---|---|
| **The policies come from a questionnaire.** Text it can't produce (the PostHog paragraph, the IP-country line, the opt-out by region) requires switching to the HTML edit mode | That copy stops updating itself when Termly updates its templates for new laws | Ask Termly support first; if editing is needed, keep it short and note what was edited |
| **The scanner only sees cookies that load without consent.** It never clicks "Accept" | The Cookie Policy misses every analytics and marketing cookie (true today) | Add those cookies by hand, if the plan allows it, or scan with consent accepted |
| **Termly's texts describe Termly's banner.** For example: the "Preferences" option "where you can also view the individual cookies" | The Cookie Policy describes a banner we don't use | Edit the text or adapt the panel (2.2) |
| **Regional consent (opt-out in the US, GPC) exists in Termly only inside its own banner,** which we don't use | Termly can't apply the US model to Hans's banner; the logic has to live in the site code | This plan (1.2, 2.1); turn off Termly's banner (T2) |
| **No server-side country detection for our banner** | Same as above | Christophe (1.2) |
| **The DSAR and opt-out forms only collect requests;** they don't change anything on the site | Each request is handled by hand | Define who handles them and the deadline (2.1) |
| **The documents are shown in an iframe** (`app.termly.io`) | The "Last updated" date and the content depend on Termly. The pages need `app.termly.io` in the site's CSP (done in #205) | No change needed |
| **Plan and permissions:** "Code Snippet" is marked PRO+; Domain Rules need an admin; Lau's guest account can't see the plan, users or the DSAR email | Some fixes can only be made by Hans or David | Send them the T1–T12 list |
| **"Sell/share" is controlled in two places** (the questionnaire and DSAR Settings) | They can contradict each other, as they do today | Fix both from decision D1 (T1) |

---

# Part 4. Steps

## Open decisions (VLX)

With no lawyer, these are business decisions. Each one ends up as an answer in Termly's questionnaire or settings, or in the site code.

| # | Decision | Where it lands |
|---|---|---|
| D1 | Does VLX "sell or share" personal information? Pixels for targeted advertising usually count as "sharing" under the CCPA, which applies above certain thresholds (such as revenue or the number of California residents) | Termly questionnaire and DSAR Settings (T1); section 13 of the Privacy Policy |
| D2 | Go or no-go for the US opt-out model | This plan |
| D3 | Footer label ("Your Privacy Choices" or "Do Not Sell or Share") and whether to use the official opt-out icon | Footer, `/your-privacy-choices/` |
| D4 | Proof of consent in the rest of the world: browser only, or a log of choices | Site code |
| D5 | Accept that VPN users get the model of the VPN's country | This plan |
| D6 | Who handles opt-out and data requests, and in how many days | `/your-privacy-choices/`, Termly DSAR |

## Done
- [x] **December 9:** Privacy Policy changes ([Google Doc](https://docs.google.com/document/d/1ZqnDBi3TkF-LbNMQhnH9ma92EK_Nc3vF5FgXozfSR1w/edit)): measured tool inventory, draft Cookie Notice.
- [x] **December 11:** Joseph's idea. Adjusted so that the opt-out turns off **Marketing** (what the CCPA asks for), not PostHog.
- [x] **December 11:** country ticket for Christophe, drafted and **not sent**. The list of legal questions drafted that day becomes the open decisions below.
- [x] **December 14:** Hans's PR #205 on `dev`; Termly audit (read-only).

## To do

| # | Step | Owner | By |
|---|---|---|---|
| 1 | Send the open decisions (D1–D6) to Joseph, with this plan | Laura | Dec 15 |
| 2 | Ask Termly support what can't be solved from the questionnaire (Part 3) | Hans / David | Dec 15 |
| 3 | Send the ticket to Christophe; ask whether the ALB already has a WAF | Laura | Dec 14 |
| 4 | Send Hans the requirements in Part 2 and 1.1, and the T1–T12 list | Laura | Dec 15 |
| 5 | Confirm the category split with Joseph | Laura | Dec 15 |
| 6 | Region logic on top of Hans's `consent.ts` (defaults, GPC, Consent Mode, `vlx-geo`), without touching his UI | SEO | Dec 17 |
| 7 | Middleware reading `x-vlx-country` | SEO + Christophe | Dec 17 |
| 8 | Requests to Miky (1.5); check GA4 | Laura / SEO | Dec 17 |
| 9 | Policy texts (1.4, 2.1) for Hans and David | SEO | Dec 16 |
| 10 | Remove the banner visuals from the existing documents: the public proposal in vlx-seo-plan and the December 9 Google Doc | SEO | Dec 15 |
| 11 | PR to `dev`, coordinated with Hans; test on dev.vlx.ai from the US and from elsewhere, with and without GPC, in GTM Preview | SEO | Dec 18 |
| 12 | Release; publish the Termly texts the same day; check live | Everyone | Dec 18 or after Jan 4 |
| 13 | After launch: annotate GA4/Ads/Meta, compare US measurement after 2 weeks, measure opt-outs, check requests are handled | SEO | +2 weeks |

**If VLX decides against the opt-out model (D2):** it isn't launched. Hans's opt-in for everyone stays, plus the improvements in 1.3 to 1.5.

## Files

| What | Where |
|---|---|
| Hans's banner and preference center | `origin/dev`, PR #205: `src/components/ui/CookieConsent.tsx`, `CookiePreferences.tsx`, `src/lib/consent.ts` |
| Country ticket | `Git/TICKET-VLX-visitor-country-for-cookie-consent-2026-12-11-EN.md` |
| Privacy Policy changes (December 9) | [Google Doc](https://docs.google.com/document/d/1ZqnDBi3TkF-LbNMQhnH9ma92EK_Nc3vF5FgXozfSR1w/edit) |
| Region logic prototype (reference only, superseded by #205) | `Git/vlx-cookie-us-optout-wt` (local branch) |
