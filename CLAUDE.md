# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

`AGENTS.md` is a copy of this file for Codex. When you change one, make the same change in the other.

Jekyll builds this file into a public page (`/CLAUDE/`), and it runs Liquid on it. Do not write Liquid tags or output markers (the curly-brace syntax) anywhere in this file, even inside code blocks: an invalid tag would break the site build.

## About This Site

Matthew Jacob's personal website: a single page listing his research papers. Built on the Minimal Mistakes Jekyll theme (v4.27.2), hosted on GitHub Pages at https://matthewjacob.github.io/.

The site is deliberately minimal. Keep additions clean and easy to scan.

## Build & Development Commands

```bash
# Install dependencies
bundle install

# Run local development server (detached) at http://127.0.0.1:4000
export LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 PATH="$HOME/.rbenv/bin:/opt/homebrew/bin:$PATH" && eval "$(rbenv init -)" && bundle exec jekyll serve --detach > /tmp/jekyll-serve.log 2>&1 < /dev/null

# Rebuild after each edit (the detached server serves whatever is in _site)
export LANG=en_US.UTF-8 LC_ALL=en_US.UTF-8 PATH="$HOME/.rbenv/bin:/opt/homebrew/bin:$PATH" && eval "$(rbenv init -)" && bundle exec jekyll build

# Stop the server
pkill -f "jekyll serve"

# Minify JavaScript (after editing assets/js/_main.js)
bundle exec rake js
```

After any change, rebuild so the user can verify at **http://127.0.0.1:4000** before pushing.

Things that go wrong with the preview server:

- **The UTF-8 locale is required.** Without `LANG`/`LC_ALL`, the Sass build fails with `Invalid US-ASCII character "\xE2"`.
- **Send the detached server's output to a file**, as above. Piping it (for example into `tail`) never returns, because the server keeps the pipe open, and killing the stuck command kills the server too. The PID is in the log file.
- **A detached server does not auto-regenerate.** Run `jekyll build` after each edit. That also picks up `_config.yml` changes, so no restart is needed.

JavaScript for the theme is authored in `assets/js/_main.js` and built to `assets/js/main.min.js`; run `rake js` after changing it. The page's own script (abstract toggles, open-in-new-tab) is inline at the bottom of `_pages/research.md` and needs no build step.

## Architecture

The site is one page on top of the Minimal Mistakes theme:

- **`_pages/research.md` is the whole site.** It is served at `/` (`permalink: /`), and `/research/` redirects to it through `redirect_from` (the `jekyll-redirect-from` plugin, enabled in `_config.yml`). Its `classes` list adds a `papers` class to the body, which the paper-entry styles are scoped to.
- **`_pages/index.md`** is the former home page, kept but not built (`published: false`). To bring it back, delete that line and set the permalink in `research.md` back to `/research/`.
- **`_config.yml`** holds the site title and description, the sidebar author block (name, photo, and the Email, Google Scholar and LinkedIn links; Twitter, GitHub and Bluesky are commented out), analytics, plugins, and the theme skin (`air`). The site `title` must stay set: `research.md` has no page title, so the browser tab title comes from it.
- **`_data/navigation.yml`** has every entry commented out (Home, Research, CV, Sitemap). The top bar itself is hidden by a `.masthead` rule in `main.scss`. To bring navigation back, undo both.
- **`assets/files/`** holds the paper PDFs. `matthew_jacob_cv.pdf` is still there and reachable by URL, but nothing links to it.
- **`assets/css/main.scss`** imports the theme and then adds every custom style:
  - larger sidebar photo (200px, 110px below the desktop breakpoint), hidden heading permalink anchors, sidebar opacity fix
  - `.section-label` (the blue uppercase section headings) and `.section-header`
  - paper title links in the text colour with no underline
  - `.abstract-block` and `.abstract-toggle` (the expandable abstracts)
  - `.masthead` hidden
  - a "Single-page layout polish" block: reading column capped at `$reading-width` (36rem) with the sidebar and column centred, a plain grey footer, tighter paper entries with a grey byline, 14px small text on phones, and a below-desktop sidebar layout (photo on the left, name and links beside it) that replaces the theme's "Follow" dropdown
- **`_layouts/`, `_includes/`, `_sass/`** are Minimal Mistakes theme files; avoid modifying them unless necessary. All customisation so far lives in the files above.
- The root `index.html` is a theme leftover (`layout: home`) that also maps to `/`. The research page is what actually gets built there, checked locally and on the live site.

The `docs/` and `test/` directories contain theme demo/test content and are not part of the live site.

### Adding or editing a paper

Copy an existing entry in `_pages/research.md` and change it; the first entry is a complete example. Each entry is, in order:

1. The bold title, linking to SSRN or the journal page (or to the PDF if there is no such page), then `<br/>`.
2. A `<small>` byline with co-authors, venue and year. The CSS greys the first `<small>` after the title, so keep the byline in that position.
3. A `<small>` line with the Abstract `<button class="abstract-toggle">` and the PDF link. The button's `aria-controls` and its `onclick="visib('ID', this)"` must both use the id of the abstract div.
4. Optional `<small>` lines for media coverage and awards. Keep them to one line each; the column is narrow and long lines wrap.
5. The abstract in `<div id="ID" class="abstract-block" style="display: none;">`.
6. Link reference definitions (the PDF one uses the Liquid `link` tag, as in the existing entries), then the spacer `<div>`.

Put the PDF in `assets/files/`. Section headings are `<h2 class="section-label">`. PDFs and links to other sites open in a new tab automatically (the inline script handles it), so links need no extra attributes.

Compress large PDFs before adding them. This Ghostscript command took the wage tax paper from 14.7 MB to 5.8 MB with no visible loss (images above 360 ppi downsampled to 300, colours untouched, text and links kept):

```bash
gs -q -dNOPAUSE -dBATCH -dSAFER -sDEVICE=pdfwrite -dCompatibilityLevel=1.5 -dPrinted=false -dColorConversionStrategy=/LeaveColorUnchanged -dEmbedAllFonts=true -dSubsetFonts=true -dDownsampleColorImages=true -dColorImageDownsampleType=/Bicubic -dColorImageResolution=300 -dColorImageDownsampleThreshold=1.2 -dDownsampleGrayImages=true -dGrayImageDownsampleType=/Bicubic -dGrayImageResolution=300 -dGrayImageDownsampleThreshold=1.2 -sOutputFile=out.pdf in.pdf
```

## Deployment

Pushing to `master` deploys the site. GitHub Pages builds it directly from the branch; the deploy shows up as the "pages build and deployment" Actions run. Because GitHub does the build, only plugins GitHub Pages supports will work.

`.github/workflows/build.yml` is inherited from the theme and only runs in the theme's own repository, so it does nothing here.

To check a deploy, name the repository explicitly, because `gh` otherwise resolves to the upstream theme repository in this checkout:

```bash
gh run list --repo matthewjacob/matthewjacob.github.io --limit 3
```

The build log warns that the `github-pages` gem can't satisfy the Gemfile's dependencies. Deploys succeed regardless.
