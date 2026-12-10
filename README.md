# www.rfs-software.com

Website of **RFS Software**, a division of RFS Group LLC (a Georgia limited liability company based in Alpharetta, Georgia).

Plain static HTML and CSS: no build step, no cookies, no analytics, nothing loaded from third parties.

| File | What it is |
| --- | --- |
| `index.html` | Home: services, how we work, about, contact |
| `legal.html` | Company information (legal name, form, state, location, email) |
| `privacy.html` | Privacy Policy |
| `terms.html` | Terms of Use (Georgia law, Fulton County venue) |
| `404.html` | Not-found page |
| `styles.css` | All styles (light and dark mode) |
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
