---
title: "Migrating CSS and JavaScript customizations to the new payment template model"
slug: "migrating-customizations-to-the-new-payment-template-model"
hidden: false
excerpt: "Learn how to adapt CSS and JavaScript customizations of Checkout payment templates to the new model, in which the payment method content is rendered inside an isolated iframe."
createdAt: "2026-12-02T12:00:00.000Z"
updatedAt: "2026-12-02T12:00:00.000Z"
---

Checkout payment method templates are moving to a new model, in which the content displayed when the buyer selects a payment method is rendered inside an isolated iframe. The payment method item in the list of payment methods stays the same, but [CSS and JavaScript customizations](https://developers.vtex.com/docs/guides/checkout-customization-guide) that target the payment method content in the previous DOM structure must be updated to work with the new container.

This guide describes how to identify the affected customizations and migrate them. The examples use Pix (`instantPayment`).

> ⚠️ The new model will be activated on February 15, 2027. To keep your customizations working, follow the steps in this guide by this date. For more information, see the [Checkout: Change in payment templates may impact CSS and JavaScript customizations](https://developers.vtex.com/updates/release-notes/2026-12-22-checkout-change-in-payment-templates-may-impact-css-and-javascript-customizations) release note.

## How the new model works

In the new model, each payment method has the following structure in the Checkout page:

- **Payment method item:** The item in the list of payment methods keeps the same ID, `#payment-group-{groupName}PaymentGroup`, and the same child elements, such as `.payment-group-item-text`.
- **Payment method content:** The content displayed when the payment method is selected is rendered inside the `#dynamic-payment-iframe-{groupName}` iframe, which is placed inside the `div.payment-method` block.

In both selectors, `{groupName}` is the name of the payment group without the `PaymentGroup` suffix. For example, for Pix, the item ID is `#payment-group-instantPaymentPaymentGroup`, and the iframe ID is `#dynamic-payment-iframe-instantPayment`.

Because the content is rendered inside an isolated iframe, the CSS and JavaScript of the store Checkout page can't read, style, or change the elements inside it. The following table summarizes the impact on each type of customization:

| Customization                                                                                                                                         | Result in the new model                                                                              |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Rules that target the payment method item, such as reordering with `order`, adding text with `content`, or replacing the icon with `background-image` | Keep working with no changes.                                                                        |
| Rules that target the content container as a whole, such as hiding it with `display: none`                                                            | Must be updated to target the iframe.                                                                |
| Rules that target elements inside the content, such as titles, texts, colors, and backgrounds                                                         | Stop working and have no equivalent, except for the font family and the border radius in some cases. |
| JavaScript that inserts elements into the content                                                                                                     | Must be updated to insert elements next to the iframe.                                               |
| JavaScript that reads, populates, or validates fields and buttons of the payment method                                                               | Stops working and has no equivalent.                                                                 |
| JavaScript that replaces or rewrites the static template of the payment method, such as the content of the `{groupName}PaymentGroup-template` script  | Stops working and has no equivalent.                                                                 |

If your customizations only use selectors based on the payment method item ID (`#payment-group-{groupName}PaymentGroup`), no action is required.

## Before you begin

Before changing your customizations, map which payment methods are affected, where their customizations are defined, and how you'll test the changes.

### Identify the payment methods you customize

List the payment methods that your store customizes and update the customizations of each of them by February 15, 2027.

### Find your customization files

Customizations can be applied in the following places:

- The `checkout6-custom.css` and `checkout6-custom.js` files, available in the **Code** tab of the Checkout settings in the VTEX Admin. In stores using the CMS Portal (Legacy), these files are `checkout-custom.css` and `checkout-custom.js`. For more information, see the [Checkout customization guide](https://developers.vtex.com/docs/guides/checkout-customization-guide).
- The [Checkout UI Custom](https://developers.vtex.com/docs/guides/vtex-checkout-ui-custom-v0) or [Checkout UI Settings](https://developers.vtex.com/docs/guides/vtex-checkout-ui-settings) app configuration.
- Any other app or script that injects CSS or JavaScript into Checkout.

### Request the new model in a test account

To test your changes before the migration, [open a ticket with VTEX Support](https://help.vtex.com/en/docs/tutorials/opening-tickets-to-vtex-support) and request the activation of the new payment template model in your test account.

## Migrating CSS customizations

Follow the steps below to find the CSS rules that target the payment method content, update the rules that can be migrated, and remove the ones that no longer take effect in the new model.

### Step 1 - Find the rules that target the payment method

In your customization files, search for:

- The payment group name, for example, `instantPaymentPaymentGroup`.
- The classes of the previous content container and its inner elements. For Pix, these are `box-payment-pix`, `box-payment-group2`, and classes starting with `payment-pix-`.
- Generic rules that don't include the payment method class, such as `.box-payment-option` or `.box-payment-group2` alone. These rules stop applying to the payment method content in the new model.

> ℹ️ If you don't know the classes used by a payment method, open Checkout, select the payment method, and inspect its content with your browser developer tools.

### Step 2 - Classify each rule

Classify each rule you found according to the element it targets:

- **Payment method item** (`#payment-group-{groupName}PaymentGroup` and its children): Keeps working. In the new model, the payment method icon is defined with a CSS custom property, so your store's icon rules take precedence over it. For payment methods that already have more specific icon rules in Checkout, such as Pix and Nubank, your rule must have the same specificity and be loaded afterward, which is already the case for rules in `checkout6-custom.css`.
- **Content container as a whole**, such as rules that use `display`: Must be updated to target the iframe. See [Step 3](#step-3---point-container-rules-to-the-iframe).
- **Elements inside the content**, such as titles, texts, colors, fonts, and backgrounds: Stop working, except for the font family and the border radius in some cases. See [Step 4](#step-4---remove-or-replace-rules-for-inner-elements).

### Step 3 - Point container rules to the iframe

Replace the selector of the previous content container with `#dynamic-payment-iframe-{groupName}`. For example, to hide the Pix content, use `#dynamic-payment-iframe-instantPayment` with `display: none !important`.

Other box properties applied to the container, such as margin, border, and width, now apply to the iframe. Validate each of them in your tests.

> ⚠️ Checkout automatically adjusts the iframe height to its content using an inline style. Avoid setting a fixed `height`. If you need to set it, use `!important`.

### Step 4 - Remove or replace rules for inner elements

The CSS of the Checkout page can't reach the content inside the iframe. Rules that change colors or backgrounds, or that hide only part of the content, such as the title, no longer take effect.

Rules that use the `::before` or `::after` pseudo-elements on the content container, for example, to add text with `content` or an icon with `background-image`, also stop working, because iframes don't render pseudo-elements.

There are two exceptions. Checkout passes the following values to the content of the iframe:

- The `font-family` defined in `#payment-data`.
- The `border-radius` applied to the payment method buttons (`#payment-data .payment-group-item`).

These values are only applied if the template of the payment method supports them, so confirm the result for each payment method in your tests. Fonts loaded as web fonts don't reach the iframe, and there's no equivalent for colors or backgrounds.

Remove the rules that no longer take effect or move the customization to the payment method item, if applicable.

### Step 5 - Use both selectors until the migration

To keep your customization working before and after the migration, list the previous selector and the new selector in the same rule. After the previous template is removed, you can delete the previous selector.

Before:

```css
.box-payment-pix {
  display: none !important;
}
```

After (works with both models):

```css
.box-payment-pix,
#dynamic-payment-iframe-instantPayment {
  display: none !important;
}
```

The following rule stops working in the new model and has no equivalent, because the Checkout page CSS doesn't reach the content of the iframe:

```css
.box-payment-pix .payment-pix-title {
  color: #333;
}
```

### Step 6 - Test your changes

In a test account with the new payment template model activated, compare the Checkout appearance before and after the change, checking:

- The payment method icon, order, and item texts.
- Whether the content is visible or hidden as expected.
- The payment method when selected and not selected.
- The desktop and mobile layouts.

## Migrating JavaScript customizations

Follow the steps below to find the scripts that interact with the payment method content and update them to insert elements next to the iframe, so they work in both the previous and the new models.

### Step 1 - Find the references in your code

Open Checkout, select the payment method, and inspect its content. Write down the ID and classes of the container and the elements your customization uses.

Then, search your customization files for:

- The payment group name, for example, `instantPaymentPaymentGroup`.
- The classes of the previous content container and its inner elements. For Pix, these are `box-payment-pix`, `box-payment-group2`, and classes starting with `payment-pix-`.
- Methods that insert elements, such as `append`, `appendChild`, `insertAdjacentHTML`, and `innerHTML`.
- Methods that read the DOM, such as `querySelector`, `getElementsBy...`, and `$()`.

### Step 2 - Classify each reference

Classify each reference you found:

- **Payment method item selector** (`#payment-group-{groupName}PaymentGroup`): Doesn't change.
- **Content selector** (previous container and its children): Must be updated. For CSS selectors applied by JavaScript, follow the instructions in [Migrating CSS customizations](#migrating-css-customizations).
- **Code that inserts elements into the content**: Must be updated and tested. See Steps 3 to 5.
- **Code that reads, populates, or validates fields and buttons of the payment method**: Stops working and has no equivalent.
- **Code that replaces or rewrites the static template of the payment method**, for example, by changing the content of the `{groupName}PaymentGroup-template` script of type `text/html`: Stops working and has no equivalent, because the payment method content is no longer built from this template.

### Step 3 - Change the insertion point

In the new model, the previous content container doesn't exist, so `querySelector` returns `null`, and the insertion fails without a visible error. Your code also can't read or write content inside the iframe.

Insert your elements as siblings of the iframe using `insertAdjacentElement('beforebegin', element)` or `insertAdjacentElement('afterend', element)`, or before or after the `div.payment-method` block.

To read order data, use the Checkout [`orderForm`](https://developers.vtex.com/docs/guides/orderform-fields) instead of the payment method DOM.

### Step 4 - Wait for the element and avoid duplicates

In the new model, payment methods are rendered as soon as the payment step is displayed, and switching payment methods only shows or hides their blocks. Since there's no public event that indicates when the content was rendered, use a `MutationObserver` on `document.body` that looks for the new container.

Mark the inserted element, for example, with a specific class or a `data-*` attribute, and check for it before inserting to make sure it's inserted only once.

### Step 5 - Check the element visibility

The iframe is placed inside the `div.payment-method` block, which Checkout shows and hides with `display: none` when the buyer switches payment methods. Consider the following behavior:

- An element inserted next to the iframe, inside this block, is shown and hidden along with it.
- An element inserted outside this block stays visible. In this case, hide it when `#payment-group-{groupName}PaymentGroup` doesn't have the `active` class.

### Step 6 - Support both models until the migration

To publish your customization before the migration, with no period in which your content disappears, make your code look for both the new and the previous selectors. After the previous template is removed, the code for the previous selector no longer runs and can be deleted. Don't make your customization depend on the previous selector.

### Step 7 - Test your changes

In a test account with the new payment template model activated, check:

- The payment method icon, order, and item texts.
- The inserted content and its position.
- The desktop and mobile layouts. Some payment methods have separate flows for each device, such as Pix, which uses `payment-pix-pc` and `payment-pix-mobile`.
- Switching to another payment method and back.
- Errors in the browser console.

## Example: Adding a warning to the Pix content

The following example shows how to migrate a common customization that adds a warning inside the Pix content.

Before:

```js
function addPixWarning() {
  var box = document.querySelector('.box-payment-pix');
  if (!box || box.querySelector('.pix-warning')) return;

  var warning = document.createElement('div');
  warning.className = 'pix-warning';
  warning.style.cssText = 'margin:38px auto;font-size:12px;text-align:center';
  warning.textContent = 'Pix transactions may have a reduced limit at certain times.';
  box.appendChild(warning);
}
```

After (works with both models):

```js
// To use this code with another payment method, replace these two constants
var LEGACY_SELECTOR = '.box-payment-pix';
var DYNAMIC_ID = 'dynamic-payment-iframe-instantPayment';

function addPixWarning() {
  var target = document.getElementById(DYNAMIC_ID) || document.querySelector(LEGACY_SELECTOR);
  if (!target) return;

  if (target.parentNode.querySelector('.pix-warning')) return;

  var warning = document.createElement('div');
  warning.className = 'pix-warning';
  warning.style.cssText = 'margin:38px auto;font-size:12px;text-align:center';
  warning.textContent = 'Pix transactions may have a reduced limit at certain times.';

  target.insertAdjacentElement('afterend', warning);
}

new MutationObserver(addPixWarning).observe(document.body, { childList: true, subtree: true });
addPixWarning();
```

In the updated code:

- `target` is the new iframe in the new model, or the previous content container in the previous model.
- The check on `target.parentNode` prevents the warning from being inserted more than once.
- The warning is inserted as a sibling of the container, not inside it.
- The `MutationObserver` runs the function again when Checkout renders new elements.

When testing, check whether the warning appears in the expected position and whether it's hidden when you switch payment methods, as described in [Step 5](#step-5---check-the-element-visibility). With the previous model, this code inserts the warning next to the container instead of inside it, so its position may change slightly.

> ❗ VTEX doesn't support the use of custom scripts and isn't responsible for any damages that their use may cause. Using custom scripts can break your store or stop sales.
