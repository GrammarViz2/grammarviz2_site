# GrammarViz website

Hugo source of the GrammarViz project site, published at
<https://grammarviz2.github.io/grammarviz2_site/>. The application itself lives in
[grammarviz2_src](https://github.com/GrammarViz2/grammarviz2_src).

## Layout

```
hugo.toml              site config (baseURL is the GitHub Pages subpath)
content/               page content (Markdown)
  _index.md              home
  anomaly/ motif/ …      one folder per module: _index.md + child pages
assets/css/main.css    the design system (shared look with the SAX-VSM site)
layouts/               templates, partials, shortcodes, render hooks
static/images/         figures and screenshots
```

## Preview and build

The site needs [Hugo](https://gohugo.io/) extended; CI uses version 0.163.3.

```
hugo server            # live preview at http://localhost:1313/grammarviz2_site/
hugo --gc --minify     # static site is written to public/ (ignored by git)
```

## Deploy

The [Deploy Hugo site to Pages](.github/workflows/hugo.yml) workflow builds the site on
every push to `master` and deploys it with the GitHub Pages actions; there is no
`gh-pages` branch to update. Pull requests run the same build as a check but do not deploy.

## Writing content

- Figures: `{{< fig src="name.png" w="800" alt="…" >}}` (images live in
  `static/images/`). Markdown `![alt](name.png)` works too.
- Math: write `$$ … $$` (display) and `\( … \)` (inline); MathJax loads
  automatically on pages that contain math.
- A module is a folder with `_index.md` (the section landing page) plus one
  Markdown file per tutorial or reading; `weight` controls the order.
