# jakobhavtorn.github.io

Personal website of Jakob D. Havtorn, served by GitHub Pages at
[https://jakobhavtorn.github.io](https://jakobhavtorn.github.io).

HTML and CSS, no JavaScript. GitHub Pages builds the site with its built-in
Jekyll, so there is no local build step.

- `index.html` — the front page content
- `_layouts/` — the shared page shell (`default`) and the blog post page (`post`)
- `_posts/` — blog posts in Markdown
- `_config.yml` — site metadata and Jekyll settings
- `css/styles.css` — all styling; light and dark color tokens are at the top
- `assets/spectrogram.svg` — the hero figure; generated, decorative
- `data/cv.pdf` — the CV linked from the page

## Write a post

Add `_posts/YYYY-MM-DD-some-title.md` and open a pull request:

```markdown
---
title: Some title
description: One sentence for the front page and link previews.
---

Post text in Markdown.
```

The post appears at `/writing/some-title/`. The front page shows the "Writing"
section once there is at least one post. Jekyll skips posts dated in the future.
