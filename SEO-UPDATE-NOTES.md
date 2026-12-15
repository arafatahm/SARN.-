# SARN SEO update notes

This update preserves the existing storefront UI and application scripts.

## Changes
- Replaced repeated embedded WebP image data with local WebP files.
- Added the missing Gift Cards WebP asset.
- Extracted the existing SARN favicon artwork into reusable PNG files.
- Added a 1200x630 Open Graph/Twitter share image at `assets/og-cover.jpg`.
- Updated the homepage description and fixed the structured-data logo path.
- Replaced hash-fragment sitemap entries with the canonical homepage URL only.
- Kept robots.txt open for the storefront and excluded `/www/` admin utility pages.
- Added `noindex, nofollow` to the standalone admin HTML pages.

## Deploy
Upload/commit the contents of this ZIP to the existing `sarn` GitHub repository, replacing files at the repository root. Do not upload the enclosing `sarn-main` folder as a nested directory.

After deployment, check:
- https://arafatahm.github.io/sarn/
- https://arafatahm.github.io/sarn/robots.txt
- https://arafatahm.github.io/sarn/sitemap.xml
- https://arafatahm.github.io/sarn/assets/og-cover.jpg

Then submit the sitemap URL in Google Search Console. Hash routes such as `#/shop` are not separate crawlable pages on GitHub Pages; creating independently indexable category/product pages requires a routing/URL architecture change and should be handled as a separate, tested phase.
