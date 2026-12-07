# PostHog setup for vlx.ai: pending configuration in VLX-MARKETING-WEBSITE-PROD

**Date:** 2026-12-07
**Who can do this:** a PostHog **project admin** of the Visualogyx organization. Accounts with the *member* role see every setting below locked.
**Time needed:** about 10 minutes.

---

## 1. Why this is needed

Since August 2026, vlx.ai has been sending all its PostHog data to the **wrong project**:

| Project | ID | What it holds today |
|---|---|---|
| VLX-MARKETING-WEBSITE-DEV | 422243 | All real vlx.ai traffic since Aug 2026 (pageviews, clicks, web vitals) |
| VLX-MARKETING-WEBSITE-PROD | 511681 | Nothing ("No data yet") |

**Root cause:** both deploy workflows read the same GitHub secret, `NEXT_PUBLIC_POSTHOG_KEY`, which holds the token of the DEV project. `next build` bakes that value into the site, so every build sent data to DEV.

**The code fix is done:**

| PR | What it does | Status (2026-12-07) |
|---|---|---|
| [#192](https://github.com/Visualogyx/VLX-Marketing/pull/192) | Records the landing page when a new visitor accepts cookies. Before this, about half of all sessions had no `$pageview` and lost their UTMs. | Merged into `dev` |
| [#193](https://github.com/Visualogyx/VLX-Marketing/pull/193) | Points vlx.ai at the PROD project token | Merged into `dev` |
| [#194](https://github.com/Visualogyx/VLX-Marketing/pull/194) | Release `dev` → `master`, which ships both to vlx.ai | **Open, waiting for approval** |

As of today, vlx.ai still serves the DEV token (`phc_o8BE…`). Once #194 is merged and deployed, data starts flowing into **WEBSITE-PROD**.

**The problem:** WEBSITE-PROD was created with default settings and does not match how the DEV project, the one the team has actually been using, is configured. Many PostHog features on vlx.ai are switched on or off **from the project settings, not from the code**. The site's SDK asks PostHog at load time which features to run. So if PROD is left as it is, the switch will silently lose web vitals and heatmaps, and it will start recording 100% of sessions.

| Setting | DEV (current data) | PROD (new home) | Action |
|---|---|---|---|
| Authorized URL `https://vlx.ai` | Not set (suggested by PostHog) | Not set | **Add** |
| Web vitals autocapture | ON | OFF | **Turn ON** |
| Heatmaps | ON | OFF | **Turn ON** |
| Session replay | OFF | ON, 100% of sessions | **Decide** |
| Internal/test users filter on new insights | OFF | OFF | **Turn ON** |
| Dead clicks autocapture | n/a | OFF | Leave OFF (the code disables it on purpose, for INP) |

Do these steps **before or right after #194 is merged**, so the first days of PROD data are complete.

---

## 2. Step-by-step

All screenshots are of the WEBSITE-PROD project. The control to change is circled in red.

### Step 0: Select the right project

Click the project name at the top-left and pick **VLX-MARKETING-WEBSITE-PROD**. It shows "No data yet" until the release is deployed. Every setting below is per project, so changing it in DEV does nothing for PROD.

![Select the WEBSITE-PROD project](posthog-setup-2026-12/0-select-website-prod-project.jpg)

---

### Step 1: Authorize `https://vlx.ai`

**Where:** Settings → Products → **Web analytics** → *Web analytics domains* → **Add new authorized URL** → type `https://vlx.ai` → save.
**Direct link:** https://us.posthog.com/project/511681/settings/project-web-analytics

![Add new authorized URL](posthog-setup-2026-12/1-authorize-vlx-ai.jpg)

**Why:**
- Web analytics uses this list for its domain filter. PostHog's own *Installation Health* check flags it as missing ("Some filters won't work correctly").
- The **PostHog toolbar** only opens on authorized domains. The toolbar is how you view heatmaps and inspect elements directly on vlx.ai, so without this, Step 3 is much less useful.
- Web experiments run only on authorized domains.

---

### Step 2: Turn on web vitals

**Where:** same page (Web analytics), at the bottom → **Enable web vitals autocapture** → ON. Leave all four metrics (CLS, FCP, LCP, INP) checked.

![Enable web vitals autocapture](posthog-setup-2026-12/2-web-vitals.jpg)

**Why:**
- The site's code does not force web vitals on; it follows this project setting. With it OFF, PROD gets **no `$web_vitals` events** at all.
- DEV has it ON today, so turning it on in PROD keeps the same data after the switch.
- These are real-user Core Web Vitals per page. We use them to track the mobile INP problems (the GTM-related regression in Nov 2026) at page level, which Search Console only reports in aggregate.

---

### Step 3: Turn on heatmaps

**Where:** Settings → Products → **Heatmaps** → **Enable heatmaps for web** → ON.
**Direct link:** https://us.posthog.com/project/511681/settings/project-heatmaps

![Enable heatmaps for web](posthog-setup-2026-12/3-heatmaps.jpg)

**Why:**
- Like web vitals, this is decided by the project setting, not by the code. DEV has it ON; PROD has it OFF.
- Heatmaps show where visitors click, move and scroll on each page: CTA placement, how far people read service pages, and what they try to click that isn't a link.
- PostHog states that heatmaps **create no additional events**, so this adds no event volume.

---

### Step 4: Decide on session replay

**Where:** Settings → Products → **Session replay**.
**Direct link:** https://us.posthog.com/project/511681/settings/project-replay

Today PROD has **Record user sessions ON** with no limits, so it would record every session of every visitor who accepts cookies. DEV has it **OFF**, so turning it on in PROD would be a new behavior, not a carry-over.

![Record user sessions toggle](posthog-setup-2026-12/4a-session-replay-toggle.jpg)

Choose one option:

- **Option A: turn it off.** Matches what the team has had until now. Flip *Record user sessions* to OFF.
- **Option B (recommended if replays are wanted): keep it on, with limits.** Recordings are very useful for UX decisions, but 100% of sessions is more than needed.

**Important for Option B:** vlx.ai runs `posthog-js` **1.360.2**. PostHog applies the newer *Trigger groups* only from SDK 1.369.0 onwards. Older SDKs, like ours, use the **Legacy recording conditions** section further down the same page. That section currently says "No triggers — all sessions recorded":

![Legacy recording conditions](posthog-setup-2026-12/4b-legacy-recording-conditions.jpg)

Set the limits **inside that legacy section**, under *Recording limits*:
- **Sampling:** for example 30–50% instead of 100%.
- **Minimum duration:** for example 2–5 seconds, to skip bounces and empty sessions.

![Sampling and Minimum duration](posthog-setup-2026-12/4c-sampling-and-minimum-duration.jpg)

**Why it matters:**
- The code allows recording (`disable_session_recording: false`) and leaves the decision to this setting, so whatever is chosen here is what happens on vlx.ai.
- Session replay is billed separately from events, and every recording also uploads extra data from the visitor's browser.
- Privacy is already covered in the code: recording starts only after the visitor accepts cookies, password and credit-card fields are always masked, and the project's web masking is "Normal (mask inputs but not text/images)".

---

### Step 5: Filter out internal and test users by default

**Where:** Settings → Project → **Customization** → *Filter out internal and test users* → **Enable this filter on all new insights** → ON.
**Direct link:** https://us.posthog.com/project/511681/settings/project-customization

![Enable this filter on all new insights](posthog-setup-2026-12/5-internal-users-filter.jpg)

**Why:**
- When someone submits a form, vlx.ai identifies them in PostHog by email. The team's own visits and form tests, for example from `@visualogyx.com` addresses, already show up next to real visitors in the DEV data.
- With this ON, every new insight and dashboard excludes them by default.
- Please also open the cohort shown above the toggle ("User not in Internal / Test users") and check that it excludes `@visualogyx.com` emails. Add that condition if it doesn't.
- Optionally, click **Turn on for existing insights** to apply it to insights that already exist.

---

### Optional: Managed reverse proxy

**Where:** Organization settings → **Managed reverse proxy**. This needs an organization admin and asks you to re-authenticate.

**Why:**
- Ad blockers and privacy browsers block requests to `*.posthog.com`, so part of the traffic is never counted. PostHog's *Installation Health* check flags this too.
- A reverse proxy serves PostHog from a vlx.ai subdomain (for example `e.vlx.ai`), which blockers don't target.
- It also needs a DNS record for the subdomain and a small follow-up change to the site: set `NEXT_PUBLIC_POSTHOG_HOST` to the new subdomain. That change is easy to add in a PR once the subdomain exists.

---

## 3. After the release (#194) is deployed

How to confirm everything works:

1. Open https://vlx.ai, view the page source and search for `phc_`. It should show `phc_vrXV…` (PROD), not `phc_o8BE…` (DEV).
2. In **WEBSITE-PROD → Activity**, accept cookies on vlx.ai in a private window. Within a minute you should see `$opt_in`, a `$pageview` for the landing page, and `$web_vitals`.
3. The *No data yet* label next to the project name disappears.

---

## 4. Notes

- **Historical data stays in WEBSITE-DEV.** Everything from Aug–Dec 2026 remains there, and PROD starts on the day of the release. Don't delete the DEV project; use it for any comparison before the switch date.
- **dev.vlx.ai does not send data to PostHog** at all, in either project. The code only enables PostHog when `APP_ENV=prod`.
- The GitHub secret `NEXT_PUBLIC_POSTHOG_KEY` and the SSM parameters `/vlx-marketing/{dev,prod}/NEXT_PUBLIC_POSTHOG_KEY` are no longer used after #193. They can be deleted whenever convenient.
