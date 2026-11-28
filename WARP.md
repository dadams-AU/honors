# WARP.md

This file provides guidance to WARP (warp.dev) and other coding agents working in this repository.

## Project overview

The portal for Cal State Fullerton's political science and public administration honor societies, served at https://csuf.club. It is one of three sites in the POSC Honor Societies family: this portal, paa.csuf.club (Pi Alpha Alpha, repo honors-paa) and psa.csuf.club (Pi Sigma Alpha, repo honors-psa). All three share the same header, footer and `assets/css/site.css`; keep changes to those in step across the repos.

## Structure

- `_config.yml`: site title and site contact (David P. Adams, privacy contact and copyright).
- `_layouts/default.html`, `_layouts/page.html`: page shells. No JavaScript.
- `_includes/`: `head.html`, `header.html` (family nav only, no local nav), `footer.html`.
- `index.html`: hero and one card per society, with eligibility at a glance and links to each site and its Apply page.
- `privacy.html`, `tou.html`: legal text in the page layout.
- `assets/css/site.css`: all styles, shared with the sister sites, plus the portal's `.societies` cards at the end. CSUF web palette tokens on `:root`, dark-mode overrides under `prefers-color-scheme: dark`. CSUF orange is decorative only, never text.
- `images/`: CSUF wordmarks, favicon, and both society logos.

## Development

```bash
gem install jekyll -v 3.10.0 kramdown-parser-gfm webrick
jekyll serve          # http://localhost:4000
jekyll build          # writes _site/
node test-accessibility.js   # pa11y against _site/, after npm install
```

## Deployment

GitHub Pages builds this repository from `main` with its built-in Jekyll build (no workflow file). The custom domain is set in the repository's Pages settings and in `CNAME`.

## Conventions

- The eligibility lines and fees on the cards copy each society's own site. Change both together.
- Deadlines stay on the society sites only.
- Check color contrast against WCAG AA in both light and dark mode when changing colors.
