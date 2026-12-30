---
title: Docyard
description: A tool that builds documentation websites from Markdown and Quarto files.
hero:
  variant: standard
  background: network
  lead: Docyard builds a documentation website from Markdown and Quarto files and one configuration file, docyard.toml. It also extracts API reference pages from source code.
  specs:
    - Nuxt 4
    - Quarto
    - One config file
  links:
    - label: Get started
      to: /getting-started
      trailingIcon: i-lucide-arrow-right
    - label: GitHub
      to: https://github.com/docyard-project/docyard
      target: _blank
      icon: i-simple-icons-github
      color: neutral
      variant: outline
features:
  - name: Content and one config file
    description: The repository holds the Markdown or Quarto files and a short docyard.toml. Docyard provides the web application and its build.
  - name: Quarto authoring
    description: .qmd sources with citations, callouts, numbered cross-references, and KaTeX math.
  - name: API extraction
    description: Reference pages extracted from Python (griffe), Rust (rustdoc), and TypeScript (compiler API) sources, and from OpenAPI documents.
  - name: MDC content
    description: Markdown with embedded components for callouts, code tabs, and diagrams.
  - name: Full-text search
    description: Search through Nuxt Content, Pagefind, or Algolia DocSearch.
  - name: Machine-readable output
    description: The build writes llms.txt, every page as Markdown, and the API reference as structured JSON.
---

## Quick start

::docyard-steps
::docyard-step{title="Install the command"}
```bash
bun add --global docyard   # or: pip install docyard
```
::
::docyard-step{title="Start a project"}
```bash
docyard init
```

```toml
[site]
title = "My Project"

[[api]]
language = "python"
src = "src/mylib"
```
::
::docyard-step{title="Serve and build"}
```bash
docyard dev      # serve while you edit
docyard build    # write the site to dist/
```
::
::

Continue with the [Getting Started guide](/getting-started).

::google-site-verification
::
