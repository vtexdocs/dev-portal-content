---
title: "Checkout: New payment template model may impact CSS and JavaScript customizations"
slug: "2026-XX-XX-checkout-new-payment-template-model"
hidden: true
type: "deprecated"
createdAt: "2026-XX-XXT12:00:00.000Z"
excerpt: "Checkout payment method templates are moving to a new model rendered inside an isolated iframe. Custom CSS and JavaScript applied to the content of payment templates must be migrated before each payment method is migrated."
---

> ⚠️ This is a breaking change for stores that customize payment templates with CSS or JavaScript. The new model will be rolled out gradually, one group of payment methods at a time, starting on **[DATE]**. Review your customizations before the migration of each payment method you customize.

We're changing how payment method templates are rendered in [Checkout](https://developers.vtex.com/docs/guides/checkout-customization-guide). Payment templates are now loaded dynamically inside an isolated iframe instead of directly in the store's Checkout page. Payment methods will keep working normally, but custom CSS and JavaScript applied directly to the content of payment templates will no longer take effect.

## What has changed?

Before, payment method templates were static. They were loaded directly into the store's DOM, and all available payment methods were loaded on every store, whether or not they were enabled.

Now, payment method templates:

- Are rendered inside an isolated iframe, with a different HTML structure.
- Load only the payment methods that your store accepts.
- Are updated by VTEX without requiring a deploy or a support ticket.

The payment method item in the list of payment methods doesn't change. Customizations that only target the item, such as reordering payment methods or replacing their icons, keep working.

Because the content of payment templates now lives inside an iframe, CSS selectors and JavaScript in your store's Checkout page can't reach it. This affects customizations such as:

- Changing colors, fonts, or backgrounds of the payment method content.
- Hiding the payment method content or part of it, for example, with `display: none`.
- Injecting content into a payment template, such as warnings or messages.
- Reading, filling in, or validating fields of the payment method with JavaScript.

Customizations of other Checkout elements outside the payment templates aren't affected.

## Why did we make this change?

To improve Checkout performance and make payment template updates faster and safer. Loading only the payment methods your store accepts reduces the amount of code loaded in the Checkout, and template updates are now validated and published automatically.

## Migration schedule

During the adaptation period, payment templates are available in both the previous and the new models. Payment methods will then be migrated in waves, and the previous templates will be removed from Checkout as each wave is completed.

| Wave | Date | Payment methods |
| --- | --- | --- |
| 1 | [DATE] | Pix, Stelo, Ideal, Livelo, Losango, Quatro, and 99Pay |
| 2 | [DATE] | AdyenAffirm, AmazonPay, Apple Pay, Bancolombia Button, Bancontact Mobile, Bold Nequi, BoletoParceladoKoin, BoletoParceladoParcelaSim, Borica, Botón Bancolombia, Braintree-ApplePay, Braintree-GooglePay, BraintreePayPal, carnê banQi, Chargeafter, Clip, Conekta, CreditControl, Culqi, DiDi Pay, Directo, DMPag, Drip, EpaycoTransparent, FGTS - Quality Pay, Fintoc Mercado Pago, Flex, Flow Pagos, FutPag, Geru, GingaPay, Google Pay, Ideal V3, ItauCrediario, izipay, Klarna Pay Now, Koin Pós-Pago, Kushki - Card, Kushki - Cash, Kushki - Transfer, Lendico, Lotérica, Lyra, MagaluPay, Modo Payment, NequiPayu, Paga en línea con Bold, Pagaleve Pix A Vista, Pagaleve Pix Mensal, Pague com BB Pay, PayPalBCDC, PayUTeFia, PayZen, Pinelabs, Pix com Open Finance, Plata Difiere, Powerpay, QR Bre-B, reusePayment, Samsung Pay, SmartUcf, Spin MX, Sumas, Switch HyperPay, Tino, Tupay, Tupay banca en línea, Tupay billeteras digitales, Tupay tarjetas de crédito y débito, UnDosTres, Venda Direta Credito, VirtusPay, Visa Click To Pay, Wompi - Corresponsales, Worldline Global Collect, Yape Mercado Pago, YapePayu, Yuno Bank Transfer, Yuno Buy Now Pay Later, Yuno C2P Golden, Yuno Card, Yuno Payment Link, Yuno Ticket, Yuno Wallet, and Zaincash |
| 3 | [DATE] | Credit Control, GOcuotas, Nubank, PayMee, PicPay, Servicredito, SpinPay, Wompi - Nequi, AmeDigital, Aplazo Payment, BoletoFlex, BomPraCredito, Cuotealo, DeunaNow, Klarna, LevPay, Mercado Crédito, NetPayCheckout, PagDividido, Pagaleve, PagoEfectivo, Pagomio, Paylands, PinCash, Rede Pay, dimo, and iBuy |
| 4 | [DATE] | Fintoc, SafetyPay, TodoPago, and PayPal |
| 5 | [DATE] | Mercado Pago, MercadoPagoPro, MercadoPagoWallet, MercadoPagoOff, PSE, and Nequi |

## What needs to be done?

If your store doesn't customize payment templates, or only customizes the payment method items in the list of payment methods, no action is required.

If your store applies custom CSS or JavaScript to the content of payment templates, follow these steps before the migration of each payment method you customize:

1. Review your Checkout customization files, such as `checkout6-custom.css` and `checkout6-custom.js`, or the [Checkout UI Custom](https://developers.vtex.com/docs/guides/vtex-checkout-ui-custom-v0) app configuration, and identify any code that targets payment template elements.
2. Migrate these customizations to the new iframe structure by following the [Migrating CSS and JavaScript customizations to the new payment template model](https://developers.vtex.com/docs/guides/migrating-customizations-to-the-new-payment-template-model) guide. During the adaptation period, make sure your customizations work with both the previous and the new models.
3. Test the payment step of your store and confirm that your customizations work as expected. To test before a payment method is migrated, [open a ticket with VTEX Support](https://help.vtex.com/en/docs/tutorials/opening-tickets-to-vtex-support) to enable the new payment template model in your test account.

After the migration of a payment method, customizations that weren't migrated stop working for that payment method.

If you have questions, contact [VTEX Support](https://support.vtex.com/hc/en-us).
