# Stylelint Config W3C Order logo

- Revision: 1, approved by Jacob Cassidy on December 29, 2026
- Scope: One symbol in black or white. There is no lettering, color version, app icon or favicon
- Editable source: [`stylelint-config-w3c-order.sketch`](../../../assets/design/logos/stylelint-config-w3c-order.sketch)

![The symbol on light and dark with its clear space, the symbol in a README heading and a package list, and five things to avoid](stylelint-config-w3c-order-usage.png)

The symbol is three index dividers. Each tab sits further right than the one above it, so the rows fit together in only one order, like the groups of properties in a sorted stylesheet.

## Which file to use

Use the SVG wherever it works, and the PNG where it doesn't. The PNG files are 512 px square with a transparent background.

| Version  | Files                                                                                                                                                                     | Ink                        | Backgrounds                             |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | --------------------------------------- |
| Positive | [SVG](../../../assets/images/logos/stylelint-config-w3c-order-symbol-positive.svg), [PNG](../../../assets/images/logos/stylelint-config-w3c-order-symbol-positive@2x.png) | `#111111`, RGB 17 17 17    | White and light gray, such as `#F6F8FA` |
| Reversed | [SVG](../../../assets/images/logos/stylelint-config-w3c-order-symbol-reversed.svg), [PNG](../../../assets/images/logos/stylelint-config-w3c-order-symbol-reversed@2x.png) | `#F5F5F5`, RGB 245 245 245 | Black and dark gray, such as `#0D1117`  |

## Size and space

- **Smallest size:** 16 px high.
- **Sharpest sizes:** multiples of 16 px, such as 16, 32, 48 and 64. The gaps stay open at other sizes, but their edges look a little soft.
- **Clear space:** keep a quarter of the symbol's height empty on every side. At 48 px, that's 12 px.

## Avoid

- Stretching, squeezing, cropping or rotating the symbol.
- Changing its colors, or adding outlines, shadows or gradients.
- Putting the black version on a dark background, or the white one on a light background.
- Filling the gaps between the rows, or changing their order.
- Combining it with the W3C, CSS or Stylelint logos, or using it in a way that suggests that any of them made or endorses this package.

## Accessible name

The accessible name is "Stylelint Config W3C Order". When the name is already in the text beside the symbol, hide the symbol from screen readers, for example with an empty `alt`.

On a page with light and dark themes, such as a GitHub README:

```html
<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="assets/images/logos/stylelint-config-w3c-order-symbol-reversed.svg"
  />
  <img src="assets/images/logos/stylelint-config-w3c-order-symbol-positive.svg" alt="" width="48" height="48" />
</picture>
```

## Construction and rights

- **Artwork:** original shapes in a square of 16 by 16 cells. It uses no font, library icon or traced artwork.
- **Rows:** every flat edge sits on the grid. The tabs are two cells high and the gaps are one cell wide.
- **Changes:** edit the Sketch file, export both versions again and raise the revision above.
