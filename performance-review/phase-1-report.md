# Phase 1 image optimization — local review

No deployment or server changes have been performed. Original PNG files, CSS,
JavaScript, SEO content, metadata, canonical URLs, sitemap and robots.txt are unchanged.

## Files

Updated image markup in index.html, projects.html, website-erstellung.html,
website-wartung.html, seo-optimierung.html and google-unternehmensprofil.html.
Added 14 WebP files and manifest.json in images/optimized/.
Added reproducible generation, markup, browser-check and report scripts in scripts/.
This directory contains local test evidence and previews, not deployment assets.

## Image sizes

| Image | Original KiB | WebP variants (width: KiB) |
|---|---:|---|
| hero-workflow-code.png | 1224.5 | 400: 11.3, 640: 20.0, 800: 26.7, 1200: 43.8, 1672: 63.0 |
| slavica-portrait-enhanced.png | 1787.8 | 400: 16.7, 640: 37.2, 800: 55.0, 1200: 102.1, 1254: 110.4 |
| screenshot_website.png | 1036.7 | 1788: 657.0 |
| screenshot_app.png | 94.3 | 1161: 34.6 |
| tutor_notebook_java.png | 1436.7 | 1890: 876.7 |
| tutor_notebook_react.png | 119.3 | 1847: 42.6 |

Hero and portrait use responsive width variants. All four screenshots retain
their original resolution and use lossless WebP; decoded RGB pixels match their
originals exactly. Source PNGs remain as picture fallbacks.

## Bandwidth estimates

At a 390px viewport with DPR 2, Chrome selected the 800px hero and portrait.
Hero plus portrait: 3,084,599 → 83,696 bytes, saving 3,000,903 bytes (97.3%).
All four homepage images, after scrolling: 3,303,324 → 162,706 bytes,
saving 3,140,618 bytes (95.1%).
This includes below-the-fold screenshots; it is not a claim about initial-load payload.
Across six unique originals at full resolution: 5,836,036 → 1,826,956 bytes,
saving 4,009,080 bytes (68.7%).
These estimates exclude headers, unchanged assets and repeat-visit caching.
Variant choice depends on viewport, device pixel ratio and browser decisions.

## Validation

- 42 before/after browser layout comparisons across six pages.
- Widths: 375, 390, 640, 900, 901 and 1440 pixels; DPR 1, 2 and 3 as applicable.
- 14 targeted comparisons after selecting full-resolution project screenshots.
- 7 final homepage comparisons after adding LCP fetch priority.
- Matching section, image, heading and cookie-banner geometry within 1 CSS pixel;
  matching object-fit and object-position; no new horizontal overflow.
- Image decoding and browser-selected sources checked after scrolling.
- Cookie settings, save, reject, reopen and saved rejection across reload checked.
- Existing consent and service-page Node checks passed; git diff --check passed.
- Original image bytes and unrelated CSS/JS/SEO files checked against Git HEAD.
- Removing image-delivery markup reproduces original HTML exactly.
- Full-resolution lossless screenshots verified pixel for pixel.
- Hero and portrait visuals inspected; compact comparisons are saved alongside this report.

## LCP and remaining limits

Local Chrome PerformanceObserver identified the homepage hero as LCP at all tested
viewports, including both mobile widths, with the consent banner present.
Only that confirmed homepage image has fetchpriority="high"; it remains eager.
Existing homepage lazy loading is preserved. The second and third project cards
now use native lazy loading. No preload was added.

Local unthrottled timings do not reproduce the reported 11-second production LCP
and are not a new Lighthouse score. Production PageSpeed validation remains pending
deployment approval. Native lazy loading can still fetch nearby offscreen images.
Hero and portrait compression is lossy; original assets remain available.
Caching policy is unchanged and remains a separate future phase.
Browser coverage is Chrome; Safari/Firefox have not been tested.
Analytics network requests were blocked in browser tests; consent state behavior
was tested locally and by the existing consent suite.

Wait for explicit deployment approval before copying website files to production.
