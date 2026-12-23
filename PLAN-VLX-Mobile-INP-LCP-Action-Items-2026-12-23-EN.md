# vlx.ai: Mobile INP and LCP Action Items

**Date:** December 23, 2026
**Scope:** 13 actions to improve INP and LCP on mobile
**Status:** 9 actions are implemented in the branch `perf/mobile-inp-lcp` and are not live yet. The other 4 are pending because they do not belong in the site code.

---

## 1. Before you start

**What each metric measures**

- **INP (Interaction to Next Paint):** how long the page takes to react when someone taps something. Google considers it good up to 200 ms.
- **LCP (Largest Contentful Paint):** how long the main content takes to appear. Google considers it good up to 2.5 s.

**Where the numbers come from.** Unless stated otherwise, they are lab tests that simulate a mid-range phone. They are useful for comparing before and after, but they do not predict the exact figure Google will report.

### Summary

| # | Action | Improves | Owner | Effort | Status |
|---|---|---|---|---|---|
| **A1** | Close the cookie banner before notifying the tracking tools | INP | Development | Low | In the branch |
| A2 | Apply the banner spacing only to the footer | INP | Development | Low | In the branch |
| A3 | Track FAQ clicks after the answer is shown | INP | Development | Low | In the branch |
| A4 | Start PostHog later | INP | Development | Low | In the branch |
| A5 | Consider turning off Meta's automatic click tracking | INP | Paid media / GTM | Low | Decision needed |
| A6 | Remove framer-motion from the shared page code | INP | Development | Medium | In the branch |
| **B1** | Skip layout work for off-screen content during load | LCP | Development | Medium | In the branch |
| **B2** | Cache pages in CloudFront | LCP | DevOps + Development | High | Pending (infrastructure) |
| B3 | Fix the slowest individual pages | LCP | Development | Low per page | In the branch |
| B4 | Serve CSS and JavaScript from vlx.ai | LCP | DevOps | High | Pending (infrastructure) |
| B5 | Stop preloading the logo | LCP | Development | Low | In the branch |
| M1 | Record which element causes each slow tap | Measurement | Development | Low | In the branch |
| M2 | Track the United States separately | Measurement | SEO | Low | Pending (can start now) |

The three most important actions are in bold: **A1, B1 and B2**.

---

## 2. Group A: make the site respond faster to taps (INP)

### A1. Close the cookie banner before notifying the tracking tools

**The problem.** When someone taps "Got it", the live site first notifies Google, Meta, PostHog and OpenAI, and only then closes the banner. The visitor waits for all of that to finish.

**The action.** Reverse the order: save the choice, close the banner, and send the notifications a moment later.

**Why it helps**

- It targets the slowest tap we found: 344 to 640 ms on the live site.
- It benefits every new visitor who sees the banner.
- In our local test, the tap dropped to about 112 ms (see section 5).
- The tools receive the same consent information, just milliseconds later.

**What to watch.** If a visitor leaves right away, the pending notifications must still be sent. The branch handles this and it was tested. Consent after "Got it" and "Opt out" should still be confirmed with Tag Assistant on dev.

### A2. Apply the banner spacing only to the footer

**The problem.** The banner reserves space at the bottom of the page so it does not cover content. That value is set for the whole page, although only the footer uses it.

**The action.** Set it only on the footer.

**Why it helps**

- The browser has less to recalculate when the banner closes.
- It complements A1. On the home page, the tap took about 180 ms even with no third-party tools, so part of the delay is our own code.
- It does not change the design.

**What to watch.** Its effect was not measured separately from A1.

### A3. Track FAQ clicks after the answer is shown

**The problem.** When someone opens a question, the site records the click in analytics at the same moment it tries to show the answer.

**The action.** Show the answer first and record the click right after.

**Why it helps**

- On the oil & gas page this tap takes 208 to 248 ms, above Google's limit.
- The click is still recorded.
- It reuses the solution built for A1.

**What to watch.** Our local test showed no clear change for this tap, so real-visitor data will have to confirm the benefit. This approach should not be applied to clicks that lead to another page, because some records could be lost.

### A4. Start PostHog later

**The problem.** PostHog downloads its library (60 KB) and its session recorder (84 KB) while the page is still loading.

**The action.** Start PostHog once the page has loaded, and start session recording 3 seconds after that.

**Why it helps**

- The phone is freer during the first seconds, when people start tapping.
- Content and buttons no longer compete with a tool that visitors never see.

**What to watch**

- Recordings will miss the first seconds of each visit, and very short visits may have no recording.
- Visitors who leave before PostHog starts are not counted there. A small drop in PostHog after release is a measurement change, not a loss of traffic.
- The way GA4, Google Ads and Meta load does not change.

**Optional follow-up.** The branch does not change how many sessions are recorded. Recording fewer would make the site lighter, but would leave fewer recordings to analyze.

### A5. Consider turning off Meta's automatic click tracking

**The problem.** The Meta Pixel listens to every click on the site, in addition to the events we configured on purpose.

**The action.** Turn off only that automatic listening. The pixel and the configured events would keep working.

**Why it helps**

- The pixel adds 20 to 90 ms to each tap, so the improvement would apply across the site.
- Meta would only receive events that were set up on purpose.

**What to watch.** The automatic button events would be lost. **This should only be done if the paid media owner confirms that no campaign uses them.**

### A6. Remove framer-motion from the shared page code

**The problem.** Every page loads a 40 KB animation library. The menu only uses it to animate "Get Started" on desktop, and the 404 page also pulls it into the rest of the site.

**The action.** Recreate those animations with CSS, which the browser handles natively, and load the library only on pages that need it for their own sections.

**Why it helps**

- 42 of the 166 prebuilt pages no longer load the library, which saves about 39 KB on each one.
- The phone has less code to process on those pages.
- The animations are kept.

**What to watch.** The other 124 pages still load the library because their own sections use it.

---

## 3. Group B: show the content earlier (LCP)

### B1. Skip layout work for off-screen content during load

**The problem.** Before showing the first line, the phone calculates the position of everything on the page, down to the footer. That blocks it for about 0.8 seconds.

**The action.** On phones and tablets, calculate what is visible first and leave the lower sections for when the page has finished loading. Menus that only exist on desktop are also skipped on mobile.

**Why it helps**

- A single technique covers many pages.
- The content and links stay in the HTML for Google.
- When tried on the live site, content appeared 0.2 to 0.5 s earlier on the four pages measured. The gain in the finished branch was smaller (see section 5).

**What to watch.** The first version made links to a page section, such as the demo calendar, stop in the wrong place. This was fixed by applying the technique only while the page loads. Section links, reloads and page heights now match the current site.

### B2. Cache pages in CloudFront

**The problem.** Every visit requests the page from the server in Ohio, even if the visitor is on the other side of the world. Caching was turned off on purpose, so that nobody would receive the cookie notice meant for another region.

**The action.** Store copies of the pages on the CloudFront network, close to visitors. There would be a separate copy for each cookie region, refreshed on every CMS publish and every deploy.

**Why it helps**

- It shortens the wait before the page starts to arrive, especially for distant visitors.
- 54% of mobile organic clicks come from Vietnam (208 of 382 in 28 days). Google combines all countries, so those visits probably weigh on our score.
- It keeps the cookie rules of each region separate.
- It reduces the load on the server.

**What to watch.** This is the most delicate action. It needs to:

- be tested on dev first;
- be checked from the United States, California and Germany;
- leave out the admin panel and the forms;
- be checked against the new attribution cookie (PR #225).

### B3. Fix the slowest individual pages

**The problem.** Five pages were above the 2.5 s limit in the lab, so each one was reviewed separately.

**The action**

| Page | Lab LCP | Cause | Fix |
|---|---|---|---|
| `/whats-new/` | 6.3 s | Content starts hidden and waits for JavaScript | Show the first year of updates immediately |
| `/home-inspection-software/blog/` | 4.3 s | The first image has no priority | Give priority to that image only |
| `/virtual-inspections-landing/` | 3.2 s | The main image arrives late | Use a lighter version on phones |
| `/equipment-inspection-software-landing/` | 2.8 s | The main image arrives late | Use a lighter version on phones |
| `/landing-home-inspection-video/` | 2.6 s | The video cover arrives late | No change: the cover was already preloaded |

**Why it helps**

- The fixes are small and independent of each other.
- Three of the five are landing pages, where a long wait can cost visits.

**What to watch.** Each page was measured only once for this table. `/whats-new/` and the VLX Home blog need CMS content, so they could not be tested locally and must be checked on dev.

### B4. Serve CSS and JavaScript from vlx.ai

**The problem.** The design and script files come from another domain, `static-marketing.vlx.ai`. The phone has to open a second connection to download them.

**The action.** Deliver the same files from `vlx.ai`, without changing where they are stored.

**Why it helps**

- It avoids an extra connection before the page is shown.
- It helps distant visitors most, because each connection takes them longer.

**What to watch.** The current S3 storage must stay, because it prevents blank pages during deploys. The lab cannot measure this improvement well, so it should come after B2.

### B5. Stop preloading the logo

**The problem.** The logo downloads with high priority on all 286 pages, even on landing pages where the menu is hidden.

**The action.** Remove that priority so it loads normally.

**Why it helps**

- It leaves the connection free for the main content.
- It is a minimal change that applies to the whole site.

**What to watch.** The expected gain is small and was not measured separately.

---

## 4. Group M: measure better

### M1. Record which element causes each slow tap

**The problem.** PostHog stores how long a slow tap took, but not which button was tapped.

**The action.** Turn on a PostHog option that adds that detail. The installed version already includes it.

**Why it helps**

- It lets us confirm with real visitors what we saw in the lab.
- If another slow tap appears, we will know which one to fix.
- It lets us check whether A1 worked.

**What to watch.** Confirm on dev that the new detail reaches PostHog.

### M2. Track the United States separately

**The problem.** Google combines visitors from every country into a single figure.

**The action.** Create a PostHog view of INP and LCP for mobile visitors in the United States, by page.

**Why it helps**

- It shows the experience in the market we care about.
- That figure is already good today: LCP of 1.1 s and INP of 92 ms with real visitors.
- It helps separate a site problem from a change in which countries visit us.
- It needs no site changes.

**What to watch.** The sample is small: 39 INP measurements in 28 days. Treat it as a signal, not a conclusion.

---

## 5. Local results of the branch

Current `dev` code and the branch were tested side by side on a simulated mid-range phone, with analytics sending blocked. Values are medians.

| Test | `dev` | Branch |
|---|---|---|
| "Got it" tap, oil & gas | 312 ms | **112 ms** |
| "Got it" tap, home | 424 ms | **112 ms** |
| LCP, virtual inspections landing | 1.24 s | **1.05 s** |
| LCP, pricing | 1.19 s | **1.06 s** |
| LCP, home | 1.21 s | 1.18 s |
| LCP, oil & gas | 1.18 s | 1.16 s |
| LCP, home inspection software | 1.34 s | 1.40 s (within normal variation) |

- **INP:** the cookie banner tap improves clearly. Menu and FAQ taps showed no clear change.
- **LCP:** the gain is modest, so **B2 remains important**.
- **Not tested:** real devices and Safari.

---

## 6. Next steps

1. **Development:** review the branch and merge it to `dev`.
2. **Check on dev:** What's New, the VLX Home blog, and consent after "Got it" and "Opt out" with Tag Assistant.
3. **DevOps:** plan B2 first, then B4.
4. **Paid media:** confirm whether any campaign uses Meta's automatic button events (A5).
5. **SEO:** create the United States view in PostHog (M2).

### When results will show

| Where | When |
|---|---|
| Lab | The same day |
| PostHog, United States | 1 to 2 weeks after release, because traffic is low |
| Search Console | About 28 days after release |

**What we cannot promise.** If the share of distant visits keeps growing, Google's LCP may take time to turn green even if the site improves. B2 is the action that addresses this most directly.
