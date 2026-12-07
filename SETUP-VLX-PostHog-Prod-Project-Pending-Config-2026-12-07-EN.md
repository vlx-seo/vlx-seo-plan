# PostHog dashboard: pending configuration in VLX-MARKETING-WEBSITE-PROD

**Who can do this:** a PostHog **project admin**. For accounts with the *member* role, these settings are locked.
**Time needed:** about 10 minutes.

The site's PostHog features (such as web vitals and heatmaps) are switched on or off from the **project settings**, not from the code. The settings below bring WEBSITE-PROD in line with what the team needs.

| Setting | WEBSITE-PROD today | Action |
|---|---|---|
| Authorized URL `https://vlx.ai` | Not set | **Add** |
| Web vitals autocapture | OFF | **Turn ON** |
| Heatmaps | OFF | **Turn ON** |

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
