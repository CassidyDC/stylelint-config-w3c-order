# Stylelint Config W3C Order logo

- Revision: 2, approved by Jacob Cassidy on December 29, 2026
- Scope: The symbol, the wordmark, and the two together, in black or white. There is no color version, app icon or favicon
- Editable source: [`stylelint-config-w3c-order.sketch`](../../../assets/design/logos/stylelint-config-w3c-order.sketch)

![The three versions on light and dark with their clear space, the logo as a page heading and in a package list, and six things to avoid](stylelint-config-w3c-order-usage.png)

The symbol is three index dividers. Each tab sits further right than the one above it, so the rows fit together in only one order, like the groups of properties in a sorted stylesheet. The wordmark's lines step to the right in the same way.

## Which file to use

Use the SVG wherever it works, and the PNG where it doesn't. The PNG files have a transparent background.

| Version    | Use it for                                | On light backgrounds                                                                                                                                                              | On dark backgrounds                                                                                                                                                               | Smallest height |
| ---------- | ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------- |
| Horizontal | Page headings, and most places with room  | [SVG](../../../assets/images/logos/stylelint-config-w3c-order-horizontal-positive.svg), [PNG](../../../assets/images/logos/stylelint-config-w3c-order-horizontal-positive@2x.png) | [SVG](../../../assets/images/logos/stylelint-config-w3c-order-horizontal-reversed.svg), [PNG](../../../assets/images/logos/stylelint-config-w3c-order-horizontal-reversed@2x.png) | 40 px           |
| Wordmark   | Where the symbol is already nearby        | [SVG](../../../assets/images/logos/stylelint-config-w3c-order-wordmark-positive.svg), [PNG](../../../assets/images/logos/stylelint-config-w3c-order-wordmark-positive@2x.png)     | [SVG](../../../assets/images/logos/stylelint-config-w3c-order-wordmark-reversed.svg), [PNG](../../../assets/images/logos/stylelint-config-w3c-order-wordmark-reversed@2x.png)     | 36 px           |
| Symbol     | Small spaces, or where the name is nearby | [SVG](../../../assets/images/logos/stylelint-config-w3c-order-symbol-positive.svg), [PNG](../../../assets/images/logos/stylelint-config-w3c-order-symbol-positive@2x.png)         | [SVG](../../../assets/images/logos/stylelint-config-w3c-order-symbol-reversed.svg), [PNG](../../../assets/images/logos/stylelint-config-w3c-order-symbol-reversed@2x.png)         | 16 px           |

Below 40 px, use the symbol instead of the horizontal version.

## Colors

| Version  | Ink                        | Backgrounds                             |
| -------- | -------------------------- | --------------------------------------- |
| Positive | `#111111`, RGB 17 17 17    | White and light gray, such as `#F6F8FA` |
| Reversed | `#F5F5F5`, RGB 245 245 245 | Black and dark gray, such as `#0D1117`  |

## Size and space

- **Sharpest sizes:** for the symbol and the horizontal version, use a height that is a multiple of 16 px, such as 48 or 64. The gaps stay open at other sizes, but their edges look a little soft.
- **Clear space:** keep a quarter of the logo's height empty on every side. At 48 px, that's 12 px.

## Avoid

- Stretching, squeezing, cropping or rotating the logo.
- Changing its colors, or adding outlines, shadows or gradients.
- Putting the black version on a dark background, or the white one on a light background.
- Filling the gaps between the symbol's rows, or changing their order.
- Rebuilding the wordmark in another font, putting it on one line, or lining up its left edges. Ordinary headings and text can use any font.
- Making "W3C" larger, bolder or a different color than the other words.
- Combining the logo with the W3C, CSS or Stylelint logos, or using it in a way that suggests that any of them made or endorses this package.

## Accessible name

The accessible name is "Stylelint Config W3C Order". When the name is already in the text beside the logo, hide the logo from screen readers, for example with an empty `alt`.

On a page with light and dark themes, such as a GitHub README:

```html
<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="assets/images/logos/stylelint-config-w3c-order-horizontal-reversed.svg"
  />
  <img
    src="assets/images/logos/stylelint-config-w3c-order-horizontal-positive.svg"
    alt="Stylelint Config W3C Order"
    height="64"
  />
</picture>
```

## Construction and rights

- **Symbol:** original shapes in a square of 16 by 16 cells. Every flat edge sits on the grid. The tabs are two cells high and the gaps are one cell wide.
- **Letters:** outlined from Bricolage Grotesque 1.001 at weight 700, width 100 and optical size 24, with a little more room between the S and t and a narrower space before Order. The font is copyright 2022 [The Bricolage Grotesque Project Authors](https://github.com/ateliertriay/bricolage), under the [SIL Open Font License 1.1](https://openfontlicense.org/). That license allows outlining the letters and using them in a logo. No font file is included.
- **Steps:** Stylelint, Config and W3C end on the same edge, and each line starts the same distance further right.
- **Horizontal version:** each line of the name stands level with the bottom of a row of the symbol. The gap is a quarter of the symbol's height.
- **W3C's name:** W3C® is a trademark held by, and registered in numerous countries by, the World Wide Web Consortium. In the name, it says which specifications the package follows. That claim is CassidyDC's own. This package is an independent project, not affiliated with or endorsed by W3C.
- **Changes:** edit the Sketch file, export every version again and raise the revision above.
