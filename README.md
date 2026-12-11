# Docyard documentation

This repository holds the source of the documentation site
for [Docyard](https://github.com/docyard-project/docyard),
published at https://docyard-project.github.io.

The pages are in `docs/`,
images and other static files in `public/`,
and the Vue components the pages use in `components/`.
`DESIGN.md` and `extra.css` style the site.

Preview a change with the `docyard` command:

```bash
docyard dev
```

Pushes to `main` build the site with the Docyard release
named in `.github/workflows/pages.yml`
and publish it to GitHub Pages.

## License

The documentation is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see [LICENSE](LICENSE)).
Docyard is licensed under the Apache License, Version 2.0.
