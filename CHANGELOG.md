# Changelog

## 2.0.8

### Fixed

- In the checkout of wide screens, the shipping address and method were in a second box below the order summary, with
  the column visible between them, and the scroll bar of a long summary ran down to the bottom of the column, beyond
  the boxes. Summary, shipping address and method are now one box, as high as its content and at most down to the
  copyright line, and the scroll bar runs along this box.

## 2.0.7

### Fixed

- In the checkout of wide screens, the scroll bar of a long order summary was at the edge of the column, 20 pixels
  away from the box of the summary. It is now right next to the box.

## 2.0.6

### Fixed

- In the checkout of wide screens, the shipping address and the shipping method below the order summary (step of the
  payment) were shown directly on the column, in the dark text of Luma, so that they could not be read on a dark
  column. They are now in a box with the background of the order summary.

## 2.0.5

### Fixed

- The composer.json of 2.0.4 was empty, so that 2.0.4 cannot be installed; 2.0.5 is 2.0.4 with the composer.json.

## 2.0.4

### Fixed

- The styles of the menu drawer of small screens (2.0.3) follow the Magento coding standard again (nested selectors
  instead of selector lists with pseudo classes); the drawer looks the same.

## 2.0.3

### Fixed

- On small screens (up to 768 pixels) the menu drawer kept the light grey background of Luma while its links got the
  link color of the navigation, so that light navigation colors made the links unreadable (white on white). The drawer
  now has the background of the navigation, and its links, the account links and the selected tab the link color of
  the navigation.

## 2.0.2

### Fixed

- Pages with the full-width layouts of Page Builder, for example categories in Magento 2.4.9, showed a band in the color
  of the column above the content on wide screens: the empty container for messages grew to half of the window. The
  containers of these layouts (category image and CMS block, messages, product details and description) now keep the
  height of their content, start right of the column and have the background of the content.

## 2.0.1

### Fixed

- In the checkout of wide screens with a height below 860 pixels, the copyright line covered the end of the order
  summary in the column; the summary can now be scrolled above it.

## 2.0.0

### Breaking changes

- The package is `infrangible/m2-theme-frontend-luma-left` and the theme `Infrangible/luma-left` ("Infrangible Luma
  Left") instead of `tofex/m2-theme-frontend-luma-left` and `Tofex/luma-left`. Select the new theme in the design
  configuration; child themes need the new parent.
- The theme has the colors and fonts of Luma. The purple colors and the fonts Encode Sans Condensed and Reenie Beanie
  of the shop it was made for are removed; a child theme can set its own colors in `_luma-left-variables.less`.
- Requires Magento 2.4.6 or newer and PHP 8.1 or newer, and `infrangible/m2-foundation` 3.0. `tofex/m2-page-elements`
  is no longer required, the theme does not use it.

### Fixed

- On wide screens the breadcrumbs were hidden behind the column on the left: the styles for the area above the content
  addressed an element that the pages of Magento 2.4 do not have. The breadcrumbs are now shown right of the column,
  with the usual distance to the page title.
- On wide screens with a height of 800 to about 920 pixels, the fixed footer covered the last entries of the
  navigation. The footer is now fixed only if the window is high enough for navigation and footer (860 pixels with the
  default settings), and the navigation starts higher, at 250 instead of 375 pixels.
- Headings of level 1 were smaller than in Luma on screens from 768 pixels (26 instead of 40 pixels): the theme
  replaced the typography of Magento Blank to load its own fonts and lost its other rules. The theme no longer
  replaces it.
- The select of the products per page in product lists showed '1' instead of '12': Luma makes it too narrow for two
  digits next to its arrow. It is wider now.

### Changed

- On wide screens the welcome message is on a line of its own above "Sign In or Create an Account" instead of the
  links wrapping after "or". For logged-in customers, the bar is as high as its one line; it was as high as two.
- On wide screens the minicart icon is next to the search field instead of above the logo, and its dropdown opens over
  the navigation instead of being cut off by it.
- On wide screens the arrow of categories with subcategories has some space to the name.
- In the column of wide screens, the search field and the email field of the newsletter have a font size of 13 instead
  of 14 pixels, so that their placeholders fit.
- On wide screens the submenus of deeper category levels, which open right of the column, are shown over the content
  instead of behind its filters and texts.
- On wide screens the copyright line is at the bottom of the column, below the footer, instead of under the content.
- In the checkout of wide screens, the order summary (with the shipping address and method in the payment step) is in
  the column below the logo and scrolls there if it is long; the steps of the checkout use the whole width.
- In the column of wide screens, the newsletter form is below the footer links, its subscribe button is an arrow next to
  the email field with "Subscribe" as hover text, and the footer links are closer together. Links of CMS blocks in the
  footer, like "About us" of the Luma sample data, are centered like the other links.

### Added

- The colors, the width of the column, the position of the navigation, the height of the copyright line and the window
  height from which footer and copyright line are fixed in the column are in their own file
  `_luma-left-variables.less`, so a child theme can change them by copying only this file. The welcome bar has its own
  colors there (background, text, border).
- A preview image for the theme list of the admin.
