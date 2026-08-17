---
theme: ../
routerMode: hash
authors: Alpha and Bravo and Charlie
transition: slide-left

touying:
  preset: simple-serif
---

# Keep it simple — Serif

---
layout: section
---

# Overview

---

# Origin

The **Simple Serif** preset pairs the same restrained layout system with a traditional serif typeface for editorial, academic, and formal presentations.

It keeps the repeated contents pages, compact chapter progress bar, semantic highlights, and focused single-color visual system.

---

# Configuration

```yaml
touying:
  preset: simple-serif

themeConfig:
  primary: '#105ca4' # Overrides the default primary color
```

---

# Layouts

| Layout | Description |
|--------|-------------|
| `cover` | Centered title, subtitle, author, date |
| `default` | Content slide · page counter · chapter bar |
| `section` | Repeated contents overview with current chapter |
| `focus` | Full-screen primary-color accent |

Built-in layouts such as `two-cols` also work seamlessly with the theme.

---

# Lists & Links

- Square bullets by default
- Nested items are supported
  - Second level

1. First item
2. Second item
3. Third item

[Links are colored](https://github.com/touying-typ/touying) and underlined.

---
layout: two-cols
---

# Lists & Figure

- Square bullets by default
- Nested items are supported
  - Second level

1. First item
2. Second item
3. Third item

[Links are colored](https://github.com/touying-typ/touying) and underlined.

::right::

<figure class="tou-figure">
  <img src="/images/library.jpg" alt="Library reading room">
  <figcaption>Figure 1. A figure placed on the right, text on the left.</figcaption>
</figure>

---

# Two Figures

Compare two views side by side; a short line of context can sit above them.

<div class="tou-figure-row">
  <figure class="tou-figure">
    <img src="/images/campus-arches.jpg" alt="Campus arches">
    <figcaption>Figure 2. Campus arches.</figcaption>
  </figure>
  <figure class="tou-figure">
    <img src="/images/students.jpg" alt="Students">
    <figcaption>Figure 3. Students.</figcaption>
  </figure>
</div>

---

# One Big Figure

<figure class="tou-figure tou-figure-big">
  <img src="/images/scientist.jpg" alt="Scientist">
  <figcaption>Figure 4. A single large figure filling the content area.</figcaption>
</figure>

---
layout: section
---

# Typography

---

# Typography

## Level 2 Heading

Body text uses Georgia with serif fallbacks. **Bold** is rendered in the primary color. *Italic*, `inline code`, and ~~strikethrough~~ are all supported.

> Blockquotes use a neutral background and the same primary-blue accent.

---

# Emphasis Styles

Use <TextHighlight color="red">red for risks or critical exceptions</TextHighlight> and <TextHighlight color="green">green for validated gains or positive outcomes</TextHighlight> inside a paragraph.

<EmphasisBox>
Key takeaway: the serif edition keeps the same rounded blue emphasis box and white text.
</EmphasisBox>

---
layout: two-cols-header
---

# Comparison

::left::

## Baseline

- Single global model
- Retrains from scratch on every update
- 12 h per iteration

::right::

## Proposed

- Modular sub-models
- Only affected modules are updated
- **1.5 h** per iteration

---
layout: section
---

# Code & Data

---

# Code Blocks

```python
from dataclasses import dataclass

@dataclass
class Slide:
    title: str
    layout: str = "default"
```

```ts
const sum = (a: number, b: number): number => a + b
```

---

# Tables

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `--slidev-theme-primary` | color | `#105ca4` | Accent color |
| `chapterProgress` | boolean | `true` | Show the chapter bar on content slides |

---

# Equations

Inline math such as $\mathcal{L}(\theta) = \mathbb{E}_{x \sim \mathcal{D}}[\ell(f_\theta(x), y)]$ flows with the text.

Display equations are centred and numbered by hand when needed:

$$
\theta_{t+1} = \theta_t - \eta \, \nabla_\theta \mathcal{L}(\theta_t) \tag{1}
$$

$$
p(y \mid x) = \frac{\exp(z_y)}{\sum_{k=1}^{K} \exp(z_k)} \tag{2}
$$

---
layout: section
---

# Motion & Focus

---

# Animations

- Always visible

<v-click>

- Appears on first click

</v-click>

<v-click>

- Appears on second click <span v-mark.underline.orange>highlighted</span>

</v-click>

---

# Key Message

<div class="tou-quote">
  <p class="tou-quote-text">"Simplicity is a prerequisite for reliability."</p>
  <p class="tou-quote-source">— Edsger W. Dijkstra</p>
</div>

<div class="tou-big-number">
  <span class="tou-big-number-value">8&times;</span>
  <span class="tou-big-number-label">faster iteration with the modular approach</span>
</div>

---
layout: focus
---

_Focus!_

This is very important.

---

# Summary

- A minimal, single-colour visual system keeps attention on the content
- Repeated contents pages and the chapter bar keep the audience oriented
- Figures, tables, code and equations all share the same spacing and typography

<EmphasisBox>
Take-home message: one idea per slide, one colour per deck.
</EmphasisBox>

---

# References

<ol class="tou-references">
  <li>A. Author, B. Author, and C. Author. "A modular approach to iterative training." <em>Proc. of Conference</em>, 2025.</li>
  <li>A. Author and D. Author. "Efficient updates for large models." <em>Journal Name</em>, 12(3): 45–67, 2024.</li>
  <li>E. Author et al. "Benchmarking simplicity." <em>Workshop on X</em>, 2023.</li>
  <li>F. Author. <em>Book Title</em>. Publisher, 2nd edition, 2021.</li>
</ol>
