# 4T-LINK

A URL risk analyzer that runs entirely in your browser. Paste a link and get a score with the reasons behind it: phishing wording, brand look-alikes, IP hosts, Punycode, risky extensions, embedded redirects and more. It never visits the link and sends nothing anywhere.

Live demo: https://devabdelfatah.github.io/4T-LINK/ (Arabic) and https://devabdelfatah.github.io/4T-LINK/en/ (English)

![4T-LINK analyzing a suspicious URL](4t-link-demo.png)

## What it does

- Validates the input and blocks dangerous protocols (`javascript:`, `data:`, `file:` and similar).
- Scores a URL from 0 to 100 using 25+ fixed structural rules, and lists every indicator with an explanation.
- Detects brand impersonation (for example `paypa1`) with digit-for-letter normalization and edit distance.
- Flags IP hosts, Punycode domains, unusual ports, link shorteners, commonly abused extensions, very long links, double file extensions, embedded redirect parameters and encoded values.
- Bulk mode: up to 20 links at once, exported as CSV.
- Exports a single report as copied text, TXT or JSON.
- Keeps the last 10 scans in your browser only (localStorage). You can clear it.

## Languages

Fully Arabic and English, with a language switch that is remembered between visits. Arabic is right to left (`lang` and `dir` are set on each page). Both languages are separate static pages so search engines can index them, linked with `hreflang`.

## Limits

This is heuristic, structural analysis. It does not query threat-intelligence databases, does not follow redirects and cannot confirm that a link is safe. Results can be false positives or false negatives. Treat the score as a prompt to verify the source of a link, not as a verdict.

## Run it locally

No build step is needed to use it. Open `index.html` (Arabic) or `en/index.html` (English) in a browser.

## Files

- `index.html`: Arabic page. `en/index.html`: English page.
- `sitemap.xml`, `robots.txt`, `og.png`, `favicon.svg`: SEO and sharing assets.

## Tech

Plain HTML, CSS and JavaScript with no framework and no backend. The Cairo font is loaded from Google Fonts.

## Related

- 4T-LINK-AI: https://github.com/DevAbdelfatah/4T-LINK-AI
- 4T-RECON, a Python CLI for DNS, TLS and HTTP audits: https://github.com/DevAbdelfatah/4T-RECON

## License

MIT. See `LICENSE`.
