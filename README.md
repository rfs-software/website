# www.rfs-software.com

Website of **RFS Software**, a division of RFS Group LLC (a Georgia limited liability company based in Alpharetta, Georgia).

Plain static HTML and CSS: no build step, no cookies, no analytics, nothing loaded from third parties.

| File | What it is |
| --- | --- |
| `index.html` | Home: custom software services, clients, delivery process, SAP expertise, about and founder, contact |
| `legal.html` | Company information (legal name, form, state, location, email) |
| `privacy.html` | Privacy Policy |
| `terms.html` | Terms of Use (Georgia law, Fulton County venue) |
| `404.html` | Not-found page |
| `styles.css` | All styles (light and dark mode), colors taken from the logo |
| `assets/rfs-logo-on-dark.svg` | Logo lockup for dark backgrounds (header, footer, 404) |
| `assets/rfs-logo-on-light.svg` | Logo lockup for light backgrounds |
| `assets/rfs-logo-card.svg` | Logo on its navy rounded card |
| `assets/rfs-mark.svg`, `favicon.svg` | Radar mark only |
| `assets/og-image.png` | Social link preview (1200×630), the card logo on a light background |
| `CNAME` | Custom domain for GitHub Pages (`www.rfs-software.com`) |

## Edit and publish

Edit the HTML, then push to `main`. GitHub Pages publishes it within a minute or two.

```bash
git commit -am "Update site text" && git push
```

The header and footer are repeated in each page: change them in all four HTML files.
When the Privacy Policy or Terms change, update their "Effective date" line.

## Hosting

GitHub Pages (free), repository `rfs-software/website`, branch `main`, folder `/`.
HTTPS certificate is issued by GitHub automatically.

## DNS (GoDaddy, zone rfs-software.com)

| Type | Name | Value |
| --- | --- | --- |
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | rfs-software.github.io |
| TXT | _github-pages-challenge-rfs-software | (value from GitHub org settings, Pages, verified domains) |

Leave the Microsoft 365 email records (MX, autodiscover, SPF/TXT) as they are.

## Logo

The logo files come from the brand master in Google Drive (`My Drive/RFS Brand/`).
The "RFS" and "Software" wordmark is set in Teko (SIL Open Font License) and has
been converted to vector outlines, so the site loads no web font. To change the
wordmark, edit the brand master and regenerate the outlines; do not add a Google
Fonts link, because the Privacy Policy says the site makes no third-party requests.

The social link preview (`assets/og-image.png`, used by `og:image` on every page)
is the card logo centred on a #e7ecf2 background at 1200×630. Social networks do not
accept SVG previews, so after changing the card logo, re-render the PNG, for example
with headless Chrome (`--headless=new --window-size=1200,630 --screenshot`) on a page
that shows `assets/rfs-logo-card.svg` at 600×400 in the middle.
