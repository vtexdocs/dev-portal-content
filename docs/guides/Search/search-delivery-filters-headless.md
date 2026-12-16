---
title: "Implementing Search Delivery Filters in headless stores"
slug: "search-delivery-filters-headless"
hidden: false
excerpt: "Learn how to filter search results by Delivery Options and delivery timeframe and build sidebar filters in headless stores."
createdAt: "2026-12-03T00:00:00.000Z"
updatedAt: "2026-12-03T00:00:00.000Z"
seeAlso:
 - "/docs/guides/search-delivery-filters"
 - "/docs/guides/delivery-promise-for-headless-stores"
 - "/docs/guides/gathering-delivery-promise-information"
---

This guide explains how to implement [Search Delivery Filters](https://developers.vtex.com/docs/guides/search-delivery-filters) in [headless](https://developers.vtex.com/docs/guides/headless-commerce) stores using [Intelligent Search API v1](https://developers.vtex.com/docs/api-reference/intelligent-search-api-v1). Available as a paid feature in the [VTEX Discovery](https://help.vtex.com/en/docs/guides/vtex-discovery) pack, these filters let shoppers refine search results by [Delivery Options](https://help.vtex.com/en/docs/tutorials/delivery-options) and delivery timeframe.

To learn how each filter group works and how filters are combined, see [Search Delivery Filters](https://developers.vtex.com/docs/guides/search-delivery-filters).

## Before you begin

- Implement Delivery Promise in your store as described in [Delivery Promise for headless stores](https://developers.vtex.com/docs/guides/delivery-promise-for-headless-stores).
- To use the Delivery Options filter, create the Delivery Options in the VTEX Admin, at **Storefront > Intelligent Search**. For detailed instructions, see [Delivery Options](https://help.vtex.com/en/docs/tutorials/delivery-options).

## Using delivery filter parameters

In headless stores, you apply delivery filters as facets in the `GET` [Search products (v1)](https://developers.vtex.com/docs/api-reference/intelligent-search-api-v1#get-/product-search/-facets-) endpoint from Intelligent Search API v1. To filter by shipping method, see [Filtering by shipping method](https://developers.vtex.com/docs/guides/delivery-promise-for-headless-stores#filtering-by-shipping-method).

All requests must include the delivery promise information parameters (`deliveryZonesHash` and `pickupPointsHash`). To obtain them, see [Gathering delivery promise information](https://developers.vtex.com/docs/guides/gathering-delivery-promise-information).

> ⚠️ When filtering by shipping method (`shipping`), Delivery Options (`delivery-options`), or dynamic estimates (`dynamic-estimate`), set the `hideUnavailableItems` query parameter to `true`. Otherwise, products that are unavailable for the selected filter may be displayed. Learn more in [Delivery Promise for headless stores](https://developers.vtex.com/docs/guides/delivery-promise-for-headless-stores#additional-parameters).

| Facet | Description | Example |
| :---- | :---- | :---- |
| `delivery-options` | [Delivery Option](https://help.vtex.com/en/docs/tutorials/delivery-options) ID or IDs to be filtered. The ID can be obtained in the VTEX Admin, at **Storefront > Intelligent Search**. It must always be combined with the delivery promise information parameters. Multiple entries of this filter can be used in the request to search for multiple Delivery Options. | `/delivery-options/express-option-id?deliveryZonesHash=0ecce2ea9d3b57d4ef994efba4fe3ee9&pickupPointsHash=0b79d8a9979a5f4f5f30a7849da5da16` |
| `dynamic-estimate` | Selects Delivery Options that can meet the requested delivery or pickup timeframe. It must always be used together with the delivery promise information parameters and `shipping`. Possible values: `same-day`, `next-day`. It dynamically identifies which Delivery Options for the given delivery promise information and `shipping` facet can meet the requested timeframe, and then filters the search as if those Delivery Options had been manually passed as filters. | `/shipping/delivery/dynamic-estimate/same-day?deliveryZonesHash=0ecce2ea9d3b57d4ef994efba4fe3ee9&pickupPointsHash=0b79d8a9979a5f4f5f30a7849da5da16` |

## Filtering by Delivery Options

To filter by a Delivery Option, use the `delivery-options` facet. Its value must be the ID of one of the Delivery Options configured in your store.

Example:

```txt
https://{{accountName}}.vtexcommercestable.com.br/api/intelligent-search/v1/product-search/delivery-options/express-option-id?sc=1&deliveryZonesHash=0ecce2ea9d3b57d4ef994efba4fe3ee9&pickupPointsHash=0b79d8a9979a5f4f5f30a7849da5da16
```

You can also filter for multiple Delivery Options by including multiple entries for the `delivery-options` facet in the request.

Example:

```txt
https://{{accountName}}.vtexcommercestable.com.br/api/intelligent-search/v1/product-search/delivery-options/one-week-option-id/delivery-options/one-day-option-id?sc=1&deliveryZonesHash=0ecce2ea9d3b57d4ef994efba4fe3ee9&pickupPointsHash=0b79d8a9979a5f4f5f30a7849da5da16
```

## Filtering by dynamic estimates

To filter by a dynamic estimate, use the `dynamic-estimate` facet. The possible values are `same-day` and `next-day`.

### Same-day delivery

Filters the search for products that can be delivered or picked up at the location specified in the delivery promise information on the **same day**.

Example:

```txt
https://{{accountName}}.vtexcommercestable.com.br/api/intelligent-search/v1/product-search/dynamic-estimate/same-day?sc=1&deliveryZonesHash=0ecce2ea9d3b57d4ef994efba4fe3ee9&pickupPointsHash=0b79d8a9979a5f4f5f30a7849da5da16
```

### Next-day delivery

Filters the search for products that can be delivered or picked up at the location specified in the delivery promise information on the **next day**.

Example:

```txt
https://{{accountName}}.vtexcommercestable.com.br/api/intelligent-search/v1/product-search/dynamic-estimate/next-day?sc=1&deliveryZonesHash=0ecce2ea9d3b57d4ef994efba4fe3ee9&pickupPointsHash=0b79d8a9979a5f4f5f30a7849da5da16
```

## Implementing sidebar filters

In headless implementations, you must manually retrieve and render filters using VTEX Intelligent Search APIs. For example, inside a filter sidebar, where you want users to refine results based on shipping method or pickup location.

You can retrieve available filters using the `GET` [List filters for a search (v1)](https://developers.vtex.com/docs/api-reference/intelligent-search-api-v1#get-/facets/-facets-) endpoint and use the response to build a custom filter UI in your headless storefront. For example, mapping `name: "pickup-in-point"` to a checkbox labeled **Pickup in store**.

> ⚠️ Delivery-related filters (for example, `delivery` and `pickup-in-point`) are included in the `facets` response. These are tied to the user's shipping context. Make sure the delivery promise parameters (`deliveryZonesHash`, `pickupPointsHash`) are passed correctly in your requests.

**Example request:**

```txt
GET https://{{accountName}}.vtexcommercestable.com.br/api/intelligent-search/v1/facets?sc=1&query=moisturizer
```

**Example response:**

```json
{
  "facets": [
    {
      "name": "Shipping Method",
      "values": [
        { "id": "delivery", "name": "Delivery", "quantity": 142 },
        { "id": "pickup-in-point", "name": "Pickup in Store", "quantity": 37 }
      ]
    },
    {
      "name": "Pickup Location",
      "values": [
        { "id": "vtex-botafogo", "name": "VTEX Botafogo", "quantity": 12 },
        { "id": "vtex-sp", "name": "VTEX Sao Paulo", "quantity": 8 }
      ]
    }
  ]
}
```
