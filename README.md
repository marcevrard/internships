# Internship offers

This repository holds the public web site of the internship offers of Marc Evrard at LISN (Université Paris-Saclay).
GitHub Pages serves it from the `main` branch, root folder.

Do not edit the HTML files here.
They are generated from the Quarto sources of a separate, private repository, then copied here by its `common/publish-web.sh` script, which commits and pushes them.

## Content

- `index.html`: home page, with links to each offer in French and English.

- `<offer>-fr.html`, `<offer>-en.html`: web page of each offer, as a single self-contained HTML file.

- `.nojekyll`: tells GitHub Pages to serve the files as they are, without Jekyll.
