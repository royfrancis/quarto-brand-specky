# quarto-brand-specky [![deploy](https://github.com/royfrancis/quarto-brand-specky/actions/workflows/main.yml/badge.svg)](https://github.com/royfrancis/quarto-brand-specky/actions/workflows/main.yml)

A Quarto extension to add shared colors, fonts and light and dark mode to Quarto projects

![](preview.webp)

## Features

- Soft green tints with a lime accent and dark slate text
- Nunito for text and headings, Fira Mono for code
- NBIS and SciLifeLab logos on websites, presentations and Typst PDFs
- Favicon for websites and presentations
- Light and dark mode
- Styles for HTML documents, websites and RevealJS presentations
- Shortcodes for the current year, date and time

## Install

- Requires Quarto >= 1.8.0
- In the root of the Quarto project (a `_quarto.yml` file is required), run in the terminal:

```bash
quarto add royfrancis/quarto-brand-specky
```

## Usage

Quarto applies the brand automatically. Remove any local `_brand.yml` from the project.

To turn the brand off for a single page, add this to the page:

```yaml
brand: false
```

The NBIS and SciLifeLab logos are added to websites, presentations and Typst PDFs. To leave them out:

- Website: add `logo: false` under the existing `navbar` or `sidebar` in `_quarto.yml`
- Presentation: add `logo: false` under `revealjs` in the document
- Typst PDF: set `brand: false` in the document, which leaves out the whole brand

Presentation covers show an illustration beside the title. To leave it out, add this to the document:

```yaml
title-slide-attributes:
  data-hero: "false"
```

The brand adds its favicon to HTML pages and presentations. To use another one on a website, set `favicon` under `website` in `_quarto.yml`.

To update the extension to the latest version, run:

```bash
quarto update royfrancis/quarto-brand-specky
```

For examples, see the [documentation](https://royfrancis.github.io/quarto-brand-specky/).

## Shortcodes

| Shortcode | Output |
|---|---|
| `{{< current_year >}}` | Year, such as 2026 |
| `{{< current_date >}}` | Date as DD-MM-YYYY |
| `{{< current_time >}}` | Time as HH:MM:SS |

## Acknowledgements

- [brand.yml](https://posit-dev.github.io/brand-yml/)
- [Quarto](https://quarto.org/)

---

2027 • Roy Francis
