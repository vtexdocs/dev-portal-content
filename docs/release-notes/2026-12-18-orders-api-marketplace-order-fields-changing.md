---
title: "Orders API: Changes to seller-specific fields in marketplace order responses"
slug: "2026-12-18-orders-api-marketplace-order-fields-changing"
hidden: false
type: "removed"
createdAt: "2026-12-18T14:00:00.000Z"
excerpt: "On February 15, 2027, some fields with seller-specific information will stop being returned in marketplace orders. Review your integrations that read these fields before the due date."
---

On February 15, 2027, marketplace orders will stop returning seller-specific information in some fields, and the content of others will change. If your integration reads marketplace orders through the [Orders API](https://developers.vtex.com/docs/api-reference/orders-api), review it to make sure it doesn't depend on these fields.

## What is changing?

Seller-specific information will be available only in the seller order, not in the marketplace order. This change will occur on February 15, 2027.

This affects the responses of the following endpoints when they return marketplace orders:

- `GET /api/checkout/pub/orders/order-group/{orderGroup}`
- `GET /api/checkout/pub/orders/{orderId}`
- `GET /api/oms/pvt/orders/{orderId}`
- `GET /api/oms/pvt/orders/order-group/{orderGroup}`

### Fields with changed content

| Field | New behavior |
| :-- | :-- |
| `totals[*]` | Zero-valued totals will be omitted, except for Items and Shipping. |
| `totals[*].name` | Names will be predefined strings, always in English instead of localized. Example: `Items total`. We recommend not trying to enumerate all possible values. |
| `shippingData.logisticsInfo[*].slas[*]` | Will contain only the selected SLA, instead of all SLAs available during checkout. |

### Fields that will no longer have a value

| Field | New behavior |
| :-- | :-- |
| `items[*].listPrice` | Always `null`. |
| `items[*].priceValidUntil` | Always `null`. |
| `shippingData.logisticsInfo[*].shipsTo[*]` | Always an empty array. |
| `shippingData.logisticsInfo[*].deliveryChannels[*]` | Always an empty array. |
| `shippingData.logisticsInfo[*].dockEstimate` | Always `null`. |
| `shippingData.logisticsInfo[*].polygonName` | Always `null`. |
| `shippingData.logisticsInfo[*].transitTime` | Always `null`. |
| `shippingData.logisticsInfo[*].deliveryIds[*]` | Always an empty array. |
| `shippingData.logisticsInfo[*].slas[*].name` | Always `null`. |
| `shippingData.logisticsInfo[*].slas[*].deliveryIds[*]` | Always an empty array. |
| `shippingData.logisticsInfo[*].slas[*].pickupDistance` | Always `null`. |
| `shippingData.logisticsInfo[*].slas[*].polygonName` | Always `null`. |
| `shippingData.logisticsInfo[*].slas[*].transitTime` | Always `null`. |

## Why did we make this change?

We're decoupling the creation of marketplace orders from the creation of seller orders to make our order systems more resilient and extensible, and to support more features as a multi-tenant platform.

## What needs to be done?

Before February 15, 2027, check whether your integration relies on any of the fields listed above:

- For [fields with changed content](#fields-with-changed-content), adapt your integration to the new behavior.
- For [fields that will no longer have a value](#fields-that-will-no-longer-have-a-value), stop reading them from the marketplace order. If you need this information, retrieve it from the seller order.

To learn more, see the [Orders API](https://developers.vtex.com/docs/api-reference/orders-api) reference.
