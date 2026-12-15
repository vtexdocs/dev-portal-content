---
title: "Using Apple Pay in a headless storefront"
slug: "using-apple-pay-in-a-headless-storefront"
hidden: false
createdAt: "2026-12-11T02:19:49.119Z"
updatedAt: "2026-12-11T02:19:49.119Z"
excerpt: "Learn how to process an Apple Pay transaction in a headless storefront using the ChasePayment connector, the Checkout API, and the Payments API."
tags:
  - Apple Pay
---

In this guide, you will learn how to let a shopper complete an express Apple Pay checkout in a headless storefront, by calling the ChasePayment connector's Apple Pay session and payment routes together with the Checkout API and the Payments API.

This flow requires the `pivotree.chase-payment-provider` app (the ChasePayment connector, running on the Chase Orbital gateway) and does not apply to other connectors, or to the native checkout's own Apple Pay features ("Apple Pay Express Checkout V6" and "Apple Pay - as Payment Method").

## Before you begin

- Create an Apple Merchant ID, validate your store domains, and generate a merchant identity certificate, as described in [Setting up Merchant ID in Apple Pay](https://developers.vtex.com/docs/guides/setting-up-merchant-id-in-apple-pay).
- Install the `pivotree.chase-payment-provider` app, and enter the merchant identity certificate and the private key in the app settings, in the `Apple Pay Certificate` and `Apple Pay Private Key` fields.

  > ⚠️ **Content gap:** The expected format for the `Apple Pay Certificate` and `Apple Pay Private Key` fields — expected from the app's own setup documentation or configuration reference — unavailable because that source was not among the sources provided for this draft.

- Configure the ChasePayment connector affiliation with the Apple Pay payment method. The connector exposes an `ApplePay Automatic settlement` field for this affiliation.
- Keep an Apple Pay payment condition active and processed by that affiliation, as in [Setting up payments with Apple Pay](https://help.vtex.com/en/docs/tutorials/setting-up-payments-with-apple-pay).

  > ⚠️ **Content gap:** Confirmation that this configuration step is required specifically for the headless flow described in this guide — expected from an official VTEX payment-conditions configuration guide — unavailable because that source was not among the sources provided for this draft.

- Integrate Apple Pay JS in the storefront frontend, running on compatible devices and browsers.
- Have an API key (`appKey` and `appToken`) ready for authenticated Checkout API and Payments API requests, as used in [Create a regular order using the Checkout API](https://developers.vtex.com/docs/guides/create-a-regular-order-using-the-checkout-api).

## Instructions

Express Apple Pay lets the shopper skip the store's own checkout screen and complete contact, address, and shipping choices directly in the Apple Pay sheet. The frontend then updates the `orderForm` with that data as the flow proceeds.

### Step 1 — Simulating the cart

1. Call the cart-simulation step described in [Create a regular order using the Checkout API](https://developers.vtex.com/docs/guides/create-a-regular-order-using-the-checkout-api) (step one) to obtain the shipping options and totals for the cart.
2. Pass the returned delivery options (for example, Regular, Upgraded, and Express Delivery) and their prices to the Apple Pay JS `Shipping options` list, so the Apple Pay sheet displays them to the shopper.

### Step 2 — Opening the Apple Pay session

1. Send a request to start the Apple Pay session:

   ```http
   POST https://{accountName}.myvtex.com/_v/secure/api/apple-pay/session
   ```

   ```json
   {
     "url": "https://apple-pay-gateway.apple.com/paymentservices/startSession",
     "workspace": "{workspace}",
     "account": "{account}",
     "merchantIdentifier": "{merchantId}",
     "initiativeContext": "{initiativeContext}",
     "displayName": "{displayName}"
   }
   ```

   | Property | Description |
   |---|---|
   | `url` | The URL used to start the Apple Pay session. |
   | `merchantIdentifier` | The Apple Pay merchant identifier. |
   | `initiativeContext` | The fully qualified domain name associated with the Apple Pay merchant identity certificate. |
   | `displayName` | The store name displayed to the shopper. |
   | `account` | The account name. Accepted by the connector, but ignored. |
   | `workspace` | The workspace name. Accepted by the connector, but ignored. |

   The connector requires `url`, `merchantIdentifier`, `displayName`, and `initiativeContext`. `account` and `workspace` are accepted in the request body, but the connector ignores them.

   > ⚠️ If any of the four required fields is missing, the connector returns a `400` response with the body `{"message": "Missing required fields"}`.

2. Pass the response, the Apple session object, to Apple Pay JS:

   ```json
   {
     "epochTimestamp": 1719947669037,
     "expiresAt": 1719951269037,
     "merchantSessionIdentifier": "{merchantSessionIdentifier}",
     "nonce": "{nonce}",
     "merchantIdentifier": "{merchantIdentifierHash}",
     "domainName": "{accountName}.myvtex.com",
     "displayName": "{displayName}",
     "signature": "{signature}",
     "operationalAnalyticsIdentifier": "{operationalAnalyticsIdentifier}",
     "retries": 0,
     "pspId": "{pspId}"
   }
   ```

   > ℹ️ This route belongs to the `pivotree.chase-payment-provider` app (the ChasePayment connector), not to a native VTEX API. It only exists in accounts with that app installed.

### Step 3 — Requesting the Apple payment and sending it for authorization

1. Collect the authorized-payment response from Apple Pay JS on the device, which contains a payment token and a shipping contact.
2. Send the payment token to the connector:

   ```http
   POST https://{accountName}.myvtex.com/_v/secure/api/apple-pay/payment
   ```

   ```json
   {
     "paymentToken": {
       "shippingContact": {
         "addressLines": ["{addressLines}"],
         "administrativeArea": "{administrativeArea}",
         "country": "{country}",
         "countryCode": "{countryCode}",
         "emailAddress": "{emailAddress}",
         "familyName": "{familyName}",
         "givenName": "{givenName}",
         "locality": "{locality}",
         "phoneticFamilyName": "",
         "phoneticGivenName": "",
         "postalCode": "{postalCode}",
         "subAdministrativeArea": "",
         "subLocality": "{subLocality}"
       },
       "token": {
         "paymentData": {
           "data": "{data}",
           "signature": "{signature}",
           "header": {
             "publicKeyHash": "{publicKeyHash}",
             "ephemeralPublicKey": "{ephemeralPublicKey}",
             "transactionId": "{transactionId}"
           },
           "version": "EC_v1"
         },
         "paymentMethod": {
           "displayName": "{displayName}",
           "network": "{network}",
           "type": "{type}"
         },
         "transactionIdentifier": "{transactionIdentifier}"
       }
     },
     "account": "{account}",
     "workspace": "{workspace}",
     "merchantIdentifier": "{merchantIdentifier}"
   }
   ```

   The connector reads only `paymentToken.token` from this body. It ignores `shippingContact`, `account`, `workspace`, and `merchantIdentifier`. It stores the Apple payment data using `token.paymentData.header.transactionId` as the storage key.

   > ⚠️ If the request body is invalid, the connector returns a `400` response with the body `{"message": "Invalid request body"}`.

3. Store the `token` value returned in the response. You need it in Step 6.

   ```json
   { "token": "{token}" }
   ```

   > ⚠️ **Content gap:** Confirmation that the returned `token` value always matches the `transactionId` key used for storage lookup during authorization — expected from the ChasePayment connector's own technical documentation — unavailable because that source was not among the sources provided for this draft.

### Step 4 — Updating the orderForm with the shopper's data

1. Check whether the shopper's email already has a role:

   ```http
   GET /api/checkout/pub/profiles
   ```

2. Add the client role data to the cart:

   ```http
   POST /api/checkout/pub/orderForm/{orderFormId}/attachments/clientProfileData
   ```

3. Add the shipping address and the selected delivery method:

   ```http
   POST /api/checkout/pub/orderForm/{orderFormId}/attachments/shippingData
   ```

   ```json
   {
     "logisticsInfo": [
       {
         "addressId": "{addressId}",
         "itemIndex": 0,
         "selectedDeliveryChannel": "delivery",
         "selectedSla": "{slaId}"
       }
     ],
     "clearAddressIfPostalCodeNotFound": false,
     "selectedAddresses": [
       {
         "addressId": "{addressId}",
         "addressType": "residential",
         "city": "{city}",
         "complement": null,
         "country": "USA",
         "geoCoordinates": [-73.99, 40.71],
         "neighborhood": null,
         "number": null,
         "postalCode": "{postalCode}",
         "receiverName": "{receiverName}",
         "reference": null,
         "state": "{state}",
         "street": "{street}",
         "addressQuery": "",
         "isDisposable": false
       }
     ]
   }
   ```

   The `logisticsInfo` array holds one object per cart item, each referencing the same `addressId` and the chosen `selectedSla`.

   > ℹ️ This endpoint name is inferred from the shape of the request body shown above, and is not stated explicitly in the source document for this guide.

### Step 5 — Placing the order

1. Call the order-placement step described in [Create a regular order using the Checkout API](https://developers.vtex.com/docs/guides/create-a-regular-order-using-the-checkout-api) (step four):

   ```http
   PUT /api/checkout/pub/orders
   ```

2. Store the returned `orderId`, `transactionId`, and the `Vtex_CHKO_Auth` cookie from the response.

   > ⚠️ After you place the order, the shopper has five minutes to complete the payment. If that time passes, the order is canceled and marked `incomplete`.

### Step 6 — Sending the payment information

1. Send the Apple Pay token to the orderForm:

   ```http
   POST /api/checkout/pub/orderForm/{orderFormId}/attachments/paymentData
   ```

2. Send the payment information to the transaction, using `fields.token` set to the value you stored in Step 3:

   ```http
   POST /api/payments/transactions/{transactionId}/payments
   ```

   ```json
   [
     {
       "paymentSystem": 69,
       "paymentSystemName": "Apple Pay",
       "group": "ApplePayPaymentGroup",
       "installments": 1,
       "installmentsInterestRate": 0,
       "installmentsValue": 2663,
       "value": 2663,
       "referenceValue": 2663,
       "fields": {
         "token": "{token}"
       },
       "id": "{account}",
       "interestRate": 0,
       "installmentValue": 2663,
       "transaction": {
         "id": "{transactionId}",
         "merchantName": "{account}"
       },
       "currencyCode": "USD",
       "originalPaymentIndex": 0
     }
   ]
   ```

3. Confirm that `value`, `referenceValue`, and the other monetary fields in this request match the values you sent when placing the order in Step 5.

   > ℹ️ The connector identifies Apple Pay by the payment method name `Apple Pay`, and authorizes the payment directly with the Chase gateway, using the data it stored in Step 3. This bypasses Secure Proxy.

### Step 7 — Requesting order processing

1. Call the order-processing step described in [Create a regular order using the Checkout API](https://developers.vtex.com/docs/guides/create-a-regular-order-using-the-checkout-api) (step six):

   ```http
   POST /api/checkout/pub/gatewayCallback/{orderGroup}
   ```

The order now shows the Apple Pay payment as authorized and processed, matching the outcome of a regular order placed through the Checkout API.
