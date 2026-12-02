# Brain Lab SEO package

Upload these files to the ROOT of the `BRAIN_LAB` GitHub repository.

## Files
- `index.html` — homepage with title, description, canonical, robots, Open Graph, Twitter and SoftwareApplication JSON-LD.
- `about.html`, `study-planner.html`, `academic-progress.html`, `learning-resources.html` — public informational pages with page-specific metadata.
- `robots.txt` — allows crawling and points to the sitemap.
- `sitemap.xml` — lists the five public canonical URLs.
- `brain-lab-social.png` — 1200x630 social sharing preview image referenced by the pages.

## Publish
1. Open the `yasri25/BRAIN_LAB` repository.
2. Upload/replace these files in the repository root (not inside a subfolder).
3. Commit the changes.
4. Wait for GitHub Pages deployment, then open each URL to confirm it loads.

## Google Search Console
1. Open the URL-prefix property: `https://yasri25.github.io/BRAIN_LAB/`.
2. Verify ownership using one of the methods Google offers. If using the HTML meta method, add the exact verification meta tag Google gives you inside `<head>` of `index.html` before uploading.
3. In **Sitemaps**, submit: `sitemap.xml`.
4. Use **URL Inspection** for the homepage and each public page, test the live URL, then request indexing.
5. Check **Page indexing** later for exclusions or crawl errors.

## Important
- Uploading a sitemap does not guarantee immediate indexing or ranking.
- Do not add `noindex` to public pages you want indexed.
- Keep private student data and authenticated workspace content inaccessible to anonymous visitors.
- The canonical URLs must continue to match the live GitHub Pages URLs.
