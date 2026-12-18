# Flatten `/home-inspection-software/inspection-types/`

**Proposal:** move the inspection-type pages one level up, directly under `/home-inspection-software/`, and retire the `/inspection-types/` folder.

## Current vs. proposed

| Page | Current URL (live, 200, indexed) | Proposed URL |
|---|---|---|
| Listing | `/home-inspection-software/inspection-types/` | 301 → `/home-inspection-software/` |
| Home inspection | `…/inspection-types/home-inspection/` | `/home-inspection-software/home-inspection/` |
| TREC | `…/inspection-types/trec-inspection/` | `/home-inspection-software/trec-inspection/` |
| Roof | `…/inspection-types/roof-inspection/` | `/home-inspection-software/roof-inspection/` |
| Wind mitigation | `…/inspection-types/wind-mitigation/` | `/home-inspection-software/wind-mitigation/` |
| 4-point | `…/inspection-types/4-point-inspection/` | `/home-inspection-software/4-point-inspection/` |
| Radon | `…/inspection-types/radon-testing/` | `/home-inspection-software/radon-testing/` |
| Mold | `…/inspection-types/mold-inspection/` | `/home-inspection-software/mold-inspection/` |
| Sewer scope | `…/inspection-types/sewer-scope/` | `/home-inspection-software/sewer-scope/` |
| Pool & spa | `…/inspection-types/pool-and-spa/` | `/home-inspection-software/pool-and-spa/` |
| Termite / WDO | `…/inspection-types/termite-wdo/` | `/home-inspection-software/termite-wdo/` |
| New construction | `…/inspection-types/new-construction/` | `/home-inspection-software/new-construction/` |

None of the new slugs collide with the existing children (`features/`, `pricing/`, `compare/`, `resources/`, `switch/`, `blog/`).

## Why `inspection-types/` adds nothing

1. **It is not a keyword.** Nobody searches "inspection types software". The folder puts a generic, zero-volume phrase between the product term (`home-inspection-software`) and the page keyword (`roof-inspection`, `wind-mitigation`…). Without it, each URL reads as the query it targets: *home inspection software → roof inspection*.
2. **Keyword further left, shorter URL.** Our rule is that the keyword goes as far left as possible in titles, H1s and slugs. Removing 17 characters moves every page keyword forward and keeps the full path visible in Google's URL/breadcrumb line instead of being truncated.
3. **Authority flows straight from the hub.** Today the breadcrumb (and its `BreadcrumbList` schema) is Home → VLX Home → **Inspections** → Roof Inspection. The middle step is a listing page that only repeats the cards already on the hub. Flattened, every specialty page sits one step from the hub that ranks for the main keyword, and the hub — not an intermediate listing — is the parent that collects and passes the signals.
4. **One less page competing with the hub.** `/inspection-types/` ("Software for Every Home Inspection Type") targets the same broad intent as `/home-inspection-software/`. Two pages for one intent is cannibalization risk with no upside; redirecting it to the hub consolidates both.
5. **Consistent with the rest of the section.** The other product pages already hang directly off the hub (`/features/`, `/pricing/`, `/switch/`). Inspection types are the only one with an extra category folder.

To be fair: URL depth by itself is not a ranking factor in Google. The gain is not "fewer slashes"; it is that the folder carries no meaning, adds a thin intermediate page, and pushes the keyword back. Removing it costs nothing and cleans all three.

## What the change involves

The pages are live and indexed, so this is a migration, not a rename:

- **301 redirects, one hop**, from each old URL (with and without trailing slash) to its new URL; the listing 301s to the hub.
- Update `LINKS.vlxHomeInspectionTypes`, the sub-nav "Inspections" menu, the hub cards, the sitemap and canonical/hreflang of each page.
- **Breadcrumb + `BreadcrumbList` schema** become 3 levels: Home → VLX Home → Roof Inspection.
- Update internal links in blog posts that point to the old paths (e.g. the wind mitigation and sewer scope links planned in the competitor content plan).
- Request reindexing in Search Console for the new URLs after deploy.

**Open point:** `/home-inspection-software/home-inspection/` sits under a parent that already targets "home inspection software". Worth confirming that page has its own distinct keyword; otherwise it should be folded into the hub rather than moved.
