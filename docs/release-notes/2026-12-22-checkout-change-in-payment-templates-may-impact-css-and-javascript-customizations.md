---
title: "Checkout: Change in payment templates may impact CSS and JavaScript customizations"
slug: "2026-12-22-checkout-change-in-payment-templates-may-impact-css-and-javascript-customizations"
hidden: true
type: "deprecated"
createdAt: "2026-12-22T12:00:00.000Z"
excerpt: "Checkout payment method templates are moving to a new model rendered inside an isolated iframe. Custom CSS and JavaScript applied to the content of payment templates must be migrated by [DATE]."
---

We're changing how payment method templates are rendered in [Checkout](https://developers.vtex.com/docs/guides/checkout-customization-guide). Payment templates are now loaded dynamically inside an isolated iframe instead of directly in the store's checkout page. Payment methods will keep working normally, but custom CSS and JavaScript applied directly to payment template elements will no longer take effect.

## What has changed?

Before, payment method templates were static. They were loaded directly into the store's DOM, and all available payment methods were loaded on every store, whether or not they were enabled.

Now, payment method templates:

- Are rendered inside an isolated iframe, with a different HTML structure.
- Load only the payment methods that your store accepts.
- Are updated by VTEX without requiring a deploy or a support ticket.

Because payment template elements now live inside an iframe, CSS selectors and JavaScript in your store's checkout page can't reach them. This affects customizations such as:

- Changing colors, backgrounds, or icons inside the content of a payment template.
- Hiding payment template elements, for example, with display: none.
- Injecting content into a payment template, such as warnings or messages.

Customizations of the payment method items in the list of payment methods, such as their icons, order, and texts, and of other Checkout elements outside the payment templates aren't affected.

## Why did we make this change?

To improve Checkout performance and make payment template updates faster and safer. Loading only the payment methods your store accepts reduces the amount of code loaded in the Checkout, and template updates are now validated and published automatically.

## What needs to be done?

If your store doesn't customize payment templates, or only customizes the payment method items in the list of payment methods, no action is required.

If your store applies custom CSS or JavaScript to the content of payment templates, follow these steps by [DATE]:

1. Review your Checkout customization files, such as `checkout6-custom.css` and `checkout6-custom.js`, or the [Checkout UI Custom](https://developers.vtex.com/docs/guides/vtex-checkout-ui-custom-v0) app configuration, and identify any code that targets payment template elements.
2. Migrate these customizations to the new iframe structure by following the [Migrating CSS and JavaScript customizations to the new payment template model](https://developers.vtex.com/docs/guides/migrating-customizations-to-the-new-payment-template-model) guide.
3. Test the payment step of your store and confirm that your customizations work as expected. To test before the migration, [open a ticket with VTEX Support](https://help.vtex.com/en/docs/tutorials/opening-tickets-to-vtex-support) to enable the new payment template model in your test account.

After [DATE], customizations that weren't migrated stop working.

If you have questions, contact [VTEX Support](https://support.vtex.com/hc/en-us).
