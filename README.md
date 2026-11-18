# SPILL THE BEANS CAFE · SEO update · 16 November 2026

**Website:** https://spill.cafe/  
**Hosting:** GitHub Pages with existing custom domain `spill.cafe`  
**Approach:** targeted SEO/content improvements to the existing website, **not a redesign**.

## What changed

- `index.html` — removed the leftover placeholder “FROM LOCAL TO LEGEND PLACE”, strengthened visible Asian-fusion / Linden Park / Burnside / dog-friendly / ST. ALi wording, added a small visible “A few SPILL favourites” section linking to exact menu items, improved image alt text and changed the homepage sharing image to an existing landscape cafe photo.
- `menu.html` — kept all 15 current menu items and descriptions unchanged, added dish-anchor IDs so homepage highlights link to the correct items, improved the menu meta description.
- `about.html`, `hiring.html` — retained content, FAQ, story, press article and working form markup; refined meta descriptions.
- `thanks.html` — remains `noindex, follow` and excluded from the sitemap.
- All HTML pages — business JSON-LD consistently uses the more specific `CafeOrCoffeeShop` type, correct address, local phone, hours, cuisine, social profile URLs, and Google-documented `menu` URL. The business keeps the same `@id` across all pages.
- `styles.css` — added minimal responsive styling for the new visible homepage favourites. Existing hero grid, sticky navigation and form styles are intact. Removed dead CSS for an unused hidden-text class.
- `sitemap.xml` — updated modification dates for the pages edited on 16 November 2026.
- Existing `robots.txt`, `CNAME`, `.nojekyll`, photography and HTML navigation are retained.

## IMPORTANT: Real menu PDF

**The ZIP deliberately does not include `menu.pdf`**, because the previous ZIP contained only a placeholder PDF. Uploading that placeholder could overwrite your real menu in GitHub.

- Keep your current **real** `/menu.pdf` in the repo root.
- If none exists, upload your actual PDF and name it **`menu.pdf`**.
- Keep the URL `https://spill.cafe/menu.pdf` unchanged. The HTML menu is at `https://spill.cafe/menu.html`.

## Deploy to your existing GitHub Pages repository

1. Download and unzip the package.
2. Open the **existing** repo that currently publishes `spill.cafe`.
3. At the repository root, choose **Add file > Upload files**. Upload the new root HTML/CSS/XML/TXT files and the `assets` directory with its directory structure retained. Replace the old versions. **Do not delete the existing real `menu.pdf`.** If GitHub's web uploader doesn't preserve folders the way you expect, upload from a local Git client instead.
4. Commit the changes to the branch configured under **Settings > Pages** (usually `main`, folder `/root`).
5. Keep your current DNS configuration, `CNAME` and custom domain. Do not change DNS merely for this content update.
6. Verify these live links once GitHub publishes the commit:
   - `https://spill.cafe/`
   - `https://spill.cafe/about.html`
   - `https://spill.cafe/menu.html` and `https://spill.cafe/menu.pdf`
   - `https://spill.cafe/hiring.html`
   - `https://spill.cafe/robots.txt` and `https://spill.cafe/sitemap.xml`
7. Use a real test applicant with a permitted test file on the hiring form; verify email delivery, resume attachment and redirect to `thanks.html`. FormSubmit email delivery **cannot** be fully verified by static file checks. If FormSubmit needs activation, follow the provider's instructions before relying on the form.
8. Recheck on iPhone Safari, iPhone Chrome, Android Chrome and desktop; test sticky navigation and menu anchor scrolling.

## Search tools to complete after publication

- **Google Search Console**: verify domain if necessary, submit `https://spill.cafe/sitemap.xml`, inspect homepage, About and Menu for indexing and errors.
- **Bing Webmaster Tools**: verify site and submit sitemap.
- **Google Business Profile**: check that name, hours, address, primary category, menu URL and other public details accurately match the website. If there are temporary public-holiday hours, update GBP accordingly.
- **Structured data testing**: use Google's Rich Results Test on the live homepage; use Schema.org's validator to confirm JSON-LD schema. Valid schema doesn't guarantee Google rich results.
- **Performance**: run PageSpeed Insights for real mobile Core Web Vitals/Lighthouse results; the targets are LCP ≤ 2.5 seconds, INP ≤ 200 ms, CLS ≤ 0.1 at the 75th percentile. These are goals, not measured results from this package.
- **ChatGPT Search**: current `robots.txt` allows `OAI-SearchBot` to crawl public pages; discoverability and recommendations aren't guaranteed.

## Content maintenance

- Update dish descriptions and prices as needed in `menu.html`, then upload the real `menu.pdf` separately to match.
- Change hours consistently in visible HTML, footer, FAQ (if mentioned) and the JSON-LD `openingHoursSpecification` on all pages, and in Google Business Profile.
- Replace photos with the same filenames to avoid broken links; keep WebP and JPG fallbacks consistent.
- Avoid hidden keywords, fabricated reviews, or artificially duplicated suburb pages.
