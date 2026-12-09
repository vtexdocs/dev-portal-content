---
title: 'Import customer data'
slug: 'import-customer-data'
excerpt: 'Learn how to import customer profiles and addresses from external systems into VTEX using the Master Data v1 API and the CL and AD data entities.'
hidden: false
createdAt: '2022-05-16T23:39:31.746Z'
updatedAt: '2026-12-08T18:30:00.000Z'
---

When implementing an ecommerce project, it may be necessary to import customer data from other systems, such as Customer Relationship Management (CRM) applications.

The **Checkout** module stores shopper data in [**Master Data v1**](https://help.vtex.com/en/tutorial/master-data--4otjBnR27u4WUIciQsmkAw) by default. Because of this, using the [**Master Data v1** API](https://developers.vtex.com/docs/api-reference/masterdata-api) is the best way to integrate your customer database into VTEX.

In this guide, you can learn how to import customer data to VTEX. Learn more about Master Data and its features in the [Master Data developers guide](https://developers.vtex.com/docs/guides/master-data-how-it-works).

>ℹ️ Importing your customers' data will also enable automatic fill-in at checkout for those customers. Learn more about [SmartCheckout - Customer information automatic fill-in](https://help.vtex.com/en/tutorial/smartcheckout-preenchimento-automatico-de-dados-do-cliente--2Nuu3xAFzdhIzJIldAdtan#)

## Data entities

**Master Data v1** leverages the concept of [data entities](https://help.vtex.com/en/tutorial/master-data--4otjBnR27u4WUIciQsmkAw#data-entities) to allow for highly customizable databases. These work as tables, where each document (profile or address) is saved as a row.

There are two native data entities you must use for this integration:

- `CL`: shopper profiles.
- `AD`: shopper addresses.

## Integration

The basic operations you will need to import customer data are:

- [creating new customer profiles](#create-new-customer-profile).
- [creating addresses](#create-new-address).

Depending on your project’s architecture, it may also be important to:

- [Retrieve customer data](#retrieve-customer-data).
- [Edit customer data](#edit-customer-data).

### Create new customer profile

To register a new customer profile, use the [Create new document](https://developers.vtex.com/docs/api-reference/masterdata-api#post-/api/dataentities/-acronym-/documents) for the `CL` data entity.

>❗ When creating a new document, the response returns the customer ID in two forms: `Id`, with the `CL-` prefix, and `DocumentId`, without it. Save the `DocumentId` value, which is also the last segment of `Href`, and associate it with the customer’s ID in your source database. In the following example, it is `b345cbda-e489-11e6-94f4-0ac138d2d42e`. You will use it as `userId` when [registering addresses](#create-new-address).

#### Creating customer profile request example

POST

```
https://{accountName}.{environment}.com.br/api/dataentities/CL/documents
```

Request body

```json
{
  "email": "clark.kent@examplemail.com",
  "firstName": "Clark",
  "lastName": "Kent",
  "phone": "+12025550195",
  "documentType": "CPF",
  "document": "12345678900",
  "isCorporate": false,
  "isNewsletterOptIn": false,
  "localeDefault": "en-US"
}
```

Response

```json
{
  "Id": "CL-b345cbda-e489-11e6-94f4-0ac138d2d42e",
  "Href": "http://api.vtex.com/my-store-name/dataentities/CL/documents/b345cbda-e489-11e6-94f4-0ac138d2d42e",
  "DocumentId": "b345cbda-e489-11e6-94f4-0ac138d2d42e"
}
```

### Create new address

To register a new customer address, use the [Create new document](https://developers.vtex.com/docs/api-reference/masterdata-api#post-/api/dataentities/-acronym-/documents) endpoint for the `AD` data entity.

When sending address fields, follow these format rules:

- `addressType`: Use `residential`, `commercial`, or `invoice`, written exactly as shown. For **B2B Buyer Portal**, use `commercial` for shipping addresses and `invoice` for billing addresses. The other address types used in the **Checkout** `orderForm` (`pickup`, `search`, `giftRegistry`, and `inStore`) aren't saved to the shopper's profile. Learn more in [Disposable addresses](https://developers.vtex.com/docs/guides/orderform-fields#disposable-addresses).
- `country`: Three-letter [ISO 3166-1 alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) country code (for example, `USA` or `BRA`).
- `postalCode`: Postal code matching the format of the address's country (for example, `00000` for addresses in the USA).

>ℹ️ **Master Data** saves the `AD` document as sent and does not validate its content. Instead, **Checkout** checks the address against the rules of the address's country when loading the shopper's profile for automatic fill-in and again when the order is placed. For automatic fill-in, the profile and address must be complete for that country, including `addressName`, `addressType`, `country`, `state`, `street`, `receiverName`, and `postalCode` or `geoCoordinates` (some countries require additional fields). If the address is incomplete or invalid, **Checkout** does not fill in the imported data automatically (see `isComplete` in [Get client profile by email](https://developers.vtex.com/docs/api-reference/checkout-api#get-/api/checkout/pub/profiles) and [SmartCheckout - Customer information automatic fill-in](https://help.vtex.com/en/docs/tutorials/smartcheckout-customer-information-automatic-fill-in)). The shopper must enter the data again at checkout, and placing an order with an invalid address returns the `ORD006` error in [Checkout error codes](https://developers.vtex.com/docs/guides/checkout-error-codes).

>⚠️ Note that the `userId` in the request body is the customer ID without the `CL-` prefix, obtained when [creating a customer profile](#create-new-customer-profile). Make sure to send it to associate the address with the corresponding customer.

#### Creating new address request example

POST

```
https://{accountName}.{environment}.com.br/api/dataentities/AD/documents
```

Request body

```json
{
  "addressName": "My House",
  "addressType": "residential",
  "city": "Metropolis",
  "complement": "",
  "country": "USA",
  "postalCode": "11375",
  "receiverName": "Clark Kent",
  "reference": null,
  "state": "MP",
  "street": "Baker Street",
  "neighborhood": "Upper east side",
  "number": "21",
  "userId": "b345cbda-e489-11e6-94f4-0ac138d2d42e"
}
```

### Retrieve customer data

If you need to retrieve customer information after you have imported it to VTEX, you can use one of these endpoints:

- [Search documents](https://developers.vtex.com/docs/api-reference/masterdata-api#get-/api/dataentities/-acronym-/search): more direct solution for fetching a single document, while also being able to return multiple results.
- [Scroll documents](https://developers.vtex.com/docs/api-reference/masterdata-api#get-/api/dataentities/-acronym-/scroll): useful if you want to fetch multiple documents spread across multiple requests.

>ℹ️ These requests allow you to filter and sort data by any of the documents’ fields. You can also request that only certain pieces of information be returned, instead of the complete documents. See [Search documents](https://developers.vtex.com/docs/api-reference/masterdata-api#get-/api/dataentities/-acronym-/search) and [Scroll documents](https://developers.vtex.com/docs/api-reference/masterdata-api#get-/api/dataentities/-acronym-/scroll) to learn more.

## Edit customer data

Once your store is up and running, your customers can update their profile information in the [My Account](https://help.vtex.com/en/tutorial/how-does-my-account-work--2BQ3GiqhqGJTXsWVuio3Xh#) section and it will be automattically updated in the documents you have created with the Master Data v1 API. So many integrations will not have to deal with customer data maintenance.

However, if you need to implement such an integration, you can use the [Update partial document API endpoint](https://developers.vtex.com/docs/api-reference/masterdata-api#patch-/api/dataentities/-acronym-/documents/-id-).

### Updating customer profile request example

```bash
PATCH
https://{accountName}.{environment}.com.br/api/dataentities/CL/documents/{id}
```

Request body

```json
{
  "phone": "+12025550195",
  "isNewsletterOptIn": false
}
```

### Updating address request example

```bash
PATCH
https://{accountName}.{environment}.com.br/api/dataentities/AD/documents/{id}
```

Request body

```json
{
  "street": "Market Street",
  "neighborhood": "South side",
  "number": "27",
}
```
