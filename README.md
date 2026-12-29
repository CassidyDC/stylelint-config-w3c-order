<!-- markdownlint-disable MD033 MD041 -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/images/logos/stylelint-config-w3c-order-horizontal-reversed.svg" />
    <img src="assets/images/logos/stylelint-config-w3c-order-horizontal-positive.svg" alt="Stylelint Config W3C Order" height="64" />
  </picture>
</p>
<!-- markdownlint-enable MD033 MD041 -->

[![npm](https://img.shields.io/npm/v/@cassidydc/stylelint-config-w3c-order)](https://www.npmjs.com/package/@cassidydc/stylelint-config-w3c-order)

This package formats your CSS properties by the official W3C CSS specs modules. Giving your stylesheets a consistence order using modern and logical groupings.

## Usage

1. Install Stylelint: `npm i --save-dev stylelint`
2. Install this package: `npm i --save-dev @cassidydc/stylelint-config-w3c-order`
3. Extend this package in your stylelint config file: `extends: ['@cassidydc/stylelint-config-w3c-order']`
4. Optional: Install the [Stylelint VSCode extension](https://marketplace.visualstudio.com/items?itemName=stylelint.vscode-stylelint) to show errors in the editor and fix errors with a hotkey.

> [!NOTE]
> This package automatically installs `stylelint-order` and includes it in your Stylelint's list of plugins so you don't need to add it manually.

## Issues

If you come across any issues, please report them on [GitHub](https://github.com/jacobcassidy/stylelint-config-w3c-order/issues).

---

W3C® is a trademark held by, and registered in numerous countries by, the World Wide Web Consortium. This package is an independent project, not affiliated with or endorsed by W3C.
