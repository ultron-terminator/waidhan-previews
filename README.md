# Waidhan business previews

Static, no-build-step mobile preview pages for four Waidhan businesses.

## URLs
- `https://ultron-terminator.github.io/waidhan-previews/`
- `rajeshwari.html`, `kasbah.html`, `mangalam.html`, `bs-enterprises.html`
- Override owner numbers with `?wa=919876543210` and `?tel=919876543210`.
- `?demo=0` hides demo-only elements; `?reset=1` clears saved overrides.

## Edit configuration
Open the required HTML file on github.com, choose Edit, and edit the `SITE_CONFIG` object in the first script in `<head>`. Commit directly to `main`.

## Hide the ribbon
Set `demo.ribbon` to `false` in `SITE_CONFIG`, or append `?demo=0` to a preview URL.

All pages are standalone HTML. Google Fonts are the only external page dependency; the launcher uses system fonts.
