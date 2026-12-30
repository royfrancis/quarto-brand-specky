# quarto-brand-specky <picture><source media="(prefers-color-scheme: dark)" srcset="_extensions/specky/assets/nbis-scilifelab-dark.svg"><img src="_extensions/specky/assets/nbis-scilifelab.svg" alt="NBIS and SciLifeLab" height="28" align="right"></picture>

[![deploy](https://github.com/royfrancis/quarto-brand-specky/actions/workflows/main.yml/badge.svg)](https://github.com/royfrancis/quarto-brand-specky/actions/workflows/main.yml)

A Quarto extension to add shared colors, fonts and light and dark mode to Quarto projects

![](preview.webp)

## Features

- Soft green tints with a lime accent and dark slate text
- Nunito for text and headings, Fira Mono for code
- NBIS and SciLifeLab logos for websites, presentations and Typst PDFs
- Favicon for websites
- Light and dark mode
- Styles for HTML documents, websites and RevealJS presentations
- HTML format with shared defaults for reports and websites
- Observable JS widgets in the style of the brand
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

The NBIS and SciLifeLab logos are added to presentations, Typst PDFs and the sidebar of websites without a navbar. A navbar shows the favicon unless the website sets the wide logo, as described below. To leave the logo out:

- Website: add `logo: false` under the existing `navbar` or `sidebar` in `_quarto.yml`
- Presentation: add `logo: false` under `revealjs` in the document
- Typst PDF: set `brand: false` in the document, which leaves out the whole brand

Presentation covers show an illustration beside the title. To leave it out, add this to the document:

```yaml
title-slide-attributes:
  data-hero: "false"
```

Pages can use a format with shared defaults:

```yaml
format: specky-html
```

It turns on the table of contents, section numbers, smooth scrolling, code copy buttons, wrapped code lines and lightbox for images. It also sets left-aligned figures, tables in the kable style and dates such as 05-Jan-2026. A document or project can change any of them. Pages with `format: html` are not affected.

The favicon of the brand is added to websites. Quarto also shows it in the navbar, as the small logo of the brand. To show the wide logo there instead, add this to `_quarto.yml`:

```yaml
website:
  navbar:
    logo:
      light: nbis-scilifelab
      dark: nbis-scilifelab-dark
```

To use another favicon, set `favicon` under `website`.

To update the extension to the latest version, run:

```bash
quarto update royfrancis/quarto-brand-specky
```

For examples, see the [documentation](https://royfrancis.github.io/quarto-brand-specky/).

## Shortcodes

| Shortcode | Output |
|---|---|
| `{{< current_year >}}` | Year, such as 2026 |
| `{{< current_date >}}` | Date as DD-MMM-YYYY |
| `{{< current_time >}}` | Time as HH:MM:SS |

## Size limit on Linux

Quarto passes the brand and the settings of a page to Pandoc in one environment variable, which [Linux limits](https://man7.org/linux/man-pages/man2/execve.2.html) to 128 KB. The brand uses most of it. A page that goes over the limit renders on macOS but fails on Linux, including GitHub Actions, with this error:

```
Failed to spawn 'pandoc': Argument list too long (os error 7)
```

To avoid it, keep long CSS or scripts in a file instead of writing them in the page settings:

```yaml
format:
  html:
    include-in-header:
      file: header.html
```

## Acknowledgements

- [brand.yml](https://posit-dev.github.io/brand-yml/)
- [Quarto](https://quarto.org/)

---

2027 • Roy Francis
