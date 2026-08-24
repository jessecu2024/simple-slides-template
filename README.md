# Simple Slides Template

Two minimal, single-colour presentation templates built on [Slidev](https://sli.dev/) — write your slides in Markdown, present them in the browser, export to PDF.

| Template | Font | Example | Live preview |
|---|---|---|---|
| `simple` | Arial (sans-serif) | [examples/simple.md](./examples/simple.md) | https://jessecu2024.github.io/simple-slides-template/simple/ |
| `simple-serif` | Georgia (serif, with CJK serif fallbacks) | [examples/simple-serif.md](./examples/simple-serif.md) | https://jessecu2024.github.io/simple-slides-template/simple-serif/ |

Both templates share the same layout system; only the typography differs. Derived from [slidev-theme-touying](https://github.com/Kermanx/slidev-theme-touying) (MIT).

## Features

- One primary colour (`#105ca4`) for headings, bold text, links and accents
- Chapter progress bar at the bottom of every content slide (numbers `1…n`, current chapter highlighted)
- A "Contents" overview slide before each chapter with the current chapter highlighted
- Cover with large title and author names; `n / total` page counter on content slides
- Ready-made slide patterns in the examples: text + figure (two columns), two figures, one big figure, comparison, equations (KaTeX), key-message quote / big number, summary box, IEEE-style `[1]` references
- `<TextHighlight color="red|green">` inline highlights and `<EmphasisBox>` rounded blue box

## Quick Start

```bash
git clone https://github.com/jessecu2024/simple-slides-template.git
cd simple-slides-template
pnpm install
pnpm dev:simple          # or: pnpm dev:simple-serif
```

Then open the URL Slidev prints (usually http://localhost:3030). Edit `examples/simple.md` (or copy it to your own file) and the browser updates live.

Minimal frontmatter for your own deck:

```yaml
---
theme: ../          # path to this repo (or the theme package)
routerMode: hash
authors: Alice and Bob
transition: slide-left

touying:
  preset: simple    # or simple-serif
---
```

Start a new chapter with a section slide:

```md
---
layout: section
---

# Chapter title
```

Every `layout: section` slide becomes a chapter in the progress bar and the Contents page.

## PowerPoint Edition

Prefer PowerPoint? The same templates are available as `.pptx` files in [`powerpoint/`](./powerpoint/):

- `powerpoint/simple.pptx` — Arial edition
- `powerpoint/simple-serif.pptx` — Georgia edition

Each deck contains all 23 example slides (cover, contents, figures, comparison, code, tables, equations, key message, summary, IEEE-style references) with the chapter progress bar drawn on every content slide. Duplicate the slide that matches the layout you need and replace the content.

## Development

```bash
pnpm build:simple        # static site in dist/simple
pnpm build:simple-serif  # static site in dist/simple-serif
pnpm exec slidev export ./examples/simple.md   # PDF (needs playwright-chromium)
```

Key files:

- `themes/simple/styles.css` — colours, fonts, figure / quote / reference styles
- `themes/simple/components/SectionProgress.vue` — bottom chapter progress bar
- `themes/simple/layouts/section.vue` — Contents overview slide
- `themes/simple/layouts/cover.vue` — cover slide
- `components/EmphasisBox.vue`, `components/TextHighlight.vue` — emphasis helpers

Pushing to `main` deploys both examples to GitHub Pages via `.github/workflows/pages.yml`.

## Structure

```
examples/
  simple.md            # Arial example deck
  simple-serif.md      # Georgia example deck
  public/images/       # sample figures
themes/simple/         # the template: styles, layouts, components
components/            # EmphasisBox, TextHighlight
composables/           # preset config, slide structure helpers
layouts/, styles/, setup/, uno.config.ts   # shared theme plumbing
```

## License

MIT — see [LICENSE](./LICENSE).
