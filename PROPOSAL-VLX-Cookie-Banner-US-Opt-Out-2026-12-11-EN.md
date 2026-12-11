# vlx.ai cookie banner: US opt-out proposal

December 11, 2026 · Status: **proposal, built and tested locally**. Nothing is deployed and there is no PR yet.

## Summary

- **US visitors:** every tag loads by default. A short privacy notice offers a **"Do not sell or share my personal information"** switch and an **OK** button, like Mitti by SafetyCulture does today.
- **Everyone else:** keeps today's banner, with nothing optional loading before "Accept".
- **Why:** more measurement data in the US. Google Ads, Meta, OpenAI Ads, GA4 and PostHog would see US visitors who never click "Accept". Today, nothing optional loads for them.
- **Before it ships:** a legal check, a reliable way to detect the visitor's country, and updates to the Privacy Policy.

## Why

Today every visitor, US included, gets an opt-in banner. GA4, Google Ads, the Meta Pixel, the OpenAI Ads pixel and PostHog wait for "Accept". Visitors who ignore the banner or click "Decline" are invisible to our ads and analytics. Google's tags only send basic cookieless signals for them (Consent Mode).

US privacy law works differently from the EU's. It doesn't require consent before cookies load. Instead, it gives people the right to opt out of the "sale" or "sharing" of their personal information, which covers advertising pixels used for targeting. Many US sites use this model.

The proposal applies it to US visitors only:

- Ads and analytics start measuring every US visit from the first page view. That includes conversions from campaigns.
- Visitors still get a clear, one-click way to opt out.
- Visitors outside the US keep today's banner, so nothing changes where consent is required.

## What it looks like

**Today (all visitors):** a slim bar with "Decline" and "Accept". Nothing optional loads until "Accept".

![Current production banner](cookie-banner-us-optout-2026-12/0-current-production-desktop.png)

**Proposed, US visitors, desktop:** a card in the bottom-left corner. It doesn't cover the page or block scrolling or clicks.

![US privacy notice, desktop](cookie-banner-us-optout-2026-12/1-us-notice-desktop.jpg)

**Proposed, US visitors, mobile:** the same notice as a bottom sheet.

![US privacy notice, mobile](cookie-banner-us-optout-2026-12/2-us-notice-mobile.jpg)

**"More options":** adds a separate switch for analytics (Google Analytics and PostHog).

![More options expanded](cookie-banner-us-optout-2026-12/3-us-more-options.jpg)

**Browsers that send Global Privacy Control (GPC):** the "Do not sell or share" switch is already on and locked, with a line explaining why.

![GPC signal honored](cookie-banner-us-optout-2026-12/4-us-gpc-signal.jpg)

## How it works

| | US visitors | Everyone else |
|---|---|---|
| Banner | "Your privacy choices" notice + OK | Today's banner (Accept / Decline), unchanged |
| Before a choice | Everything loads | Only what the site needs to work |
| "Do not sell or share" on | Google Ads, Meta Pixel and OpenAI Ads turn off | — |
| Analytics switch off | Google Analytics and PostHog turn off | — |
| GPC signal from the browser | Advertising stays off, whatever was chosen before | — |
| Footer link | "Your Privacy Choices" (reopens the notice) | "Cookie settings" (reopens the banner) |

The main switch covers **advertising**, not analytics, on purpose. US laws treat sending data to ad platforms for targeting as "selling" or "sharing", which is exactly what people must be able to stop. Analytics carries less risk, so it sits under "More options".

The notice appears once, 1.5 seconds after the first page loads, the same as today's banner, and doesn't come back after "OK". The choice is stored in the browser, and the footer link reopens the notice at any time.

## Considerations before shipping

1. **Legal review.**
   - The opt-out model fits California's law (CCPA/CPRA) and similar laws in other states. Whether those laws apply to VLX depends on thresholds such as annual revenue, and some states have none.
   - Separately, California has seen many lawsuits over ad pixels and session recordings (such as PostHog's) running without consent.
   - Loading everything by default increases that exposure, so legal counsel should approve the model before it ships.
2. **Detecting the visitor's country.**
   - The prototype uses the browser's time zone. That's enough to demo it, but not reliable: VPN users and travelers can be misclassified. A US visitor misclassified this way gets the opt-in banner, which is the safe side.
   - vlx.ai has no CDN or header in front of it that reports the visitor's country.
   - Options: put CloudFront in front of the site (it adds a country header), look up the IP address on the server, or use Google Consent Mode's region setting (it covers only Google's tags, not Meta, PostHog or OpenAI).
3. **Privacy Policy.**
   - Today the policy says VLX has not sold or shared personal information. Under this model that sentence has to change.
   - The policy should also say that the site honors GPC, and describe the opt-out.
   - These changes extend the Privacy Policy update already proposed on December 9.
4. **Required pieces under US law.** The prototype already covers the three below; none can be dropped if this ships:
   - a "Do Not Sell or Share" / "Your Privacy Choices" link in the footer;
   - honoring GPC;
   - an opt-out that is as easy as one click.
5. **Measurement.**
   - Once it's live, US numbers in GA4, Google Ads and Meta will jump, because visits that were invisible before will now be counted.
   - That jump should be annotated in GA4 and in the ad platforms, so it isn't read as real growth.
6. **Timing.**
   - The code freeze runs from December 21 to January 4.
   - To ship before it, the change needs to be merged by December 18, and that requires the legal review and the country-detection decision first.
   - Otherwise it ships after January 4.

## What was tested

Tested on a local copy of the site, on top of the current development branch, with no real tracking data sent:

- The US notice appears.
- "More options" expands.
- Turning on "Do not sell or share" and clicking OK saves the choice and closes the notice. It doesn't reappear after a reload.
- The footer link reopens it with the saved choices.
- With a GPC signal, the switch is locked on.
- Visitors outside the US still get today's banner, and their footer link reads "Cookie settings".
- The script that sets the starting consent state for Google's tags was checked on its own in six cases, and each gave the expected result:

  | Case | Advertising | Analytics |
  |---|---|---|
  | Colombia | Off | Off |
  | New York | On | On |
  | New York with GPC | Off | On |
  | US visitor who opted out | Off | Off |
  | US forced through a test parameter | On | On |
  | Los Angeles forced to the non-US banner | Off | Off |

*This proposal isn't legal advice.*
