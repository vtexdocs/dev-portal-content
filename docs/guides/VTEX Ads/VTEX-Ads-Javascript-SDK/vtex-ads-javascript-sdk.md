---
title: "VTEX Ads JavaScript SDK"
slug: "vtex-ads-javascript-sdk"
excerpt: "JavaScript libraries designed to integrate VTEX's advertising platform into your storefront with tools to request, fetch, and display sponsored products."
hidden: false
createdAt: "2025-12-02T00:00:00.000Z"
updatedAt: "2026-12-02T02:03:38.000Z"
---

The VTEX Ads SDK is a set of JavaScript libraries designed to integrate VTEX's advertising platform into your storefront. It provides tools to request, fetch, and display sponsored products with minimal effort.

The VTEX Ads SDK consists of three main packages:

- **`@vtex/ads-core`** - Core functionality for any JavaScript environment
- **`@vtex/ads-react`** - React-specific components and hooks
- **`@vtex/ads-stories`** - Story ads web component (`<vtex-ads-story-carousel>`) for any HTML5 storefront

## Core concepts

### Advertisement types

The SDK supports different types of advertisements:

- **Sponsored Products** - Product listings with sponsored placement
- **Story ads** - Story-format advertisements displayed in a carousel. Story ads are off by default: open a ticket with [**VTEX Support**](https://help.vtex.com/en/tutorial/how-does-vtex-support-work--2eAT5EyOvaLoHdIWDVaxC3) to request enablement, then select **Story** in **Settings** > **Ad types** and **Settings** > **Advertisers** on the [**VTEX Ads** platform](https://app.ads.vtex.com/). For more information, see [Installing @vtex/ads-stories](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart).
- **Banners** - Display advertisements (coming soon)
- **Sponsored Brands** - Brand-focused advertisements (coming soon)

Banners and sponsored brands are already available through the VTEX Ads API. To request them, see [Retrieving ads](https://developers.vtex.com/docs/guides/retrieving-ads) and [Getting started with VTEX Ads API](https://developers.vtex.com/docs/guides/getting-started-with-vtex-ads-api).

### Placements

Placements define where ads appear in your storefront:

- `search_top_product` - Top of search results
- `search_shelf_product` - Product shelf in search
- `home_top` - Homepage top section
- `home_shelf_product` - Homepage product shelf
- Or your custom placement, as defined on the [VTEX Ads platform](https://app.ads.vtex.com/).

Story placements are custom placements, for example `home_stories`.

### Hydration

A key concept in the VTEX Ads SDK is **hydration**, the process of enriching ad data with complete product information.

**Raw Ads** contain minimal information, such as product SKU, seller ID, and advertisement metadata.

**Hydrated Ads** contain complete product data, such as:

- Product name, description, images
- Current pricing and availability
- Full product specifications
- Seller information

## Next steps

- [Installing @vtex/ads-core](https://developers.vtex.com/docs/guides/vtex-ads-core-package-quickstart) - Learn how to use the core functionality for any JavaScript environment.
- [Installing @vtex/ads-react](https://developers.vtex.com/docs/guides/vtex-ads-react-package-quickstart) - Explore the React-specific components and hooks.
- [Installing @vtex/ads-stories](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart) - Add the Story ads web component to any HTML5 storefront.
