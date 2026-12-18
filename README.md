# getryder-site

Static "coming soon" page for https://getryder.app, hosted on GitHub Pages (custom domain via `CNAME`).
No build step: edit `index.html` and push to `main`.

## Policy versions

`/privacy/` and `/terms/` are the stable current links. Before changing either
document, add a new static snapshot at `/<document>/versions/<version>/` and
update the current page and its version link in the same PR. Keep every
published snapshot accessible and preserve its text and URL. Check the Hebrew
page and navigation on mobile before publishing. Once the website is live,
configure the exact version, summary and action in Ryder's Supabase registry.
The archive pages use noindex to keep the current documents prominent in
search while allowing anyone with a version link to read it.
