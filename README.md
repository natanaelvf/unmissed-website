# unmissed.info website

Static site (no build). English at `/` (`index.html`, `privacy.html`), Finnish at `/fi/` (`index.html`, `tietosuoja.html`). Shared `styles.css`, `assets/`, `CNAME`. Keep both languages in sync when editing.

## Fill in business details

Placeholders are shown highlighted in red until replaced. Replace all at once (Git Bash / Linux / macOS):

```sh
# from repo root
sed -i \
  -e 's|__COMPANY_NAME__|Example Oy|g' \
  -e 's|__BUSINESS_ID__|1234567-8|g' \
  -e 's|__ADDRESS__|Street 1, 00100 Helsinki, Finland|g' \
  -e 's|__EMAIL__|info@unmissed.info|g' \
  -e 's|__PHONE__|+358 ...|g' \
  index.html privacy.html fi/index.html fi/tietosuoja.html
grep -n '__' index.html privacy.html fi/index.html fi/tietosuoja.html   # must print nothing
```

Then remove the `todo` highlight: `sed -i 's|<span class="todo">\([^<]*\)</span>|\1|g' index.html privacy.html fi/index.html fi/tietosuoja.html`.

## Preview

`python3 -m http.server 8000` then open http://localhost:8000.

## Hidden until details exist

The company section (index.html, fi/index.html), the footer company line and the Controller section (privacy.html, fi/tietosuoja.html) are wrapped in `<!-- HIDDEN ... -->` comments. After filling placeholders, remove those comment wrappers, then remove the wrappers.

Cache: GitHub Pages caches files ~10 min. After changing `styles.css`, bump the `?v=` value in all four HTML files.
