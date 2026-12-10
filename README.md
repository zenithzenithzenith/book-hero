# Foliom — book marquee

**Live demo:** https://zenithzenithzenith.github.io/book-hero/

A single-page bookshop teaser. Nine covers are extruded into 3D books — each
built from stacked CSS page layers between a back and front cover, with a skewed
hinge — and then arranged along a looping marquee that slides behind an
oversized serif wordmark. Category pills and a nav sit on top.

No framework, no build step, no network requests: the whole thing is one HTML
file plus local assets.

Foliom is a fictional bookshop. All 24 titles and author names are invented for
this demo, and the nine covers were generated for it — none of them belongs to a
real book.

## Run

Double-click `index.html`, or serve the folder with any static server.

## Structure

| Path | Contents |
| --- | --- |
| `index.html` | markup, CSS, the book-building and marquee logic |
| `book-assets/img/` | the nine cover placeholders |
| `book-assets/fonts/` | Instrument Serif + OFL license text |

## How the books are built

Each book is a `<div>` with `pageCount + 1` page layers spaced by `PAGE_STEP`
and offset by `PAGE_INSET`, plus a hinge rotated `30deg` so the pages read as
thickness rather than as a flat card. The track duplicates the book list once
and translates by 50% so the loop has no seam.

## Fonts

Instrument Serif (SIL OFL 1.1). The display face was originally *Lawrence W00
Regular* — a commercial Fenotype typeface licensed per domain, which may not be
redistributed in a public repository — so it was swapped for this OFL family.

## License

Code is MIT — see [LICENSE](LICENSE).

The cover artwork and font carry their own terms, described in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). The covers are placeholders for
fictional titles; don't reuse them as real book art.
