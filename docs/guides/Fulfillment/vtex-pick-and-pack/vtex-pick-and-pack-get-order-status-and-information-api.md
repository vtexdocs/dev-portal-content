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

This documentation explains how to use the [Get order by ID](https://developers.vtex.com/docs/api-reference/pick-and-pack-api#get-/orders/-orderId-) endpoint of the Pick and Pack API to retrieve the status and details of an order in the **VTEX Pick and Pack** context. If you use this API to retrieve orders from other contexts, you will receive 404 error messages.

>⚠️The [order statuses in VTEX Pick and Pack](#order-status-in-pick-and-pack) do not correspond to the [order flow and status](https://help.vtex.com/en/tutorial/order-flow-and-status--tutorials_196) of the Order Management System (OMS).

## Before you begin

Before making the request, you will need the following:

* [Basic authentication](#basic-authentication)
* [JSON Web Token (JWT)](#json-web-token-jwt)

### Basic authentication

Basic Authentication is a method for an HTTP user agent to provide a username and password when making a request. The system doesn't store API keys, they need  to be generated every time there's a new request.

Below, you will find an Api-Key for the Development environment that you can use. To find the Api-Key of the environment in Production, Admin users can generate an API Key in **Shipping > Pick and Pack > Settings > Integration > API key**.

### Production (Prod)

``` json
{{alphanumericSequence}}
```

### JSON Web Token (JWT)

JSON Web Token (JWT) is an open standard ([RFC 7519](https://www.rfc-editor.org/rfc/rfc7519)) that defines a compact and self-contained way for securely transmitting information as a JSON object between parties.

In order to authorize the [API request](#get-order-status-and-information-api), you will have to generate a JWT. For that, you will use the Api-Key from the previous section.

The first step is to create a token of authentication with the endpoint below. No authentication is required:

| Environment | Method | URL                                           |
|-------------|--------|-----------------------------------------------|
| Production  | POST   | `https://auth.pickingnpacking.com/prod/token` |
| Development | POST   | `https://auth.pickingnpacking.com/dev/token`  |

#### Request body example

```json
{
    "apiKey": "{{apiKey}}"
}
```

#### Response body example

```json
{
    "message": "success",
    "data": 
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ2.eyJob4N0bmFtZSI6Im5ld2J1c2luZXNzMDEiLCJpYXQiOjE2MzM3MjE1NzksImV4cCI6MTYzMzcyMjQ3OX0.7QRZpElg1HYgyJpE6QTNgE2IN3vXbzIfulBS0Bvyzds"
}
```

#### Status codes

| Status code | Description                |
| ----------- | -------------------------- |
| 200         | OK                         |
| 401         | Requires authentication    |
| 400         | Bad request                |
| 404         | Resource not found         |
| 500         | Internal error             |

#### Headers

After you have created the token of authentication, make the request to the endpoint once again, this time sending in the headers the following object:

```json
// Headers
{
  "Authorization": "{{JWT}}"
} 
```

## Get order status and information API

To get the **VTEX Pick and Pack** status and details of a given order, use the [Get order by ID](https://developers.vtex.com/docs/api-reference/pick-and-pack-api#get-/orders/-orderId-) endpoint of the Pick and Pack API, available at `https://api.pick-and-pack.com/prod/v1`. The endpoint reference describes the request parameters, the response body, and the status codes.

> The `orderId` is the order's unique code and is the same used in OMS and all VTEX modules.

### Authorization

Use the authorization retrieved from the steps listed in [Before you begin](#before-you-begin) and insert it in the call's header.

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
