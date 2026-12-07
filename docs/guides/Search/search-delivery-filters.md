---
title: "Search Delivery Filters"
slug: "search-delivery-filters"
hidden: false
excerpt: "Learn how to let shoppers filter search results by shipping method, Delivery Options, and delivery timeframe in Store Framework and headless stores."
createdAt: "2026-12-01T00:00:00.000Z"
updatedAt: "2026-12-03T00:00:00.000Z"
seeAlso:
 - "/docs/guides/search-delivery-filters-store-framework"
 - "/docs/guides/search-delivery-filters-headless"
 - "/docs/guides/setting-up-delivery-promise-components"
 - "/docs/guides/delivery-promise-for-headless-stores"
 - "/docs/guides/faststore/delivery-promise-implementation"
---

Search Delivery Filters let shoppers refine search results by how and when they can receive their products. Available as a paid feature in the [VTEX Discovery](https://help.vtex.com/en/docs/guides/vtex-discovery) pack, these filters use [Delivery Promise](https://help.vtex.com/en/docs/tutorials/delivery-promise) data to let shoppers filter products by shipping method (delivery or pickup), by the [Delivery Options](https://help.vtex.com/en/docs/tutorials/delivery-options) your store offers, such as "Express Delivery", and by delivery timeframe, such as same-day or next-day.

This guide explains how the delivery filters work. To implement them, see [Implementing Search Delivery Filters](#implementing-search-delivery-filters).

> ℹ️ If your store uses [FastStore](https://developers.vtex.com/docs/guides/faststore), see [Managing Delivery Promise filters and labels](https://developers.vtex.com/docs/guides/faststore/delivery-promise-implementation#managing-delivery-promise-filters-and-labels).

## Before you begin

Delivery filters depend on the shopper's location and on the Delivery Options configured in your store. Before implementing them, complete the following steps:

1. Implement Delivery Promise in your store.
   - For Store Framework stores, see [Setting up Delivery Promise components](https://developers.vtex.com/docs/guides/setting-up-delivery-promise-components).
   - For headless stores, see [Delivery Promise for headless stores](https://developers.vtex.com/docs/guides/delivery-promise-for-headless-stores).
2. Review the Delivery Options in the [Delivery Promise activation flow](https://help.vtex.com/en/docs/tutorials/activate-delivery-promise) and create them in the VTEX Admin, at **Storefront > Intelligent Search**. For detailed instructions, see [Delivery Options](https://help.vtex.com/en/docs/tutorials/delivery-options).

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

## Implementing Search Delivery Filters

Follow the guide that matches your storefront:

- **Store Framework:** [Implementing Search Delivery Filters in Store Framework](https://developers.vtex.com/docs/guides/search-delivery-filters-store-framework)
- **Headless:** [Implementing Search Delivery Filters in headless stores](https://developers.vtex.com/docs/guides/search-delivery-filters-headless)
- **FastStore:** [Managing Delivery Promise filters and labels](https://developers.vtex.com/docs/guides/faststore/delivery-promise-implementation#managing-delivery-promise-filters-and-labels)
