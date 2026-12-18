# Mage2Expert Save Cart – Hyvä Compatibility

Makes [Mage2Expert Save Cart](https://magentoexpert.co.in/extensions/savecart.html) work on stores that use
the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features, saved carts and admin settings. This module only
replaces its Luma (RequireJS / jQuery / Magento UI modal) storefront code with a Hyvä version built on
Alpine.js and Tailwind CSS, so no RequireJS is loaded on Hyvä pages.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Save Cart](https://magentoexpert.co.in/extensions/savecart.html) (`mage2expert/module-savecart`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-save-cart
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Save Cart**:

- Cart page "Save Cart" and "Share Cart" with the configured labels and button colours
- Guests get a sign-in dialog (with create account and forgot password links) and return to the cart
  after signing in
- Share dialog with the shareable link, copy button and the enabled channels (Facebook, X, WhatsApp,
  Pinterest, LinkedIn)
- My Saved Carts: list with paging, select all, view, share, delete, add selected to cart, merge selected
  carts; optional list on the cart page
- Saved cart page: update quantities, add to cart, share, delete
- Shareable link page and the public shared cart page (add to cart as customer or guest)
- Works with Hyvä's Content Security Policy (strict CSP) mode

## How it works

On Hyvä themes the base module's templates are replaced by Alpine.js/Tailwind versions that post to the
base module's controllers. Luma themes keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
