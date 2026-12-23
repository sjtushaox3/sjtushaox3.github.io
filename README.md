# Yujie Shao's Homepage

Personal academic homepage hosted on GitHub Pages at [https://sjtushaox3.github.io](https://sjtushaox3.github.io), built with Jekyll and cleaned from the Academic Pages template.

## Structure

- `_config.yml` — site metadata, author sidebar profile, and Jekyll settings
- `_data/navigation.yml` — top navigation bar links
- `_pages/` — homepage (`about.md`), `news.md`, `publications.md`, `service.md`, `ta.md`, `fun.md`, and `404.md`
- `files/` — PDFs, Mathematica notebooks, figures, and photos linked by the pages above
- `images/` — sidebar avatar (`new.jpg`) and favicons
- `_layouts/`, `_includes/`, `_sass/`, `assets/` — minimal theme layout, styles, fonts, and pre-built `main.min.js`

## Updating JavaScript (Optional)

`assets/js/main.min.js` is pre-built from `assets/js/_main.js`, `assets/js/theme.js`, and `assets/js/plugins/jquery.greedy-navigation.js`. Run `npm install && npm run build:js` only if you modify those source files.

## License

Theme base files retain the MIT license in `LICENSE`.
