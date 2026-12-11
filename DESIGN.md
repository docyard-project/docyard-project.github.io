---
name: Docyard
extends: pontoon
version: "2.0.0"
colors:
  primary:
    docyardHue: 172
    hex: "#1d6b57"
  secondary:
    docyardHue: 256
    hex: "#3d4652"
  status:
    success:
      docyardHue: 172
---

# Docyard

The Docyard project's own site.
It uses the `pontoon` preset, the default for sites without a design of their own,
retuned to the colors of the Docyard mark.

- **Primary, deep green** (`#1d6b57`, hue 172):
  the mark's tile, used for links, buttons, the focus ring, and active navigation.
  As text it reaches 6.4:1 on white,
  and white text on it reaches the same.
- **Secondary, slate** (`#3d4652`, hue 256):
  the tile of the neutral Docyard favicon,
  used for code blocks.
- Fonts, layout, corners, and the gray canvas come from `pontoon` unchanged.

`extra.css` next to this file sets the preset's accent, hero, and code colors
to these two values in light and dark mode.
