# Foliom — book marquee

**Live demo:** https://zenithzenithzenith.github.io/book-hero/

A single-page bookshop teaser. Twenty-four illustrated books run across a
looping marquee in front of an oversized serif wordmark. Category pills and a
nav sit on top.

No framework, no build step, no network requests: the whole thing is one HTML
file plus local assets.

Foliom is a fictional bookshop. All 24 titles and author names are invented for
this demo, and the covers were created for it — none of them belongs to a
real book.

## Run

Double-click `index.html`, or serve the folder with any static server.

## Structure

| Path | Contents |
| --- | --- |
| `index.html` | markup, CSS, the book-building and marquee logic |
| `book-assets/img/` | the 24 illustrated covers |
| `book-assets/fonts/` | Instrument Serif + OFL license text |

## How the books are built

The front and back covers are skewed by 30 degrees. Two CSS surfaces show the
top and fore-edge of the paper block, and the page count determines its
thickness. The track repeats the book list across the viewport and moves one
full list per 108-second cycle. Hovering pauses the track and lifts the book
within its shelf depth. The track resumes as soon as the book starts to return.

## Fonts

Instrument Serif (SIL OFL 1.1). The display face was originally *Lawrence W00
Regular* — a commercial Fenotype typeface licensed per domain, which may not be
redistributed in a public repository — so it was swapped for this OFL family.

## License

Code is MIT — see [LICENSE](LICENSE).

The cover artwork and font carry their own terms, described in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md). The covers are placeholders for
fictional titles; don't reuse them as real book art.
