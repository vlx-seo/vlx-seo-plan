# PostHog dashboard: pending configuration in VLX-MARKETING-WEBSITE-PROD

**Who can do this:** a PostHog **project admin**. For accounts with the *member* role, these settings are locked.
**Time needed:** about 10 minutes.

The site's PostHog features (web vitals, heatmaps, session replay) are switched on or off from the **project settings**, not from the code. The settings below bring WEBSITE-PROD in line with what the team needs.

| Setting | WEBSITE-PROD today | Action |
|---|---|---|
| Authorized URL `https://vlx.ai` | Not set | **Add** |
| Web vitals autocapture | OFF | **Turn ON** |
| Heatmaps | OFF | **Turn ON** |
| Session replay | ON, 100% of sessions | **Decide** |
| Internal/test users filter on new insights | OFF | **Turn ON** |

The control to change is circled in red in each screenshot.

---

## Step 0: Select the right project

Click the project name at the top-left and pick **VLX-MARKETING-WEBSITE-PROD**. Settings are per project, so changing them in WEBSITE-DEV does nothing here.

![Select the WEBSITE-PROD project](posthog-setup-2026-12/0-select-website-prod-project.jpg)

---

## Step 1: Authorize `https://vlx.ai`

**Where:** Settings → Products → **Web analytics** → *Web analytics domains* → **Add new authorized URL** → type `https://vlx.ai` → save.
**Direct link:** https://us.posthog.com/project/511681/settings/project-web-analytics

![Add new authorized URL](posthog-setup-2026-12/1-authorize-vlx-ai.jpg)

**Why:**
- Web analytics uses this list for its domain filter. PostHog's *Installation Health* check flags it as missing ("Some filters won't work correctly").
- The **PostHog toolbar** only opens on authorized domains. You need the toolbar to see heatmaps directly on vlx.ai (Step 3).
- Web experiments only run on authorized domains.

---

## Step 2: Turn on web vitals

**Where:** same page (Web analytics), at the bottom → **Enable web vitals autocapture** → ON. Leave all four metrics (CLS, FCP, LCP, INP) checked.

![Enable web vitals autocapture](posthog-setup-2026-12/2-web-vitals.jpg)

**Why:**
- With this OFF, the project gets **no `$web_vitals` events**. The site follows this setting.
- These are real-user Core Web Vitals per page. They let us follow the mobile INP issues page by page, which Search Console only reports in aggregate.

---

## Step 3: Turn on heatmaps

**Where:** Settings → Products → **Heatmaps** → **Enable heatmaps for web** → ON.
**Direct link:** https://us.posthog.com/project/511681/settings/project-heatmaps

![Enable heatmaps for web](posthog-setup-2026-12/3-heatmaps.jpg)

**Why:**
- Heatmaps show where visitors click, move and scroll on each page. That helps with CTA placement, with seeing how far people read service pages, and with spotting things visitors try to click that aren't links.
- PostHog states that heatmaps **create no additional events**, so this adds no event volume.

---

## Step 4: Decide on session replay

**Where:** Settings → Products → **Session replay**.
**Direct link:** https://us.posthog.com/project/511681/settings/project-replay

*Record user sessions* is **ON** with no limits, so every session of every visitor who accepts cookies is recorded.

![Record user sessions toggle](posthog-setup-2026-12/4a-session-replay-toggle.jpg)

Choose one option:

- **Option A: turn it off.** Flip *Record user sessions* to OFF.
- **Option B (recommended if recordings are wanted): keep it on, with limits.**

**Important for Option B:** vlx.ai runs `posthog-js` **1.360.2**. PostHog only uses the newer *Trigger groups* from SDK 1.369.0 onwards. Older SDKs, like ours, use the **Legacy recording conditions** section further down the same page, which currently says "No triggers — all sessions recorded":

![Legacy recording conditions](posthog-setup-2026-12/4b-legacy-recording-conditions.jpg)

Set the limits **inside that legacy section**, under *Recording limits*:
- **Sampling:** for example 30–50% instead of 100%.
- **Minimum duration:** for example 2–5 seconds, to skip bounces and empty sessions.

![Sampling and Minimum duration](posthog-setup-2026-12/4c-sampling-and-minimum-duration.jpg)

**Why:**
- Whatever is chosen here is what happens on vlx.ai, because the site leaves recording to this setting.
- Session replay is billed separately from events. A sample is enough for UX decisions, so recording 100% of sessions is not needed.
- Privacy is already covered: recording only starts after the visitor accepts cookies, password and credit-card fields are always masked, and web masking is set to "Normal (mask inputs but not text/images)".

---

## Step 5: Filter out internal and test users by default

**Where:** Settings → Project → **Customization** → *Filter out internal and test users* → **Enable this filter on all new insights** → ON.
**Direct link:** https://us.posthog.com/project/511681/settings/project-customization

![Enable this filter on all new insights](posthog-setup-2026-12/5-internal-users-filter.jpg)

**Why:**
- When someone submits a form, vlx.ai identifies them by email. Without this filter, the team's own visits and form tests (for example from `@visualogyx.com`) get mixed in with real visitors.
- With this ON, every new insight and dashboard excludes them by default.
- Open the cohort shown above the toggle ("User not in Internal / Test users") and check that it excludes `@visualogyx.com` emails. If it doesn't, add that condition.
- Optional: click **Turn on for existing insights** to apply the filter to insights that already exist.
