# Tilereflow: Old Algorithms, New Layout Engine — Script-Agnostic, OCR-Free Reflow of IIIF Page Images in the Browser

> Arbeidsutkast til DH2027 Galway. Frist: 30.11.2026 AoE (= tirsdag 1.12. kl. 12:59 norsk tid). Før innsending:
> sjekk ordgrense, krav om anonymisering, malen i innsendingssystemet og grensen for antall bidrag per person.
> Navn: *Tilereflow* (også skrevet *Tile Reflow*); ga ingen Google-treff 28.11.2026.
> Repo og demo er publisert: github.com/Yoonsen/Tilereflow og yoonsen.github.io/Tilereflow (v1.15.1 per 30.11.2026).
> Ingen navn eller personopplysninger om testbrukere skal inn i teksten.
> Tall i teksten er målt (se `TODO.md` i Tilereflow); ikke legg til tall som ikke er målt.

**Submission type:** Poster (DH2027 Galway)
**Author:** Lars G. Bagøien Johnsen, National Library of Norway, Research Department
**Repository / Demo:** https://github.com/Yoonsen/Tilereflow · https://yoonsen.github.io/Tilereflow/

---

## Abstract (≈ 750 ord)

Digitised books, newspapers and manuscripts are mostly published as page images, often through IIIF. On a
phone, reading such a page means pinching and scrolling sideways line by line; for readers with low vision it often
means not reading at all. WCAG Success Criterion 1.4.10 (Reflow) asks that content be usable at 320 CSS pixels
without scrolling in two directions, yet page images are treated as exempt. Readers with low vision are
not exempt. The usual remedy is OCR-based text, but OCR fails or lacks training data exactly where heritage material
is most interesting: blackletter, worn type, unusual layouts, historical orthography, handwriting and mathematics. In-copyright material is often shown only as page images, with the text withheld.

We present **Tilereflow**, a script-agnostic reader that reflows page images in the browser *without recognising
any characters*. It combines well-established document-image techniques with the layout engine every browser
already has. A first level of recursive XY-cut (Nagy & Seth, 1984) splits the page into text blocks: empty gutters
and dark strips separate columns or the two pages of an opening, and rows that cross a gutter
become full-width blocks. Within each block, lines, baselines and word gaps are found from projection profiles over
an adaptively thresholded page (integral-image normalisation and Otsu thresholding); where handwriting leaves no
empty rows, the line pitch is found by autocorrelation. Each word is cut out as an image tile, levelled against a
locally fitted baseline and optionally vectorised (marching squares with Chaikin smoothing) so that it stays sharp
at 300–400 % magnification. HTML/CSS flexbox then wraps the tiles to any width and zoom, as Breuel et al.
did with word images in "Paper to PDA". No tile is ever wider than the screen. End-of-line hyphens are detected geometrically, including double blackletter hyphens, and
stitched back together. Because nothing is transcribed, nothing can be mistranscribed, and no text copy is made: tiles are cut in the
browser from images served under the provider's own access control. Two-column PDFs, a familiar problem for
text-extraction reflow, keep their reading order as separate blocks, and formulas survive as images.

The tool runs entirely client-side as static HTML, CSS and JavaScript. It reads IIIF Presentation 2 and 3 from any
provider that allows cross-origin requests – the public-domain books of the National Library of Norway and, as an
example of another provider, a manuscript receipt book from Wellcome Collection – as well as PDFs, including
two-column articles. A single slider moves from the original page image to cleaned,
recoloured text. The page remains the unit of reading:
one scrolls freely within it, and a new drag past its end turns the page. A reading list remembers page and
appearance per book, since an eighteenth-century blackletter book rarely wants the same settings as a modern
paperback; nothing leaves the browser. We address two groups with the same need: readers with low vision, and
sighted readers who want to avoid sideways scrolling on mobile devices.

We report reproducible measures on five public-domain books (antiqua, italic and blackletter). Across 386
line breaks on 17 pages, fitting the baseline in overlapping windows along each line, rather than per word, reduced
visibly misaligned word pairs (≥ 3 px) at line breaks from 18.4 % to 10.9 %, the noise level within a line. Hyphen
stitching produced no false joins after constraining hyphens to the middle of the x-height band. Block detection
left all 23 tested single-column book pages intact while splitting two-column pages and manuscript openings.

Our second contribution concerns the code rather than the algorithm. The repository is designed to be **adapted
by a researcher's own AI coding agent**. A single, tool-neutral instruction file (`AGENTS.md`) describes the
architecture, test pages, release routine and a hand-over protocol for work interrupted mid-task; console helpers
and a regression set let an agent measure its own changes. Everything a local variant usually changes – name,
appearance and the shelves of books and manuscripts with their IIIF sources – lives in one configuration file. The
reader was itself developed this way in one week, from prototype to public release. We argue that such "agent-ready" repositories lower the threshold for adapting digital
humanities tools to new collections, scripts or layouts.

The poster shows the pipeline, before-and-after comparisons, a live mobile demonstration, and an agent adapting the
reader to a new manuscript collection. Next steps
are figures and tables as image tiles, line finding that follows slanted and curved handwriting, and word
spotting by example: tapping a word to find similar words without OCR.

**Keywords:** document image reflow, script-agnostic, IIIF, accessibility, WCAG, low vision, OCR-free, layout
analysis, research software, AI coding agents

---

## References

- Bradley, D., & Roth, G. (2007). Adaptive thresholding using the integral image. *Journal of Graphics Tools*,
  12(2), 13–21.
- Breuel, T. M., Janssen, W. C., Popat, K., & Baird, H. S. (2002). Paper to PDA. *Proceedings of the 16th
  International Conference on Pattern Recognition (ICPR 2002)*, Vol. 1, 476–479.
- Chaikin, G. M. (1974). An algorithm for high-speed curve generation. *Computer Graphics and Image Processing*,
  3(4), 346–349.
- IIIF Consortium. (2020). *IIIF Image API 3.0* & *IIIF Presentation API 3.0*. https://iiif.io/api/
- Lorensen, W. E., & Cline, H. E. (1987). Marching cubes: A high resolution 3D surface construction algorithm.
  *ACM SIGGRAPH Computer Graphics*, 21(4), 163–169.
- Nagy, G., & Seth, S. (1984). Hierarchical representation of optically scanned documents. *Proceedings of the
  7th International Conference on Pattern Recognition (ICPR 1984)*, 347–349.
- Otsu, N. (1979). A threshold selection method from gray-level histograms. *IEEE Transactions on Systems, Man,
  and Cybernetics*, 9(1), 62–66.
- W3C. (2023). *Web Content Accessibility Guidelines (WCAG) 2.2: Understanding Success Criterion 1.4.10 Reflow*.
  https://www.w3.org/WAI/WCAG22/Understanding/reflow.html

---

## Plan for selve posteren

- **Venstre:** problemet (kniping og sideveis skrolling, svaksynte, WCAG 1.4.10) og to målgrupper.
- **Midten:** pipeline (blokker/XY-cut → terskel → linjer/grunnlinje → ord → vektor → CSS-flyt) med
  før/etter-bilder fra *Sult*, frakturboken og manuskriptoppslaget.
- **Høyre:** «agent-ready repo» – utdrag av AGENTS.md og config.js, tidslinje over én uke med versjoner,
  tilpasningseksempel (manuskript).
- **QR-kode** til live-demo (GitHub Pages) og repo.

## Gjør før innsending

- [ ] Sjekk ordgrense i innsendingssystemet (abstractet er nå ca. 750 ord uten tittel, nøkkelord og referanser).
- [ ] Bekreft referansene (sidetall og årganger er fra Lars' versjon; sjekk særlig «Paper to PDA» og Nagy & Seth).
- [ ] Les gjennom påstandene mot appen slik den er (v1.15.1): PDF med to spalter, leseliste med innstillinger per bok,
      bladning ved å dra forbi sidens slutt.
- [ ] Kort brukertest med svaksynt leser (uten personopplysninger i teksten) – eller behold bare målgruppen.
- [ ] Tidsmålt tilpasningsdemo med agent, eller formuler den som planlagt arbeid.
- [x] `Yoonsen/Tilereflow` er opprettet, pushet og publisert med GitHub Pages.
