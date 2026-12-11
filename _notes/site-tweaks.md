# Site tweaks to tackle

Found on 2026-12-10 while building the `/bio` page. Nothing here has been started.
The folder name begins with an underscore, so Jekyll doesn't publish it.

**Setup:** Jekyll site, live at https://www.josiahherfurth.com. Preview with `jekyll serve`.
Josiah makes the commits, so leave changes uncommitted.

## 1. Shrink the images (biggest win)

Instagram visitors now go from `/bio` straight to these pages, mostly on phones.
Many photos are straight from the camera (4000 to 5700px wide).

Image weight per page, measured from a local build. "Upfront" images load immediately;
the rest wait until the visitor scrolls. Project page totals include their "more work" cards.

| Page | Upfront | On scroll |
|---|---|---|
| Hollow Man | 78 MB | 6 MB |
| Lost Boys | 50 MB | 9 MB |
| Sketches | 39 MB | 4 MB |
| Masterworks of Horror | 32 MB | under 1 MB |
| Beyond the Valley | 24 MB | 6 MB |
| Homepage | 22 MB | none |
| Cat in a Horror Game | 19 MB | 3 MB |
| Ministry | 17 MB | none |
| Dreamlocked | 12 MB | 7 MB |
| Chair 01 | 12 MB | 4 MB |
| Doodle Cards | 5 MB | 3 MB |
| About | 5 MB | none |

Largest single files, all under `assets/images/`:

- `cat-game/cat-in-a-horror-game-gameplay.gif`: 16.1 MB, only 600x338
- `hollow-man/hollow-man-bts-12.JPG`: 10.9 MB
- `masterworks/team-photo.JPG`: 10.3 MB
- `ministry/thon-2026.png`: 9.6 MB (a photo saved as PNG)
- `hollow-man/hollow-man-bts-11.JPG`: 8.3 MB
- `masterworks/moh-gameplay.gif`: 7.7 MB, only 800x367
- `lost-boys/lost-boys-sets-1`, `-2`, `-3`, `-5`, `-6` (`.JPG`): 6.5 to 7.7 MB each

Suggested approach:

- [ ] **Confirm the originals are backed up** outside this folder before overwriting anything.
- [ ] Resize photos to about 2000px on the long edge, JPEG quality around 75 to 80.
      Keep the same filenames (including `.JPG` capitals) so no links break.
- [ ] Give the homepage cards smaller copies. `chair-01/perspective-1.jpg` (5760px) and
      `masterworks/moh-poster.jpg` (4200px) are used as card thumbnails.
- [ ] Replace the two GIFs with short muted looping MP4s. The Cat GIF is a `banner_image`,
      so `_layouts/project.html` needs to support a video there.
      The Masterworks GIF is in a gallery slider, so `_includes/gallery-slider.html` does too.
      `_pages/ministry.md` already has a video banner to copy from.
- [ ] Convert `thon-2026.png` to JPEG and update its link in `_pages/ministry.md`.
- [ ] Add `loading="lazy"` to the images in `_includes/portfolio-section.html`,
      `_includes/gallery-grid.html` and `_includes/gallery-slider.html`.

Watch out for: the homepage grid is positioned by Shuffle.js (`assets/js/script.js`), which
measures image heights. Lazy images need `width`/`height` or a fixed `aspect-ratio`, or the
cards may overlap. Test the filters and the sliders afterwards.

Resizing makes the site faster but won't shrink the repo, because git keeps the old versions.

## 2. Update the old tagline in the site description

- [ ] In `_data/settings.yml`, `description` still says
      "Creator of Spaces, Stories, & Games for People."
      The current tagline is `hero-subtitle` in the same file:
      "a storyteller building worlds in film, games, and spaces."

Google can show this text in search results for every page without its own description.
Suggested: "Josiah Herfurth is a storyteller building worlds in film, games, and spaces."

## 3. Redirect the old project links

Both return a 404 on the live site, and the old bio.site page links to them:

- [ ] `/spaces/chair-01` should go to `/chair-01/`
- [ ] `/games/robodog` should go to `/robodog/`

Either use the `jekyll-redirect-from` plugin (add it to `Gemfile` and `_config.yml`, then add
`redirect_from` to each project), or add two small HTML pages that forward visitors.
Other projects may have had `/spaces/`, `/games/` or similar addresses too. Ask Josiah, or check git history.

## 4. Add link previews to every page

- [ ] `_includes/head.html` has no Open Graph tags, so links shared in messages and social
      apps can look plain. Add title, description, URL and image.

`_layouts/bio.html` has a working set to copy. For project pages, use `page.image`, with a
default image for pages that don't have one. Some `image` values are full URLs
(`how-did-we-get-here.md` uses a YouTube thumbnail), so handle both kinds. Do this after
the image resizing, since preview images should be small.

## 5. Make the filter bar's "All" label consistent

The homepage filter bar exists twice, and the last button is worded differently in each:

- [ ] `_includes/portfolio-section.html` (the bar above the project grid) says "Show All"
- [ ] `_includes/header.html` (the bar that docks in the navbar on desktop as you scroll) says "All"

Ask Josiah which wording to use, then change both the visible text and the `data-text` value
on that button. `data-text` reserves space for the bold version, so the two need to match.
CSS makes the labels uppercase, so they show as "SHOW ALL" and "ALL". Check that the longer
label still fits in the navbar at about 992px wide.

## Smaller extras (optional)

- [ ] `/about/` returns a 404, while `/about` works. Setting `permalink: /about/` in the page's
      front matter makes both work, as `/bio/` and the project pages already do. `/ministry` is set up the same way and probably has the same problem.
- [ ] The footer email is plain text. Making it a `mailto:` link would let people tap it.
- [ ] `_includes/head.html` sets `maximum-scale=1`, which can stop visitors pinching to zoom.

## Already decided, so leave as is

- The Instagram icon stays on `/bio` only, not in the footer.
- No logo or navbar on `/bio`. The "View Full Website" button does that job.
