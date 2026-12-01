---
title: "VTEX Pick and Pack Headless Shipment API"
slug: "vtex-pick-and-pack-headless-shipment-api"
hidden: false
createdAt: "2026-11-26T00:00:00.000Z"
updatedAt: "2026-12-01T00:00:00.000Z"
excerpt: "Learn how to authenticate, quote carriers, and create deliveries and pickups for OMS orders using the Pick and Pack Headless Shipment API."
seeAlso:
  - "/docs/guides/vtex-pick-and-pack"
  - "/docs/guides/vtex-pick-and-pack-carriers-integration-protocol"
  - "/docs/guides/vtex-pick-and-pack-get-order-status-and-information-api"
hidePaginationPrevious: false
hidePaginationNext: false
---

The [Pick and Pack Headless Shipment API](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api) allows stores that don't have [VTEX Pick and Pack](https://developers.vtex.com/docs/guides/vtex-pick-and-pack) installed to create shipments for [Order Management System (OMS)](https://help.vtex.com/en/tutorial/order-flow-and-status--tutorials_196) orders using the carriers configured in the store's Tracking app. The OMS order defines the shipment type:

- **Pickup:** The order's `deliveryChannel` is `PICKUP_IN_STORE`, and the customer collects the order at the store.
- **Delivery:** Any other order, which is shipped to the customer's address by a carrier.

This guide explains how to get an API key and a token, list and quote carriers, create a delivery or a pickup, read shipment information, act on behalf of franchise accounts, override order data, and handle errors.

>ℹ️ Creating a shipment doesn't update the OMS. The tracking information is updated in the OMS only after the order is invoiced.

The examples in this guide use fictional values, such as the franchise account `examplechild` and the order `v12345678-01`. Replace them with your own values.

## Servers

| Server | URL |
| --- | --- |
| Authentication | `https://auth.pickingnpacking.com/prod` |
| API | `https://api.pick-and-pack.com/prod/v1` |

## Before you begin

>⚠️ The Headless Shipment API is available only for stores that don't have VTEX Pick and Pack installed. If Pick and Pack is installed in the store, every request returns the status `400 Bad Request` with the error code `TRP0031B`. In this case, use the [Pick and Pack API](https://developers.vtex.com/docs/api-reference/pick-and-pack-api) instead.

Make sure you have the following:

- **Admin user:** An Admin user of the store is required to generate the API key.
- **Tracking app:** The Tracking app must be configured for the store with complete settings. Alternatively, you can send the `sender` object in each shipment creation request. See [Overriding order data](#overriding-order-data).
- **OMS order:** An order in the OMS that requires shipping. You can create a shipment for an order in any status, except canceled.

The endpoints of this API don't require [License Manager resources](https://help.vtex.com/en/tutorial/license-manager-resources--3q6ztrC8YynQf6rdc6euk3). Access is controlled by the API key, as described in the next steps.

## Step 1 - Getting an API key

1. Sign in to the Admin as an Admin user.
2. Go to **Tracking settings > Integration > API Key**.
3. Generate the API key and store it in a secure place.

>ℹ️ The **API Key** option is displayed only to Admin users of stores that don't have VTEX Pick and Pack installed.

>⚠️ Never expose the API key in a browser, mobile app, or public code repository.

## Step 2 - Generating a token

Send the API key to the [Generate JWT token](https://developers.vtex.com/docs/api-reference/pick-and-pack-api#post-/token) endpoint of the Pick and Pack API to generate a JSON Web Token (JWT):

```bash
curl -X POST https://auth.pickingnpacking.com/prod/token \
  -H "Content-Type: application/json" \
  -d '{ "apiKey": "{{apiKey}}" }'
```

The JWT is returned in the `data` field of the response. Send it in the `Authorization` header of every request to the API, with or without the `Bearer` prefix, as in `Authorization: Bearer {{token}}`.

The token expires after 15 minutes. When a request returns the status `401 Unauthorized` with the error code `SHR0004B`, generate a new token and send the request again.

## Step 3 - Listing carriers

To list the carriers you can use to create a delivery, send a request to the [List carriers](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#get-/carriers) endpoint:

```bash
curl https://api.pick-and-pack.com/prod/v1/carriers \
  -H "Authorization: Bearer {{token}}"
```

The response contains the active carriers configured for the store, sorted by name. An empty array means that the store has no carrier that can be used. The main fields of each carrier are:

| Field | Description |
| --- | --- |
| `id` | Carrier ID. Use this value as `carrierId` in the next steps. |
| `name` | Carrier name. |
| `isBroker` | When `true`, the carrier is a broker, which sends the order to one of its sub-carriers. Brokers require a quote before creating a delivery. See [Step 4 - Quoting a carrier](#step-4---quoting-a-carrier). |
| `quotable` | When `true`, the carrier has a quote endpoint for the store. When `false`, a quote request returns the error code `TRP0047B`. |
| `serviceTypes` | Service types supported by the carrier, such as `NATIONAL`. |
| `paymentMethods` | Payment methods supported by the carrier, such as `CREDIT`. |
| `storeDefaults` | Default combinations of `serviceType` and `paymentMethod` configured by the store for the carrier. |
| `countries` | Countries served by the carrier. |
| `cancelable` | Indicates whether shipments of this carrier can be canceled. |
| `logo` | Carrier logo. This value can be large, so check its size before storing or displaying it. |

For the full response schema, see the [List carriers](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#get-/carriers) endpoint.

To get a single carrier, send a request to the [Get carrier](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#get-/carriers/-carrierId-) endpoint (`GET /carriers/{carrierId}`). If the carrier isn't configured, isn't active, or can't be used by the store, the API returns the status `404 Not Found` with the error code `TRP0046B`.

## Step 4 - Quoting a carrier

Before creating a delivery with a broker, request a quote and copy the data of the selected option into the shipment creation request.

>ℹ️ Direct carriers, which have `isBroker` set to `false`, don't require a quote to create a delivery.

To request a quote, send a request to the [Quote carrier for order](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#post-/carriers/-carrierId-/rates) endpoint with the order ID in the body. Don't send `carrierId` in the body, since it's already in the path.

```bash
curl -X POST https://api.pick-and-pack.com/prod/v1/carriers/examplebroker01/rates \
  -H "Authorization: Bearer {{token}}" \
  -H "Content-Type: application/json" \
  -d '{ "orderId": "v12345678-01" }'
```

The response contains the `options` array with the shipping options returned by the carrier. Each option includes the following fields:

| Field | Description |
| --- | --- |
| `carrier` | Carrier of the option. For a broker, this is the sub-carrier. |
| `service` | Rated service, with `id`, `name`, and `description`. |
| `price` | Shipping price, with `currency` and `value`. |
| `insurancePrice` | Insurance price, with `currency` and `value`. |
| `transitTime` | Transit time estimated by the carrier. |
| `shippingEstimatedDate` | Estimated shipping date. |
| `createFields` | Fields to copy into the shipment creation request. It's empty when there's no match. |

The content of `createFields` depends on the carrier type:

- **Broker:** `createFields` contains `metaData.carrier`. Copy the `metaData` object to the shipment creation request as is, without editing it.
- **Direct carrier:** `createFields` can contain `carrierServiceType` when the rated service matches a service type of the carrier.

The following example shows the structure of `createFields` for a broker:

```json
{
  "metaData": {
    "carrier": {
      "id": "examplesub01",
      "name": "Example Sub Carrier",
      "image": null,
      "type": {
        "id": "examplesvc01",
        "name": "Standard"
      }
    }
  }
}
```

>⚠️ Pickup orders can't be quoted. Sending a pickup order to the quote endpoint returns the status `400 Bad Request` with the error code `TRP0036B`. To create a pickup, see [Creating a pickup](#creating-a-pickup).

## Step 5 - Creating a shipment

To create a shipment, send a request to the [Create delivery or pickup](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#post-/shipments) endpoint (`POST /shipments`). The only required field is `orderId`, which must contain only letters, numbers, and hyphens.

When the shipment is created, the API returns the status `201 Created` with the shipment details. Save the `id` field of the response to [read the shipment](#step-6---reading-a-shipment) later.

>⚠️ This request can take up to 30 seconds. Set your HTTP client timeout to more than 30 seconds to avoid duplicate requests. See [Retries](#retries).

### Creating a delivery

A delivery requires the `carrierId` field. For a direct carrier, send the order ID and the carrier ID:

```bash
curl -X POST https://api.pick-and-pack.com/prod/v1/shipments \
  -H "Authorization: Bearer {{token}}" \
  -H "Content-Type: application/json" \
  -d '{ "orderId": "v12345678-01", "carrierId": "examplecarrier01" }'
```

For a broker, also send the `metaData` object copied from the `createFields` of the selected option in [Step 4 - Quoting a carrier](#step-4---quoting-a-carrier):

```json
{
  "orderId": "v12345678-01",
  "carrierId": "examplebroker01",
  "metaData": {
    "carrier": {
      "id": "examplesub01",
      "name": "Example Sub Carrier",
      "image": null,
      "type": {
        "id": "examplesvc01",
        "name": "Standard"
      }
    }
  }
}
```

If `carrierId` is missing, the API returns the error code `TRP0003B`. If `metaData.carrier` is missing for a broker, the API returns the error code `TRP0042B`. Both errors are returned with the status `400 Bad Request`.

### Creating a pickup

To create a pickup for an order with `deliveryChannel` set to `PICKUP_IN_STORE`, send a request without the `carrierId` field. The platform sets the pickup carrier, and any `carrierId` sent in the body is ignored.

```bash
curl -X POST https://api.pick-and-pack.com/prod/v1/shipments \
  -H "Authorization: Bearer {{token}}" \
  -H "Content-Type: application/json" \
  -d '{ "orderId": "v12345678-02" }'
```

>⚠️ If the order isn't set for in-store pickup in the OMS and you don't send `carrierId`, the request is handled as a delivery and returns the error code `TRP0003B`.

## Step 6 - Reading a shipment

To get the information of a shipment, send a request with the shipment `id` to the [Get shipment by shipment ID](https://developers.vtex.com/docs/api-reference/pick-and-pack-api#get-/shipments/-shipmentId-) endpoint of the Pick and Pack API. The response has the same format as the `201 Created` response returned when the shipment was created.

```bash
curl https://api.pick-and-pack.com/prod/v1/shipments/{shipmentId} \
  -H "Authorization: Bearer {{token}}"
```

## Acting on behalf of a franchise account

A main account can use its API key to send requests on behalf of its [franchise accounts](https://help.vtex.com/en/tutorial/what-is-a-franchise-account--kWQC6RkFSCUFGgY5gSjdl). To do this, send the franchise account name in the `X-PNP-Account` header. This header is available in all endpoints of the API.

```bash
curl -X POST https://api.pick-and-pack.com/prod/v1/shipments \
  -H "Authorization: Bearer {{token}}" \
  -H "X-PNP-Account: examplechild" \
  -H "Content-Type: application/json" \
  -d '{ "orderId": "v12345678-03", "carrierId": "examplecarrier01" }'
```

The following rules apply:

- Only an API key created by an Admin user of the main account can use the `X-PNP-Account` header.
- The account in the header must be a VTEX account whose parent is the main account. Otherwise, the API returns the status `403 Forbidden` with the error code `TRP0049B`.
- The shipment creation request records which account sent it.

If you don't send the `X-PNP-Account` header, the request is made on behalf of the account associated with the API key.

## Overriding order data

The API builds the shipment from the OMS order data and the store settings. You can override the following fields in the body of the [Create delivery or pickup](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#post-/shipments) request:

| Field | Type | Description |
| --- | --- | --- |
| `receiver.name`, `receiver.phone`, `receiver.email` | string | Customer contact information. |
| `receiver.address`, `receiver.number`, `receiver.addressComplement`, `receiver.reference` | string | Delivery address. |
| `receiver.city`, `receiver.state`, `receiver.country` | string | Delivery address location. |
| `receiver.location` | object | Coordinates of the delivery address, with the `latitude` and `longitude` fields. |
| `receiver.deliveryDate` | string | Delivery date. |
| `receiver.deliveryWindow` | object | Delivery window, with the `name`, `initialDate`, and `finalDate` fields. |
| `sender.pickupDate` | string | Date and time when the store hands the order over to the carrier. This is the only `sender` field that can be set. |
| `shippingEstimatedDate` | string | Estimated shipping date. |
| `packages` | array | Packages of the shipment. Replaces the full list of packages built from the order. |

For the full schema of each field, including the `packages` items, see the [Create delivery or pickup](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#post-/shipments) endpoint.

The following example overrides the customer's phone number and email, and sets a delivery window. The other `receiver` fields keep the values from the order:

```json
{
  "orderId": "v12345678-01",
  "carrierId": "examplecarrier01",
  "receiver": {
    "phone": "+10000000000",
    "email": "customer@example.com",
    "deliveryWindow": {
      "name": "Morning",
      "initialDate": "2026-11-10T08:00:00.000Z",
      "finalDate": "2026-11-10T12:00:00.000Z"
    }
  }
}
```

The override follows these rules:

- Objects are merged field by field. For example, if you send only `receiver.phone`, `receiver.email` keeps the value from the order.
- The `packages` array replaces the full list of packages from the order. Its items aren't merged with the original packages.
- A field sent as `null` replaces the value from the order.
- Fields you don't send keep the values from the order.

>⚠️ Don't send fields that aren't listed in the API reference. Unsupported fields may be ignored or rejected in a future version.

## Error codes

Error responses contain the following fields:

| Field | Type | Description |
| --- | --- | --- |
| `code` | string | Error code. Use this field to handle errors in your integration. |
| `message` | string | Error description. The message follows the language in the `Accept-Language` header and can change, so don't use it to handle errors. |
| `data` | object | Additional information about the error, when available. For example, `data.errors` lists invalid fields, and `data.serviceId` contains the ID of an existing service. |

The HTTP status code and the error code are independent. Use both to handle errors in your integration.

| Code | HTTP status | Meaning | Recommended action |
| --- | --- | --- | --- |
| No code | `400` | The request body doesn't match the request schema. | Check the request body against the [API reference](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api). |
| `SHR0004B` | `401` | The token has expired. | Generate a new token and send the request again. |
| `SHR0001B` to `SHR0008B`, except `SHR0004B` | `401` | The token or the account isn't valid. | Generate a new token. If the error persists, check the account and its access. |
| `TRP0002E` | `400` | The store doesn't have settings for this carrier. | Configure the carrier in the store and send the request again. |
| `TRP0003B` | `400` | The `carrierId` field is missing or wasn't found in a delivery request. An order that isn't set for in-store pickup and is sent without `carrierId` also returns this code. | Send a valid `carrierId` returned by [List carriers](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#get-/carriers). |
| `TRP0021B` | `400` | The carrier isn't active for the store. | Enable the carrier in the store settings. |
| `TRP0022B` | `400` | The carrier isn't active on the platform. | Choose another carrier returned by [List carriers](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#get-/carriers). |
| `TRP0029B` | `403` | The API key isn't allowed to make this request. | Check the API key and the role of the user who generated it. |
| `TRP0030B` | `403` | The seller in the request doesn't match the account of the API key. | Remove the seller from the request, or use the API key of that seller. |
| `TRP0031B` | `400` | VTEX Pick and Pack is installed in the store. | Use the [Pick and Pack API](https://developers.vtex.com/docs/api-reference/pick-and-pack-api) instead. |
| `TRP0032E` | `503` | The platform couldn't check the store settings. | Retry the request with exponential backoff. |
| `TRP0033B` | `404` | The order wasn't found in the OMS for this account. | Check the `orderId` value and the account. |
| `TRP0034E` | `502` | The order data couldn't be retrieved. | Retry the request with exponential backoff. |
| `TRP0035B` | `400` | The order is canceled. | Don't create shipments for canceled orders. |
| `TRP0036B` | `400` | A pickup order was sent to an endpoint that doesn't accept it, such as the quote endpoint. | Create the pickup without `carrierId`. See [Creating a pickup](#creating-a-pickup). |
| `TRP0037B` | `400` | The Tracking app settings are incomplete, and the request doesn't contain the `sender` object. | Complete the settings in the Tracking app, or send the `sender` object in the request body. |
| `TRP0038B` | `400` | The order doesn't have a delivery address. | Add the address to the order in the OMS, or send the `receiver` address fields in the request body. |
| `TRP0039B` | `409` | A shipment of the same type already exists for this order. The ID of the existing service is returned in `data.serviceId`. | Don't create the shipment again. Use the ID in `data.serviceId`. |
| `TRP0040B` | `400` | The request body is invalid. The invalid fields are listed in `data.errors`. | Fix the fields listed in `data.errors` and send the request again. |
| `TRP0041B` | `400` | The order has more than one address. | Send the destination address in the `receiver` fields of the request body. |
| `TRP0042B` | `400` | The `metaData.carrier` field is missing in a delivery request for a broker. | Request a quote and copy the `metaData` object from `createFields` to the request body. |
| `TRP0043E` | `503` | There isn't enough time left to finish the request. | Retry the request with exponential backoff. |
| `TRP0044E` | `502` | The tracking service failed, and it isn't possible to know whether the shipment was created. | Send the same request again. See [Retries](#retries). |
| `TRP0045B` | `400` | The order isn't a pickup order. | Check the delivery channel of the order in the OMS. |
| `TRP0046B` | `404` | The carrier isn't available for the store. | Choose a carrier returned by [List carriers](https://developers.vtex.com/docs/api-reference/pick-and-pack-headless-shipment-api#get-/carriers). |
| `TRP0047B` | `400` | The carrier doesn't have a quote endpoint for the store. | Create the delivery without requesting a quote. |
| `TRP0048E` | `502` | The carrier quote couldn't be retrieved. | Retry the request with exponential backoff. If the error persists, contact [VTEX Support](https://help.vtex.com/en/support) with the request date and time. |
| `TRP0049B` | `403` | The API key can't act on behalf of the account in the `X-PNP-Account` header. | Use an API key of the main account, and check if the franchise account is linked to it. |
| `TRP0050E` | `503` | The franchise account validation couldn't be finished. | Retry the request with exponential backoff. |

### Carrier errors

When requesting a quote, the API forwards errors returned by the carrier as follows:

- Carrier `4xx` errors, except `401` and `403`, are returned with the same HTTP status and only the carrier's `code`, `message`, and `type`.
- Carrier `401`, `403`, and `5xx` errors, timeouts, network errors, and token failures return the status `502 Bad Gateway` with the error code `TRP0048E`.

## Retries

Follow these recommendations to retry requests safely:

- **After a timeout or `TRP0044E`:** Send the same shipment creation request again. If the first request created the shipment, the API returns the status `409 Conflict` with the error code `TRP0039B` and the ID of the existing service in `data.serviceId`. Save this ID and stop retrying.
- **After `5xx` errors and `429`:** For the error codes `TRP0032E`, `TRP0034E`, `TRP0043E`, and `TRP0050E`, and for the status `429 Too Many Requests`, retry the request with exponential backoff.
- **Timeout:** Requests can take up to 30 seconds. Set your HTTP client timeout to more than 30 seconds to avoid duplicate requests.
- **`400`, `403`, and `404` errors:** Don't retry the request without changing it. These errors are returned again until you fix the cause.

>ℹ️ The platform doesn't publish rate limits for this API. Keep a reasonable request rate, and use exponential backoff when you receive the status `429 Too Many Requests`.
