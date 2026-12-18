# a51.io

A51's site: static pages served by GitHub Pages from `main`, no build step.

## FOCUSQUARE in English and German

FOCUSQUARE's page and its two legal pages are in the two languages the app
speaks (`supportedLocales` in the app's `lib/main.dart`; `assets/translations/de.json`):

| | English | German |
|---|---|---|
| home | `FOCUSQUARE/` | `FOCUSQUARE/de/` |
| privacy | `FOCUSQUARE/privacy.html` | `FOCUSQUARE/de/datenschutz.html` |
| deletion | `FOCUSQUARE/data_deletion.html` | `FOCUSQUARE/de/datenloeschung.html` |

The slugs and the rest follow vivevo.net. Every page carries `hreflang`
alternates for `en`, `de` and `x-default` (the English page), `og:locale`
with the other language as `og:locale:alternate`, and an EN / DE switcher in
its header (`.top .langs`, in the home page's own style block and in
`legal.css`). `sitemap.xml` lists all six with the same alternates. The
German pages use Apple's and Google's German store badges
(`FOCUSQUARE/img/badge-*-de.*`, the same files as vivevo.net's), Play links
with `&hl=de`, and the app's German feature graphic as their link preview
(`FOCUSQUARE/img/og-de.png`).

The German follows the app's own: *du*, ß, „Ein Fingertipp. Voller Fokus.“,
and "Squares" for the presets, as the German store listing says. Neither
legal page says which language prevails.

**Keeping them in step.** A change to an English page is a change to its
German page in the same commit: the same facts, the same version numbers,
and on the legal pages the same date, written the German way
(`Last updated: 16 November 2026` ↔ `Stand: 16. November 2026`). Then set
both pages' `<lastmod>` in `sitemap.xml` to the day of the change. A new
page needs a German slug, the alternates on both versions, the switcher,
and its two entries in the sitemap.
