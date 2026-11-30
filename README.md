# Infrangible Luma Left

A child theme of Magento Luma that moves the header, the category navigation and the footer into a fixed column on
the left of wide screens, so that the content uses the full height of the window. Colors and fonts are the ones of
Luma.

## Layout

- **From 1024 pixels wide:** a column of 300 pixels on the left holds the header with the logo, below it the search
  field with the minicart next to it, and the category navigation. The welcome message has a line of its own, "Sign In
  or Create an Account" follows below; for logged-in customers the account menu stays next to the welcome message. On
  screens of at least 860 pixels height the footer with the footer links, below them the newsletter form (an arrow
  button next to the email field), and the copyright line are fixed at the bottom of the column; on lower screens they
  are shown under the content. The breadcrumbs and the content start right of the column.
- **Checkout:** on wide screens the order summary is in the column below the logo and scrolls there if it is long; the
  shipping address and method follow in a box like the summary. The steps of the checkout use the whole width. With a
  higher logo, move the summary down with `@checkout-summary-top`, so that the header does not cover its top.
- **Narrower screens:** the layout of Luma; on small screens (up to 768 pixels) the menu drawer has the background and
  the link color of the navigation.
- **Colors and fonts:** those of Luma; the column has the light grey background of Luma's navigation.

## Changing colors and sizes

The colors of the column, the welcome bar, the content and the primary buttons, the width of the column, the position of
the navigation, the height of the copyright line and the window height from which the footer and the copyright line are
fixed in the column are variables in `web/css/source/_luma-left-variables.less`. To change them, create a child theme
with the parent `Infrangible/luma-left`, copy this file into its `web/css/source` folder and change the values you need;
the styles of the theme stay in the parent. Then deploy the static content again (or, in developer mode, delete the
generated styles in `pub/static` and `var/view_preprocessed`). With more or fewer categories, adjust the height for the
footer, so that the navigation ends above it.

## Requirements

- Magento Open Source or Adobe Commerce 2.4.6 or newer
- PHP 8.1 or newer

## Installation

```bash
composer require infrangible/m2-theme-frontend-luma-left
bin/magento setup:upgrade
```

Select the theme "Infrangible Luma Left" for the store views in Content > Design > Configuration. Widgets are assigned
to a theme: assign the widgets of your previous theme (for example the CMS blocks of the footer and the home page) to
the new theme in Content > Widgets, or copy all of them at once with the command of [Infrangible Widget Theme
Copy](https://www.infrangible.dev/modules/widget-theme-copy), for example `bin/magento widget:theme:copy --from
Magento/luma --to Infrangible/luma-left`. In production mode,
also run `bin/magento setup:static-content:deploy`.

The predecessor of this theme was `tofex/m2-theme-frontend-luma-left` with the theme `Tofex/luma-left`. When you
switch, select the new theme in the design configuration; child themes of the old theme need the parent
`Infrangible/luma-left`.

Magento 2.4.8 with the built-in full page cache shows logged-in customers the cached pages of guests, for example with
"Sign In" and "Create an Account" in the header of this theme. That is a bug of Magento 2.4.8, not of the theme;
[Infrangible Page Cache Vary Fix](https://www.infrangible.dev/modules/page-cache-vary-fix) fixes it.

## License

Infrangible Luma Left is licensed under the MIT License - see the LICENSE file for details.
