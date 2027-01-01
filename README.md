# David Jeehwan Lee: personal site

A static site for GitHub Pages: plain HTML pages and one stylesheet, no build step.

| Page | File |
| --- | --- |
| About: bio, news, research figure, publications | `index.html` |
| Projects | `projects.html` |
| One page per project | `project/cdc.html`, `pact`, `uoct`, `tapeout`, `iongel`, `soc`, `co2`, `tinyml` |
| CV (page images and PDF) | `cv.html` |
| Not found | `404.html` |

Shared files: `assets/site.css` (all styles), `assets/fonts/` (Inter Tight), `assets/favicon.svg`.
`.nojekyll` tells GitHub Pages to serve the files as they are, without a Jekyll build.

## Images
- `images/*.png|jpg|PNG`: the original figures and photos, unchanged.
- `images/research-map.svg`: the research foundation and vision figure. The About page shows the same
  figure inline, with each project linked; the file is what "Open full size" opens.
- `images/diagrams/*.svg`: the PACT, ion-gel, µOCT and SoC diagrams as standalone SVG files.
- `images/thumbs/`: the pictures on the Projects cards (`card-*.webp`) and in the publication list (`pub-*.webp`),
  taken from the Research Foundation slide at full resolution. To change one, replace the file and keep its name.
- `images/web/`: web-sized copies of multi-megabyte photos. Pages show these and link to the originals.
- `images/logos/mark-*.png`: the small logo marks in the bio.
- `images/co2-detection.png`, `images/tinyml-trigger-tuning.png`: result charts for the CO₂ and wake-word pages.

GitHub Pages file names are case-sensitive: `images/soc-cdma.PNG` and `images/soc-cdma.png` are different files.

## Editing
- Edit text directly in the HTML. Every page starts with the same left column (name, menu, links);
  if you change it, change it in each file.
- News: in `index.html`, inside `<details class="news">`. The newest item is in `<summary>`, the rest in the list.
  When you add one, move the previous newest item into the list.
- Publications: the `<ol class="pubs">` list in `index.html`.
- A new project: copy a file in `project/`, replace its text and figures, add a card to `projects.html`
  (copy one `<a class="card">` block), and update the Previous / Next links at the bottom of its neighbors.
- The research figure exists twice: inline in `index.html` and as `images/research-map.svg`. Change both.
- CV: replace `cv.pdf`, `cv-1.PNG` and `cv-2.PNG`, keeping the names (uppercase `.PNG`).

## Old links
Links into the old one-page site, such as `/#pact` or `/#cdc`, are sent to the matching project page by a
short script at the top of `index.html`.

## Not used by the new pages
Safe to delete if you want a smaller repository: `images/about.JPG` (4.6 MB), `images/tinyml-mae.png`,
and the full-size logos in `images/logos/` (`kaist-ee.png`, `impact-lab.png`, `ioel.png`, `kaist-aipim.png`,
`nnfc.png`, `mgh-hms.png` at 4.7 MB). The `mark-*.png` files are the ones in use.

Fonts and icons: see `assets/CREDITS.md`.
