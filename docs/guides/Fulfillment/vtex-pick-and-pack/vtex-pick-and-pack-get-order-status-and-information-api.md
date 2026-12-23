---
title: "VTEX Pick and Pack Get Order Status and Information API"
slug: "vtex-pick-and-pack-get-order-status-and-information-api"
hidden: false
createdAt: "2023-04-05T17:08:52.219Z"
updatedAt: "2026-12-14T00:00:00.000Z"
excerpt: "Learn how to create webhooks and get order status and information from VTEX Pick and Pack API"
seeAlso:
  - "/docs/guides/vtex-pick-and-pack"
  - "/docs/guides/vtex-pick-and-pack-carriers-integration-protocol"
hidePaginationPrevious: false
hidePaginationNext: false
---

[VTEX Pick and Pack](https://help.vtex.com/en/tutorial/vtex-pick-and-pack--1OOops3WrUyz7e0bnhkfXU) is a solution to streamline stores’ fulfillment processes by optimizing orders’ picking and packing, and the last-mile delivery. To learn about the pages and apps that compose the solution, see the [VTEX Pick and Pack overview](https://developers.vtex.com/docs/guides/vtex-pick-and-pack).

This guide explains how to track the status of orders in **VTEX Pick and Pack**. You can query an order's status and details on demand with the Pick and Pack API, or receive status change notifications through webhooks. The guide also describes the possible order statuses.

>⚠️The [order statuses in VTEX Pick and Pack](#order-status-in-pick-and-pack) do not correspond to the [order flow and status](https://help.vtex.com/en/tutorial/order-flow-and-status--tutorials_196) of the Order Management System (OMS).

## Querying order status

To get the status and details of an order in VTEX Pick and Pack, use the [Get order by ID](https://developers.vtex.com/docs/api-reference/pick-and-pack-api#get-/orders/-orderId-) endpoint of the Pick and Pack API. The `orderId` is the same order ID used in the OMS and other VTEX modules. The endpoint reference describes the request parameters, the response body, and the status codes.

The Pick and Pack API uses JWT authentication. To authenticate your requests, follow these steps:

1. In the VTEX Admin, generate an API key in **Shipping > Pick and Pack > Settings > Integration > API key**.
2. Send the API key in a request to the [Generate JWT token](https://developers.vtex.com/docs/api-reference/pick-and-pack-api#post-/token) endpoint. The `data` field of the response contains the JWT.
3. Send the JWT in the `Authorization` header of your requests to the Pick and Pack API, using the `Bearer` scheme.

>ℹ️ The JWT expires after 15 minutes. After that, generate a new one.

## Webhook

VTEX Pick and Pack sends status change notifications through two webhooks. Each webhook is triggered by its own [automation](https://help.vtex.com/en/docs/tutorials/vtex-pick-and-pack-settings#automation):

| Webhook | Automation tab | Notification content |
| ------- | -------------- | -------------------- |
| `ORDER_STATUS` | **Automation > Orders** | Order status in VTEX Pick and Pack. See [Order status in Pick and Pack](#order-status-in-pick-and-pack). |
| `SHIPPING_SERVICE_STATUS` | **Automation > Shipping services** | Shipping service status. See [Service status](https://help.vtex.com/en/docs/tutorials/vtex-pick-and-pack-last-mile#service-status). |

In each automation rule, you select which statuses trigger the webhook. You only receive notifications for the statuses selected in the rule, not for every status change.

Your webhook may have your desired setting for URL, path, method, and authentication, it is flexible.

The `ORDER_STATUS` notifications received will be an object like the following example:

### Example

```json
{
  "orderId": "XDE-1253881550433-01",
  "oldStatus": "READY_FOR_HANDLING",
  "newStatus": "READY_FOR_PICKING",
  "hostname": "picknpackstore"
}
```

## Order status in Pick and Pack

The `ORDER_STATUS` webhook and the [Get order by ID](https://developers.vtex.com/docs/api-reference/pick-and-pack-api#get-/orders/-orderId-) endpoint of the Pick and Pack API return the same order status field. In the table below, you will find the possible order statuses in the **VTEX Pick and Pack** context:

| Status                 | Description                                                                                                     |
|------------------------|-----------------------------------------------------------------------------------------------------------------|
| READY_FOR_HANDLING     | The order was imported from the Order Management System (OMS) and is awaiting picking. The order also returns to this status if any item becomes pending. |
| READY_FOR_PICKING      | The order was assigned to a worksheet or picker, and no units have been picked yet.                             |
| PICKING                | Picking is in progress, and some of the units have been picked.                                                 |
| COLLECTED              | All units were handled, either collected or rejected.                                                           |
| READY_FOR_PACKING      | All items are ready to be packed. Rejected items also count as completed.                                       |
| PACKING                | At least one item has been packed.                                                                              |
| PREPARING_SHIPPING     | Picking and packing are complete, and the packages were created. The changes are sent to the OMS, and the shipping service can be created. |
| READY_FOR_SHIPPING     | All packages are ready to be shipped and are awaiting carrier pickup.                                           |
| SHIPPING               | All packages were dispatched.                                                                                   |
| DELIVERED              | The order was delivered. This is a final status.                                                                |
| REJECTED               | All order items were rejected during picking.                                                                   |
| CANCELED               | The order was canceled.                                                                                         |

Shipping services have their own statuses, which are sent by the `SHIPPING_SERVICE_STATUS` webhook. To learn about them, see [Service status](https://help.vtex.com/en/docs/tutorials/vtex-pick-and-pack-last-mile#service-status).

>⚠️ The statuses above are related to VTEX Pick and Pack only, and do not correspond to the order flow and status of the Order Management System (OMS).
