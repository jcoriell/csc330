# CSC 330 - Programming Languages

This repo serves as the textbook and notes for the course **CSC 330 - Programming Languages**. It is a [Quarto](https://quarto.org) website.

## Building

```bash
quarto preview   # live preview while editing
quarto render    # build the site into docs/
```

The rendered site is written to `docs/` so it can be published with GitHub Pages (`.nojekyll` is included).

## Structure

- `lessons/NN Name/` - one folder per topic, with an `index.qmd` that lists its pages and numbered pages such as `01 Overview.qmd`
- `_quarto.yml` - site configuration and sidebar navigation (add each new page here)
