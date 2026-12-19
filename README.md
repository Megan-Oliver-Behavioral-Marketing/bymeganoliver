# By Megan Oliver

Static professional portfolio and editorial website. All pages are self-contained HTML with shared CSS. No JavaScript is required.

## Preview locally
Run `python3 -m http.server 8000` in the repository and open http://localhost:8000/.

## Site structure
- `index.html` — home
- `work/` — case studies and professional experience
- `perspectives/` — cultural and marketing perspectives
- `research/` — frameworks and articles
- `about/`, `contact/`, `archive/` — biography, contact and article archive
- `assets/` — stylesheet
- `robots.txt`, `sitemap.xml` — production crawl settings

## Before launch
1. Review all proposed bylined articles. Draft article pages are intentionally marked noindex and excluded from the sitemap. For approved articles, remove the editorial draft label and noindex meta tag and add their canonical URLs to sitemap.xml. Check corresponding listing cards.
2. Approve case study details and scope, confirm which results can be shared, and add verified outcomes only.
3. Provide a professional headshot and original event/cultural photography with captions and rights confirmed. Current graphic panels are text-based, not fabricated personal photography.
4. Provide the preferred public email and LinkedIn URL, plus an approved resume if a download is desired. Instagram is linked now; no email address or contact form backend is assumed.
5. Enable static hosting (e.g. GitHub Pages) and configure the custom domain bymeganoliver.com, HTTPS and DNS. Canonicals and sitemap already target that intended domain. Do not deploy until content is approved.
6. Verify production links, metadata, Search Console ownership and mobile presentation after DNS is active.
