# YC Photography — Portrait photoshoots

The portrait photoshoot website of YC Photography, served by GitHub Pages at
<https://ychinthaluri53651.github.io/photoshoot/>. It shows single-person
photoshoots only: portraits, travel portraits and an outdoor half saree
shoot. Weddings, baby showers, half saree ceremonies and other celebrations
are on the main site, <https://ychinthaluri53651.github.io/ycphotography/>.

- **Static, no build step.** Pages: `index.html`, `thanks.html`,
  `privacy.html`, `404.html`. One stylesheet (`assets/css/site.css`), one
  script (`assets/js/site.js`) and self-hosted fonts. No cookies, tracking
  or third-party requests; the enquiry form posts to FormSubmit.
- **Photos** are watermarked renditions: `assets/img/small` (600 px long
  edge), `thumb` (900 px) and `full` (1600 px). Most are copied from the main
  site and keep its `yc-` names. Photos that are only on this site are named
  `ps-001`, `ps-002` and so on, so they never clash with the main site's, and
  are made with the main site's `tools/add_photos.py` watermark code. Add a
  link for each to the gallery in `index.html` (its `--ar` is width divided
  by height). Never upscale.
- **After changing CSS or JS**, run `python3 tools/stamp_assets.py` so
  browsers fetch the new files.
- `404.html` uses links that start with `/photoshoot/`, because GitHub Pages
  shows it at any missing address. Every other link is relative.
