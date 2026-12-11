---
title: Comparisons
description: Docyard next to Docusaurus, Sphinx, MkDocs, VitePress, Starlight, and GitBook, feature by feature.
navigation:
  icon: i-lucide-scale
---

A Docyard site is configured in one place:
a `docyard.toml` file or the `docyard` attribute of a Nix flake.
The repository holds the content and that configuration;
Docyard supplies the site application and its JavaScript dependencies.
The same configuration builds the site and deploys it.

| | Docyard | Docusaurus | Sphinx | MkDocs (Material) | VitePress | Starlight | GitBook |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| **Configuration** | One file | JS config + React app | Python `conf.py` | YAML | JS config | JS config | Web UI |
| **Source format** | Markdown, `.qmd`, Markdoc, `.ipynb` | Markdown, MDX | reST, MyST | Markdown | Markdown | Markdown, MDX | WYSIWYG |
| **Numbered cross-refs** | Across files | No | `numref` | No | No | No | No |
| **Citations** | Built in | Plugin | `sphinxcontrib-bibtex` | Plugin | No | No | No |
| **Math** | KaTeX | Plugin | MathJax | Plugin | Opt-in | Plugin | Limited |
| **API extraction** | Python, Rust, TS, OpenAPI | Plugin per language | Python (`autodoc`) | Python (`mkdocstrings`) | No | No | OpenAPI |
| **Versioning** | Built in | Built in | Via hosting | Plugin (`mike`) | Manual | Manual | Built in |
| **i18n** | No | Built in | `gettext` | Plugin | Built in | Built in | Built in |
| **Hosting** | Static or SSR | Static | Static | Static | Static | Static | Hosted |

The per-tool pages describe each difference in more detail.

- [Docusaurus](/docs/comparison/docusaurus): a React app with MDX
- [Sphinx](/docs/comparison/sphinx): reStructuredText and `autodoc`
- [MkDocs](/docs/comparison/mkdocs): YAML config and the Material theme
- [VitePress](/docs/comparison/vitepress): Vite and Vue components in Markdown
- [Starlight](/docs/comparison/starlight): Astro, with components from any framework
- [GitBook](/docs/comparison/gitbook): hosted, edited in the browser
