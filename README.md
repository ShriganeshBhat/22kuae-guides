# 22kuae.com guides

Guides published on https://22kuae.com/guides/. The website reads `guides.json` from this repository about every hour and publishes any valid guide in it. Removing a guide from the file removes it from the site.

Each entry in `guides.json`:

| Field | Notes |
| --- | --- |
| slug | lowercase words joined by hyphens, e.g. `gold-coins-vs-bars-dubai`. Becomes /guide/<slug>/ |
| crumb | short breadcrumb label |
| title | page title (shown in Google), under 65 characters |
| h1 | on-page heading |
| description | meta description, under 155 characters |
| short | one-line summary for the guides list |
| html | article body: only p, h2, h3, ul, ol, li, a, b, i, table, thead, tbody, tr, th, td. No scripts, images, styles or inline event handlers. Must end with `<h2>Sources</h2><ul class="sources">…</ul>` |
| faq | array of [question, answer] pairs, at least 2 |

Guides that fail validation are skipped, not published.
