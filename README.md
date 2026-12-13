# unmissed.info website

Static site (no build). Files: `index.html`, `privacy.html`, `styles.css`, `assets/`, `CNAME`.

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
  index.html privacy.html
grep -n '__' index.html privacy.html   # must print nothing
```

Then remove the `todo` highlight: `sed -i 's|<span class="todo">\([^<]*\)</span>|\1|g' index.html privacy.html`.

## Preview

`python3 -m http.server 8000` then open http://localhost:8000.

## Hidden until details exist

The Contact section (index.html), the footer company line and the Controller section (privacy.html) are wrapped in `<!-- HIDDEN ... -->` comments. After filling placeholders, remove those comment wrappers, restore the `Contact` nav link / `Contact us` button, and the rights-section email in privacy.html.
