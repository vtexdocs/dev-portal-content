---
title: "Payments Gateway API: Cancellation, refund, and settlement routes deprecated"
slug: "2026-12-23-payments-gateway-api-cancellation-refund-and-settlement-routes-deprecated"
hidden: false
type: "deprecated"
createdAt: "2026-12-23T12:00:00.000Z"
excerpt: "Integrations that cancel, refund, or settle payments directly in the Payments Gateway API must migrate these operations to the Orders API in two phases: cancellation and refund routes by March 31, 2027, and the settlement route by June 30, 2027."
---

The cancellation, refund, and settlement routes of the [Payments Gateway API](https://developers.vtex.com/docs/api-reference/payments-gateway-api) are deprecated. Integrations that call these routes directly must migrate to the [Orders API](https://developers.vtex.com/docs/api-reference/orders-api) in two phases:

- **Phase 1:** Cancellation and refund routes must be migrated by **March 31, 2027**.
- **Phase 2:** The settlement route must be migrated by **June 30, 2027**.

## What has changed?

Post-purchase operations are being centralized in the Order Management System (OMS). As part of this change, integrations no longer cancel, refund, or settle payments by acting on transactions or on amounts in the Payments Gateway. Instead, they act on the order via the Orders API, and the payment operation follows as a result of that action.

The following endpoints are deprecated and were removed from the [Payments Gateway API](https://developers.vtex.com/docs/api-reference/payments-gateway-api) reference:

| Phase | Endpoint | Deadline |
| --- | --- | --- |
| 1 | Cancel the transaction: `POST https://{accountName}.vtexpayments.com.br/api/pvt/transactions/{transactionId}/cancellation-request` | March 31, 2027 |
| 1 | Refund the transaction: `POST https://{accountName}.vtexpayments.com.br/api/pvt/transactions/{transactionId}/refunding-request` | March 31, 2027 |
| 2 | Settle the transaction: `POST https://{accountName}.vtexpayments.com.br/api/pvt/transactions/{transactionId}/settlement-request` | June 30, 2027 |

The deprecation also applies to the equivalent routes under the `/api/payments/pvt/` path, following the same phases and deadlines:

- Phase 1: `/api/payments/pvt/transactions/{transactionId}/cancellation-request` and `/api/payments/pvt/transactions/{transactionId}/refunding-request`
- Phase 2: `/api/payments/pvt/transactions/{transactionId}/settlement-request`

After the deadline of each phase, calls to the corresponding routes will return an HTTP `403` response:

```json
{
  "error": {
    "code": "RouteAccessBlocked",
    "message": "This operation is not available."
  }
}
```

Until June 30, 2027, the settlement route keeps working as usual.

## Why did we make this change?

This change is part of the evolution of the VTEX architecture and product vision. Centralizing post-purchase operations in the OMS keeps financial operations consistent with business rules and with the order lifecycle.

## What needs to be done?

If your integration, payment connector, or VTEX IO app calls any of the routes mentioned above, replace these calls with the Orders API endpoints below, according to the deadline of each phase:

| Phase | Operation | Deprecated route | New endpoint |
| --- | --- | --- | --- |
| 1 | Full cancellation | `cancellation-request` | [Cancel order](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/oms/pvt/orders/-orderId-/cancel) (`POST /api/oms/pvt/orders/{orderId}/cancel`) |
| 1 | Partial cancellation | `cancellation-request` | [Create order modifications](https://developers.vtex.com/docs/api-reference/orders-api#patch-/api/order-system/orders/-changeOrderId-/changes) (`PATCH /api/order-system/orders/{changeOrderId}/changes`), removing items or applying a discount to the order |
| 1 | Refund | `refunding-request` | [Order invoice notification](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/oms/pvt/orders/-orderId-/invoice) (`POST /api/oms/pvt/orders/{orderId}/invoice`), sending an input invoice for the returned items |
| 2 | Settlement | `settlement-request` | [Order invoice notification](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/oms/pvt/orders/-orderId-/invoice) (`POST /api/oms/pvt/orders/{orderId}/invoice`), sending an output invoice for the order |

This migration isn't limited to replacing endpoints. Since operations are now based on order events instead of payment amounts, review your integration's logic considering the following behaviors:

- Order cancellation applies to the whole order and doesn't accept an amount. Orders that are already invoiced can't be canceled this way.
- Partial refunds are no longer sent as an amount. Send an input invoice (return invoice) with the returned items instead.
- Settlement is no longer a direct call. It happens as a result of the order's output invoice.

We recommend starting the phase 2 migration as soon as possible, even though its deadline is later than phase 1.

Integrations that already cancel, refund, and invoice orders through the Orders API aren't affected and don't need any action.

To learn more, see the following guides:

- [Order canceling improvements](https://developers.vtex.com/docs/guides/order-canceling-improvements)
- [Order modifications](https://developers.vtex.com/docs/guides/order-modifications)
