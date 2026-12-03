---
title: "Search Delivery Filters"
slug: "search-delivery-filters"
hidden: false
excerpt: "Learn how to let shoppers filter search results by shipping method, Delivery Options, and delivery timeframe in Store Framework and headless stores."
createdAt: "2026-12-01T00:00:00.000Z"
updatedAt: "2026-12-02T00:00:00.000Z"
seeAlso:
 - "/docs/guides/setting-up-delivery-promise-components"
 - "/docs/guides/delivery-promise-for-headless-stores"
 - "/docs/guides/faststore/delivery-promise-implementation"
---

Search Delivery Filters let shoppers refine search results by how and when they can receive their products. With [Delivery Promise](https://help.vtex.com/en/docs/tutorials/delivery-promise) enabled, shoppers can filter products by shipping method (delivery or pickup), by the [Delivery Options](https://help.vtex.com/en/docs/tutorials/delivery-options) your store offers, such as "Express Delivery", and by delivery timeframe, such as same-day or next-day.

This guide explains how the delivery filters work and how to implement them in [Store Framework](#store-framework-stores) and [headless](#headless-stores) stores.

> ⚠️ The Delivery Options (`delivery-options`) and dynamic estimate (`dynamic-estimate`) filters are paid features included in the [VTEX Discovery](https://vtex-ucp-gma6zkqm.manus.space/) pack.

> ℹ️ If your store uses [FastStore](https://developers.vtex.com/docs/guides/faststore), see [Managing Delivery Promise filters and labels](https://developers.vtex.com/docs/guides/faststore/delivery-promise-implementation#managing-delivery-promise-filters-and-labels).

## Before you begin

Delivery filters depend on the shopper's location and on the Delivery Options configured in your store. Before implementing them, complete the following steps:

1. Implement Delivery Promise in your store.
   - For Store Framework stores, see [Setting up Delivery Promise components](https://developers.vtex.com/docs/guides/setting-up-delivery-promise-components).
   - For headless stores, see [Delivery Promise for headless stores](https://developers.vtex.com/docs/guides/delivery-promise-for-headless-stores).
2. Review the Delivery Options in the [Delivery Promise activation flow](https://help.vtex.com/en/docs/tutorials/activate-delivery-promise) and create them in the VTEX Admin, at **Shipping > Delivery Options**. For detailed instructions, see [Delivery Options](https://help.vtex.com/en/docs/tutorials/delivery-options).

## Available filters

Delivery filters are organized into three groups:

| Group | What it filters | Example values |
| ------------------ | --------------- | -------------- |
| `shipping` | Products by shipping method. | Delivery, pickup point, nearby pickup |
| `delivery-options` | Products that can be fulfilled by the Delivery Options configured by the merchant in the Admin. | "Express Delivery", "Scheduled Delivery" |
| `dynamic-estimate` | Products that can be delivered or picked up within a fixed timeframe. | "Same day", "Next day" |

### Delivery Options vs. dynamic estimate

Although both filters relate to delivery time, they work differently:

- **Delivery Options (`delivery-options`):** Each filter value corresponds to a Delivery Option the merchant created and named in the Admin. The shopper filters by a specific commercial offer, such as "Express Delivery", regardless of the exact timeframe behind it.
- **Dynamic estimate (`dynamic-estimate`):** The filter values are fixed timeframes (`same-day` and `next-day`), not configured by the merchant. Dynamic estimates are computed in real time during the search, based on the store's logistics operations, the time of day, and any product properties that might affect them. When the shopper selects a timeframe, the search identifies which Delivery Options can meet it for the shopper's location and shipping method, and filters the results as if those Delivery Options had been selected.

Use Delivery Options when you want to highlight the delivery offers you've named and configured, and use dynamic estimate when you want shoppers to filter by how soon they receive their products.

### Filter combinations

When shoppers apply filters, the search combines them according to the following rules:

- **Facets of the same type → OR (union):** When multiple values of the same facet are applied, the search returns the union of all products matching any of those values.
- **Facets of different types → AND (intersection):** When different facet types are combined, the search returns only the products that satisfy all selected facet conditions simultaneously.

This results in the following behavior when using Delivery Options and dynamic estimates:

- **Multiple Delivery Options → OR (union):** The search returns all products that match any of the Delivery Options selected by the shopper.
- **Dynamic estimate + Delivery Option → AND (intersection):** The search returns only the products that satisfy both the selected dynamic estimate and the chosen Delivery Option.

### Why a filter option may not appear

The search only returns the filter options available for the shopper's location. As a result, a Delivery Option or timeframe may not appear in the filters in the following scenarios:

- The shopper hasn't set a location yet.
- No product in the search results can be fulfilled by that Delivery Option or within that timeframe for the shopper's location.
- The Delivery Option isn't configured or active in the Admin.
- In Store Framework stores, the filter group is hidden by `showDeliveryPromiseFacets: false` or by the `hiddenFacets` configuration.

## Store Framework stores

To display delivery filters in the search sidebar, configure the [Search Result](https://developers.vtex.com/docs/apps/vtex.search-result) app as described below.

1. In your theme's `manifest.json`, add the `search-result` app as a dependency:

   ```json
    "dependencies": {
        "vtex.search-result": "3.x"
    }
   ```

2. Make sure your theme uses either the `search-result-layout.desktop` or the `search-result-layout.mobile` block, depending on the layout. Inside these layouts, include the `filter-navigator.v3` block so the sidebar can render filters:

   ```json store/search.json
   {
     "store.search#default": {
       "blocks": ["search-result-layout"]
     },
     "search-result-layout": {
       "children": [
         "search-result-layout.desktop",
         "search-result-layout.mobile"
       ]
     },
     "search-result-layout.desktop": {
       "children": ["filter-navigator.v3", "search-content"],
       "props": {
         "showDeliveryPromiseFacets": true
       }
     },
     "search-result-layout.mobile": {
       "children": ["filter-navigator.v3", "search-content"],
       "props": {
         "showDeliveryPromiseFacets": true
       }
     }
   }
   ```

3. Use the `showDeliveryPromiseFacets` prop to control whether the delivery filters appear in each flexible search layout. By default, the filters appear automatically whenever the page contains a Delivery Promise block, such as the [`shopper-location-setter`](https://developers.vtex.com/docs/guides/setting-up-delivery-promise-components#step-3---display-a-location-selector) block. Set the prop to `true` to show the filters, or to `false` to hide them.

   The `showDeliveryPromiseFacets` prop controls the three [filter groups](#available-filters) (`shipping`, `dynamic-estimate`, and `delivery-options`) together. There is no separate prop for each group. When set to `true`, the prop shows all three groups, as long as the search returns them. When set to `false`, it hides all three. To hide only specific groups, see the `hiddenFacets` configuration in the next item.

   > ℹ️ The `showShippingMethodFacet` prop is deprecated. It still works and has the same effect as `showDeliveryPromiseFacets`, but we recommend using `showDeliveryPromiseFacets` in new implementations.

4. Optionally, use the `hiddenFacets` prop with the `delivery-promise` key in the same layout blocks to hide specific delivery filter groups. This configuration supports the following options:

   - `hideAll`: When `true`, hides all delivery filter groups.
   - `hiddenGroups`: List of groups to hide. Each item must have a `name` property with one of the following values: `shipping`, `dynamic-estimate`, or `delivery-options`.

   The same configuration also applies to the `search-not-found-layout` block.

   Example showing only the Delivery Options and dynamic estimate filters, hiding the shipping method filter:

   ```json
   "search-result-layout.desktop": {
     "children": ["filter-navigator.v3", "search-content"],
     "props": {
       "showDeliveryPromiseFacets": true,
       "hiddenFacets": {
         "delivery-promise": {
           "hiddenGroups": [{ "name": "shipping" }]
         }
       }
     }
   }
   ```

   Example showing only the Delivery Options filter:

   ```json
   "search-result-layout.desktop": {
     "children": ["filter-navigator.v3", "search-content"],
     "props": {
       "showDeliveryPromiseFacets": true,
       "hiddenFacets": {
         "delivery-promise": {
           "hiddenGroups": [{ "name": "shipping" }, { "name": "dynamic-estimate" }]
         }
       }
     }
   }
   ```

5. Optionally, use the `availableShippingValues` prop in the same layout blocks to define which shipping options to display in the `shipping` filter group. If you don't define this prop or set it to an empty array, the system uses the default options: `delivery`, `pickup-in-point`, and `pickup-nearby`. When you provide a non-empty array, it replaces the default entirely and shows only the specified values. Supported values correspond to the search API facet names: `delivery`, `pickup-in-point`, `pickup-nearby`, `pickup-all`.

   Example with an explicit list (same as the default) plus `pickup-all`:

   ```json
   "search-result-layout.desktop": {
     "children": ["filter-navigator.v3", "search-content"],
     "props": {
       "showDeliveryPromiseFacets": true,
       "availableShippingValues": [
         "delivery",
         "pickup-in-point",
         "pickup-nearby",
         "pickup-all"
       ]
     }
   }
   ```

> ℹ️ Repeat the configurations from items 3 to 5 in the `search-result-layout.mobile` block to apply them to the mobile layout.

After configuring the filters, validate them in your development workspace before making them public, as described in [Setting up Delivery Promise components](https://developers.vtex.com/docs/guides/setting-up-delivery-promise-components#step-4---validate-the-experience-in-the-development-workspace).

## Headless stores

In headless stores, you apply delivery filters as facets in the `GET` [Search products (v1)](https://developers.vtex.com/docs/api-reference/intelligent-search-api-v1#get-/product-search/-facets-) endpoint from Intelligent Search API v1. To filter by shipping method, see [Filtering by shipping method](https://developers.vtex.com/docs/guides/delivery-promise-for-headless-stores#filtering-by-shipping-method).

All requests must include the delivery promise information parameters (`deliveryZonesHash` and `pickupPointsHash`). To obtain them, see [Gathering delivery promise information](https://developers.vtex.com/docs/guides/gathering-delivery-promise-information).

> ⚠️ When filtering by shipping method (`shipping`), Delivery Options (`delivery-options`), or dynamic estimates (`dynamic-estimate`), set the `hideUnavailableItems` query parameter to `true`. Otherwise, products that are unavailable for the selected filter may be displayed. Learn more in [Delivery Promise for headless stores](https://developers.vtex.com/docs/guides/delivery-promise-for-headless-stores#additional-parameters).

### Delivery filter parameters

| Facet | Description | Example |
| :---- | :---- | :---- |
| `delivery-options` | [Delivery Option](https://help.vtex.com/en/docs/tutorials/delivery-options) ID or IDs to be filtered. The ID can be obtained in the VTEX Admin, at **Shipping > Delivery Options**. It must always be combined with the delivery promise information parameters. Multiple entries of this filter can be used in the request to search for multiple Delivery Options. | `/delivery-options/express-option-id?deliveryZonesHash=0ecce2ea9d3b57d4ef994efba4fe3ee9&pickupPointsHash=0b79d8a9979a5f4f5f30a7849da5da16` |
| `dynamic-estimate` | Selects Delivery Options that can meet the requested delivery or pickup timeframe. It must always be used together with the delivery promise information parameters and `shipping`. Possible values: `same-day`, `next-day`. It dynamically identifies which Delivery Options for the given delivery promise information and `shipping` facet can meet the requested timeframe, and then filters the search as if those Delivery Options had been manually passed as filters. | `/shipping/delivery/dynamic-estimate/same-day?deliveryZonesHash=0ecce2ea9d3b57d4ef994efba4fe3ee9&pickupPointsHash=0b79d8a9979a5f4f5f30a7849da5da16` |

### Filtering by Delivery Options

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

### Filtering by dynamic estimates

To filter by a dynamic estimate, use the `dynamic-estimate` facet. The possible values are `same-day` and `next-day`.

#### Same-day delivery

Filters the search for products that can be delivered or picked up at the location specified in the delivery promise information on the **same day**.

Example:

```txt
https://{{accountName}}.vtexcommercestable.com.br/api/intelligent-search/v1/product-search/dynamic-estimate/same-day?sc=1&deliveryZonesHash=0ecce2ea9d3b57d4ef994efba4fe3ee9&pickupPointsHash=0b79d8a9979a5f4f5f30a7849da5da16
```

#### Next-day delivery

Filters the search for products that can be delivered or picked up at the location specified in the delivery promise information on the **next day**.

Example:

```txt
https://{{accountName}}.vtexcommercestable.com.br/api/intelligent-search/v1/product-search/dynamic-estimate/next-day?sc=1&deliveryZonesHash=0ecce2ea9d3b57d4ef994efba4fe3ee9&pickupPointsHash=0b79d8a9979a5f4f5f30a7849da5da16
```

### Implementing sidebar filters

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
