---
title: Authoring
description: The content syntax Docyard understands.
navigation:
  icon: i-lucide-pencil-line
---

Docyard pages are plain files in your content directory.
Docyard reads four formats
and passes all of them through the same pipeline.

- **Markdown** (`.md`): [MDC-flavored Markdown](https://content.nuxt.com/docs/files/markdown):
  GitHub-style Markdown plus component blocks (`::component` … `::`).
- **Quarto** (`.qmd`): the same Markdown,
  plus the Quarto/Pandoc syntax documented in this section.
  Search, navigation, and tables of contents work for `.qmd` files
  the same way as for `.md`.
- **Markdoc** (`.mdoc` / `.markdoc`): templated Markdown with variables,
  conditionals, loops, and typed tags evaluated at build time.
  See [Markdoc](/docs/authoring/markdoc-syntax) for the full syntax.
- **Jupyter notebooks** (`.ipynb`): Markdown and code cells with their saved outputs;
  the code cells are not run.

The Quarto syntax extensions work in both `.md` and `.qmd` files:

- [Quarto files](/docs/authoring/quarto): `.qmd` ingestion and frontmatter;
- [Citations](/docs/authoring/citations): `@key`, grouped `[@a; @b]`, and bibliographies;
- [Callouts](/docs/authoring/callouts): `::: {.callout-note}` admonitions;
- and [Cross-references](/docs/authoring/cross-references): numbered figures,
  tables, and equations with `@fig-`/`@tbl-`/`@eq-` references, plus math.

Cross-references resolve across pages.
This sentence links to @fig-pipeline,
which lives on the [cross-references page](/docs/authoring/cross-references).

## Pages and navigation

- Every content file (`.md`, `.qmd`, `.mdoc`, `.ipynb`) becomes a page;
  directories become sidebar sections.
- Numeric filename prefixes (`1.`, `2.`, …) set the order
  and are stripped from URLs (`docs/1.intro.md` → `/docs/intro`).
- An `index.md` in a directory is that section's landing page.
- Frontmatter `title` and `description` drive navigation, SEO, and search.
- `unlisted: true` in a page's frontmatter adds a robots `noindex` tag,
  which asks search engines to leave the page out of their results,
  and leaves the page out of `sitemap.xml`.
  The page stays in the navigation;
  `navigation: false` leaves it out of the sidebar as well.

Every page is also published as Markdown at its address plus `.md`.
`markdown: false` in a page's front matter leaves it out,
`llms: false` leaves it out of `llms.txt` and `llms-full.txt`,
and `page_actions: false` hides the row of page actions.
An unlisted page (`unlisted: true`) has no Markdown and is left out of the LLM files;
`llms: true` puts it in the LLM files,
where `llms.txt` links its HTML address.
`markdown: true` on an unlisted page fails the build.
A notebook sets the same keys in its metadata, as `"docyard": { "markdown": false }`.

## Links

An address that starts with `/` is a page or a file of the site.
It leaves out the path the site is published under,
which Docyard adds from `site.url`,
so `/docs/cli` on a site at `https://example.org/demo` leads to `/demo/docs/cli`.
A file in `site.assets` is linked the same way, by its path in that directory:

```md
[Installation](/get-started/installation)
[The bibliography](/references.bib)
[The slides, in a new tab](/slides.pdf){target="_blank"}
```

A button or a front matter link marked `external: true` keeps its address as written,
for another site on the same host.

## Code execution

Docyard renders Quarto syntax natively, without the Quarto binary,
so it shows Python, R, and Julia code cells as code blocks
without running them.
For live cell output,
render those files with `quarto render` before the Docyard build
(for example, in `hooks.before_build`).
