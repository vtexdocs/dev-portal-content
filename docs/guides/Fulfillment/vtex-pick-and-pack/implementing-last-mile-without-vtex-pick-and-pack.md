---
title: "Implementing Last Mile without VTEX Pick and Pack"
slug: "implementing-last-mile-without-vtex-pick-and-pack"
hidden: false
createdAt: "2026-11-26T00:00:00.000Z"
updatedAt: "2026-12-02T00:00:00.000Z"
excerpt: "Learn how to create and track deliveries and pickups for OMS orders with Last Mile in stores that don't use VTEX Pick and Pack."
seeAlso:
  - "/docs/guides/vtex-pick-and-pack"
  - "/docs/guides/vtex-pick-and-pack-carriers-integration-protocol"
  - "/docs/api-reference/pick-and-pack-headless-shipment-api"
hidePaginationPrevious: false
hidePaginationNext: false
---

[Last Mile](https://help.vtex.com/en/docs/tutorials/vtex-pick-and-pack-last-mile) is the [VTEX Pick and Pack](https://developers.vtex.com/docs/guides/vtex-pick-and-pack) module that sends orders to carriers and tracks deliveries until they reach the customer. Stores that don't have Pick and Pack installed can also use Last Mile, integrating it with their own fulfillment process through the [Pick and Pack Headless Shipment API](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api).

With this integration, your system decides when an order is ready to ship, and Last Mile creates the shipment with one of the carriers configured for the store. This guide explains how the integration works, what to set up in the Admin, and how to implement it.

## When to use this integration

| Scenario | Solution |
| --- | --- |
| The store uses Pick and Pack for picking, packing, and shipping. | Use the Last Mile module included in Pick and Pack, and the [Pick and Pack API](https://developers.vtex.com/docs/api-reference/pick-and-pack-api) for integrations. |
| The store handles picking and packing in its own system, such as an ERP or a WMS, and needs to ship orders with integrated carriers. | Use Last Mile without Pick and Pack, as described in this guide. |

>⚠️ The Headless Shipment API works only in stores that don't have Pick and Pack installed. If Pick and Pack is installed, every request returns the status `400 Bad Request` with the error code `TRP0031B`.

## How it works

Last Mile creates two types of shipments. The OMS order defines which one is created:

- **Delivery:** A carrier ships the order to the customer's address. You choose the carrier.
- **Pickup:** The customer collects the order at the store. This applies to orders with `deliveryChannel` set to `PICKUP_IN_STORE`, and the platform sets the carrier.

Last Mile builds each shipment from the OMS order data and the store settings, such as the customer's address, the packages, and the store's address. You only need to send the order ID and, for deliveries, the carrier. You can also override part of the order data when needed.

Carriers can be direct carriers or brokers. A broker sends the order to one of its sub-carriers, so you must request a quote and choose an option before creating a delivery with it.

The diagram below shows the integration flow for a delivery:

```mermaid
sequenceDiagram
    participant S as Your system
    participant LM as Last Mile
    participant C as Carrier
    participant OMS as OMS
    S->>LM: Generate a token with the API key
    S->>LM: List carriers
    opt Carrier is a broker
        S->>LM: Quote the carrier for the order
        LM->>C: Request rates
        LM-->>S: Options with createFields
    end
    S->>LM: Create the shipment
    LM->>OMS: Read order data
    LM->>C: Create the shipment
    LM-->>S: Shipment details
    S->>OMS: Invoice the order
    OMS-->>OMS: Update the tracking information
```

>ℹ️ Creating a shipment doesn't update the OMS. The tracking information is updated in the OMS only after the order is invoiced.

## Before you begin

Make sure you have the following:

- **Admin user:** An Admin user of the store is required to generate the API key.
- **Last Mile settings:** The store's tracking settings must be complete, including the store information used as the shipment sender. Alternatively, you can send the `sender` object in each shipment creation request.
- **Carriers:** At least one active carrier configured for the store. To learn how carriers integrate with Last Mile, see [VTEX Pick and Pack Carriers Integration Protocol](https://developers.vtex.com/docs/guides/vtex-pick-and-pack-carriers-integration-protocol).
- **OMS orders:** You can create shipments for orders in any status, except canceled.

## Implementation

The examples below use the following servers:

| Server | URL |
| --- | --- |
| Authentication | `https://auth.pickingnpacking.com/prod` |
| API | `https://api.pick-and-pack.com/prod/v1` |

### Step 1 - Getting an API key

1. In the Admin, sign in as an Admin user and go to **Tracking settings > Integration > API Key**. This option is displayed only to Admin users of stores that don't have Pick and Pack installed.
2. Generate the API key and store it in a secure place.

>⚠️ Never expose the API key in a browser, mobile app, or public code repository. Send requests to the API only from your backend.

### Step 2 - Generating a token

Send the API key to the [Generate JWT token](https://developers.vtex.com/docs/api-reference/pick-and-pack-api#post-/token) endpoint:

```bash
curl -X POST https://auth.pickingnpacking.com/prod/token \
  -H "Content-Type: application/json" \
  -d '{ "apiKey": "{{apiKey}}" }'
```

The JSON Web Token (JWT) is returned in the `data` field of the response. Send it in the `Authorization` header of every request, as in `Authorization: Bearer {{token}}`.

The token expires after 15 minutes. When a request returns the status `401 Unauthorized` with the error code `SHR0004B`, generate a new token and send the request again.

### Step 3 - Choosing a carrier

>ℹ️ Skip this step for pickups. The platform sets the carrier for pickup orders.

Use the [List carriers](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#get-/carriers) endpoint to get the carriers available for the store:

```bash
curl https://api.pick-and-pack.com/prod/v1/carriers \
  -H "Authorization: Bearer {{token}}"
```

Save the `id` of the carrier you want to use and check its `isBroker` field:

- **Direct carrier (`isBroker` is `false`):** Go to [Step 4 - Creating the shipment](#step-4---creating-the-shipment).
- **Broker (`isBroker` is `true`):** Request a quote with the [Quote carrier for order](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#post-/carriers/-carrierId-/rates) endpoint.

```bash
curl -X POST https://api.pick-and-pack.com/prod/v1/carriers/examplebroker01/rates \
  -H "Authorization: Bearer {{token}}" \
  -H "Content-Type: application/json" \
  -d '{ "orderId": "v12345678-01" }'
```

Each item of the `options` array in the response contains a price, a transit time, and a `createFields` object. Choose an option and copy its `createFields.metaData` object as is, without editing it. You'll send it in the next step.

### Step 4 - Creating the shipment

Send a request to the [Create delivery or pickup](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#post-/shipments) endpoint. The request body depends on the shipment type:

| Shipment type | Request body |
| --- | --- |
| Pickup | `orderId` only. |
| Delivery with a direct carrier | `orderId` and `carrierId`. |
| Delivery with a broker | `orderId`, `carrierId`, and the `metaData` object copied from the quote. |

The following example creates a delivery with a broker:

```bash
curl -X POST https://api.pick-and-pack.com/prod/v1/shipments \
  -H "Authorization: Bearer {{token}}" \
  -H "Content-Type: application/json" \
  -d '{
    "orderId": "v12345678-01",
    "carrierId": "examplebroker01",
    "metaData": {
      "carrier": {
        "id": "examplesub01",
        "name": "Example Sub Carrier",
        "image": null,
        "type": { "id": "examplesvc01", "name": "Standard" }
      }
    }
  }'
```

The API returns the status `201 Created` with the shipment details. Save the `id` field of the response in your system to track the shipment.

>⚠️ This request can take up to 30 seconds. Set your HTTP client timeout to more than 30 seconds. If the request times out, follow the instructions in [Handling errors and retries](#handling-errors-and-retries) to avoid duplicate shipments.

### Step 5 - Tracking the shipment and invoicing the order

After the shipment is created, you can follow it in two ways:

- **Admin:** Store operators can follow deliveries and manage pickups on the [Last Mile](https://help.vtex.com/en/docs/tutorials/vtex-pick-and-pack-last-mile) page.
- **API:** Your system can retrieve the shipment status with the [Get shipment by shipment ID](https://developers.vtex.com/docs/api-reference/pick-and-pack-api#get-/shipments/-shipmentId-) endpoint, using the `id` saved in the previous step.

```bash
curl https://api.pick-and-pack.com/prod/v1/shipments/{shipmentId} \
  -H "Authorization: Bearer {{token}}"
```

To send the tracking information to the OMS, invoice the order with the [Order invoice notification](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/oms/pvt/orders/-orderId-/invoice) endpoint of the Orders API.

## Overriding order data

If the OMS order data isn't correct for the shipment, you can override some fields in the shipment creation request, such as the customer's contact information, the delivery address, the delivery window, the pickup date, and the packages. For example, the following request overrides only the customer's phone number:

```json
{
  "orderId": "v12345678-01",
  "carrierId": "examplecarrier01",
  "receiver": {
    "phone": "+10000000000"
  }
}
```

Fields you send are merged with the order data, so the other `receiver` fields keep their original values. The `packages` array is an exception: it replaces the full list of packages. For the list of supported fields and merge rules, see the [Create delivery or pickup](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#post-/shipments) endpoint.

## Franchise accounts

If your operation has [franchise accounts](https://help.vtex.com/en/tutorial/what-is-a-franchise-account--kWQC6RkFSCUFGgY5gSjdl), you can use a single API key of the main account to create shipments for all of them. Send the franchise account name in the `X-PNP-Account` header of each request:

```bash
curl -X POST https://api.pick-and-pack.com/prod/v1/shipments \
  -H "Authorization: Bearer {{token}}" \
  -H "X-PNP-Account: examplechild" \
  -H "Content-Type: application/json" \
  -d '{ "orderId": "v12345678-03", "carrierId": "examplecarrier01" }'
```

The API key must be created by an Admin user of the main account, and the franchise account must belong to the main account. Otherwise, the API returns the status `403 Forbidden` with the error code `TRP0049B`. Without the header, requests are made on behalf of the account that owns the API key.

## Handling errors and retries

Error responses contain a `code`, a `message`, and, in some cases, a `data` object. Use the `code` field to handle errors, since the `message` text changes according to the `Accept-Language` header. For the full list of error codes, see the [Pick and Pack Headless Shipment API](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api) reference.

Follow these recommendations to keep your integration reliable:

- **Avoid duplicate shipments:** If the shipment creation request times out or returns `TRP0044E`, send the same request again. If the first request created the shipment, the API returns the status `409 Conflict` with the error code `TRP0039B` and the ID of the existing service in `data.serviceId`. Save this ID and stop retrying.
- **Retry temporary errors:** For the error codes `TRP0032E`, `TRP0034E`, `TRP0043E`, and `TRP0050E`, and for the status `429 Too Many Requests`, retry the request with exponential backoff.
- **Fix request errors before retrying:** Don't retry requests that return `400`, `403`, or `404` without changing them.

The most common errors during the implementation are:

| Code | Cause | Solution |
| --- | --- | --- |
| `TRP0003B` | The delivery request doesn't have a valid `carrierId`. This also happens when a request without `carrierId` is sent for an order that isn't a pickup. | Send a `carrierId` returned by the List carriers endpoint. |
| `TRP0036B` | A pickup order was sent to the quote endpoint. | Create the pickup without requesting a quote. |
| `TRP0037B` | The tracking settings are incomplete, and the request doesn't contain the `sender` object. | Complete the tracking settings in the Admin, or send the `sender` object in the request. |
| `TRP0041B` | The order has more than one address. | Send the delivery address in the `receiver` object. |
| `TRP0042B` | The delivery request for a broker doesn't contain `metaData.carrier`. | Quote the carrier and copy `createFields.metaData` to the request. |
| `TRP0047B` | The carrier doesn't support quotes for the store. | Create the delivery without requesting a quote. |
