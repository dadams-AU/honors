# Cal State Fullerton Public Administration and Political Science Honor Societies Website

This repository contains csuf.club, the portal for two honor societies at Cal State Fullerton: Pi Alpha Alpha (public administration) and Pi Sigma Alpha (political science). As the faculty advisor, I've developed this site so students can find the society that fits their studies and get to its application.

## Features

- **Choose your society**: one card per society with who it's for, eligibility at a glance, the membership fee, and links to its site and application.
- **Shared look**: the same header, footer and styles as paa.csuf.club and psa.csuf.club.

## Technologies Used

- **Jekyll**: GitHub Pages builds the site from `main` with Jekyll, using the templates in `_layouts/` and `_includes/`. There is no build workflow in this repository; Pages builds it on every push.
- **HTML & CSS**: Plain CSS in `assets/css/site.css`, using the [CSUF web colors](https://brand.fullerton.edu/colors/), with dark mode and reduced-motion support. No Bootstrap, icon fonts or JavaScript.

## Updating

- **Eligibility and fees** on the society cards are in `index.html`. When either society changes its requirements or dues, update its card here and on its own site.
- **Deadlines and banquet dates** live on each society's site (`_data/cycle.yml` in honors-paa and honors-psa), not here.
- **The site contact** (privacy contact and copyright) is in `_config.yml`.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/dadams-AU/honors.git
   cd honors
   ```
2. Install Jekyll 3.10 (the version GitHub Pages uses) and preview the site:
   ```bash
   gem install jekyll -v 3.10.0 kramdown-parser-gfm webrick
   jekyll serve
   ```
   Then open http://localhost:4000.
3. To run the accessibility checks, build the site, then:
   ```bash
   npm install
   node test-accessibility.js
   ```

## Contribution

While this website is tailored for the honor societies at Cal State Fullerton, it can serve as a template or inspiration for other faculty members or institutions looking to set up a similar platform. Contributions to improve or expand the site are welcome!

1. Fork the repository.
2. Create a new branch for your changes.
3. Make your changes.
4. Submit a pull request.

## License
 
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
