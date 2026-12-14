# Drawings

The PicklesToys plate: the parts of the website and how a change travels from the repository to a reader, drawn in the manner of an antique patent drawing. The standard is in `constitution/DOCUMENTATION.md`, "Drawings". For the precise picture, see `docs/ARCHITECTURE.md`.

![Plate: the site's three files on a shelf, passing the test gate and the deploy workflow to the host and on to the reader](plate.svg)

A decorative plate. It is not a patent or a patent application.

## Key

One row per reference numeral on the plate. Numerals go up in twos so a part can be added later without renumbering.

| No. | Part |
| --- | --- |
| 10 | The page: structure and content (`site/index.html`) |
| 12 | The style sheet: the design system, with its light and dark colors (`site/styles.css`) |
| 14 | The script: theme toggle, scroll reveal, scrollspy, and footer year. The page reads without it (`site/app.js`) |
| 16 | The image tools, which make the favicon, the social card, and the background pattern (`tools/make_favicon.py`, `tools/make_og_image.py`, `tools/make_pattern.py`) |
| 18 | The test gate: the suite that must pass before anything is published (`tests/test_site.sh`) |
| 20 | The deploy workflow, which runs on every push to `main` and carries `site/` to the host (`.github/workflows/deploy-pages.yml`) |
| 22 | The host: GitHub Pages, which serves the files exactly as committed |
| 24 | The reader's browser |
| 26 | The offline copy: one self-contained file kept outside `site/`, so it is not published (`demo.html`) |

Left off the plate: the custom domain, the crawler files (`robots.txt`, `sitemap.xml`), and any shop, because nothing is for sale and no shop is built.

## How it is made

`plate.svg` is drawn by hand as SVG: there is no generator in this repository. It loads no external fonts, images, or scripts. When a part the plate shows is added, removed, or renamed, edit the figure and the key in the same change.

```bash
bash constitution/scripts/check_drawings.sh .
```

## Drawing set

None. This repository is the workshop's website and holds no CAD and no physical design. If toy designs are ever kept here, the constitution asks for a dimensioned drawing set generated from their CAD; add it here then.
