---
title: "Implementing Search Delivery Filters in Store Framework"
slug: "search-delivery-filters-store-framework"
hidden: false
excerpt: "Learn how to display Search Delivery Filters in the search sidebar of Store Framework stores."
createdAt: "2026-12-03T00:00:00.000Z"
updatedAt: "2026-12-03T00:00:00.000Z"
seeAlso:
 - "/docs/guides/search-delivery-filters"
 - "/docs/guides/setting-up-delivery-promise-components"
 - "/docs/apps/vtex.search-result"
---

This guide explains how to display [Search Delivery Filters](https://developers.vtex.com/docs/guides/search-delivery-filters) in the search sidebar of [Store Framework](https://developers.vtex.com/docs/guides/store-framework) stores. Available as a paid feature in the [VTEX Discovery](https://vtex-ucp-gma6zkqm.manus.space/) pack, these filters let shoppers refine search results by shipping method, [Delivery Options](https://help.vtex.com/en/docs/tutorials/delivery-options), and delivery timeframe.

To learn how each filter group works and how filters are combined, see [Search Delivery Filters](https://developers.vtex.com/docs/guides/search-delivery-filters).

## Before you begin

- Set up Delivery Promise in your store as described in [Setting up Delivery Promise components](https://developers.vtex.com/docs/guides/setting-up-delivery-promise-components).
- To use the Delivery Options filter, create the Delivery Options in the VTEX Admin, at **Shipping > Delivery Options**. For detailed instructions, see [Delivery Options](https://help.vtex.com/en/docs/tutorials/delivery-options).
- Get to know the props of the [Search Result](https://developers.vtex.com/docs/apps/vtex.search-result) app that configure the delivery filters: `showDeliveryPromiseFacets`, `hiddenFacets`, and `availableShippingValues`. You configure them in the [Instructions](#instructions) section.
 
## Instructions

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

3. Use the `showDeliveryPromiseFacets` prop to control whether the delivery filters appear in each flexible search layout. By default, the filters appear automatically whenever the page contains a Delivery Promise block, such as the [`shopper-location-setter`](https://developers.vtex.com/docs/guides/setting-up-delivery-promise-components#step-3---display-a-location-selector) block.

   The `showDeliveryPromiseFacets` prop controls the three [filter groups](https://developers.vtex.com/docs/guides/search-delivery-filters#available-filters) (`shipping`, `dynamic-estimate`, and `delivery-options`) together. There is no separate prop for each group. Set it to `true` to show all three groups, as long as the search returns them, or to `false` to hide all three. To hide only specific groups, see the `hiddenFacets` prop in the next step.

   > ℹ️ The `showShippingMethodFacet` prop is deprecated. It still works and has the same effect as `showDeliveryPromiseFacets`, but we recommend using `showDeliveryPromiseFacets` in new implementations.

4. (Optional) Use the `hiddenFacets` prop with the `delivery-promise` key in the same layout blocks to hide specific delivery filter groups. This prop supports the following options:

   - `hideAll`: When `true`, hides all delivery filter groups.
   - `hiddenGroups`: List of groups to hide. Each item must have a `name` property with one of the following values: `shipping`, `dynamic-estimate`, or `delivery-options`.

   The same prop also applies to the `search-not-found-layout` block.

   The following example hides the shipping method filter, showing only the Delivery Options and dynamic estimate filters:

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

   The following example shows only the Delivery Options filter:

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

   The following example uses an explicit list with the default options plus `pickup-all`:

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
