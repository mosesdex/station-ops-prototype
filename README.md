# Station Management App - Prototypes (white-label)

Two interactive prototypes of a filling station management app:

- **Manager app** (`prototype-manager.html`) - the six-step daily report a station manager files at close: pump meters, tank dips, delivery verification, takings, expenses, review. Works offline.
- **Admin app** (`prototype-admin.html`) - the group view: all stations, exception flags, tank variance trends, margins, price broadcast, evidence trail, spot checks.

**Live:** https://mosesdex.github.io/station-ops-prototype/

## Branding

The company name is not hard-coded. Set it in three ways:

1. Type it into the field on the landing page (persists on that device).
2. Add `?brand=Acme%20Energy` to any page URL to share a pre-branded link.
3. Change the default in the small script at the bottom of each page.

Colours live in the `:root` block of each file (teal `#0D9488`, sky `#0284C7`). The mark is `assets/logo.svg`.

All figures are demonstration data.
