---
title: "VTEX Ads JavaScript SDK"
slug: "vtex-ads-javascript-sdk"
excerpt: "Use the VTEX Ads JavaScript SDK to request and display sponsored products and Story ads on your storefront and track how shoppers interact with them."
hidden: false
createdAt: "2025-12-02T00:00:00.000Z"
updatedAt: "2026-12-03T20:05:37.000Z"
---

Use the **VTEX Ads JavaScript SDK** to request and display sponsored products and Story ads on your storefront and track impressions, views, and clicks.

The VTEX Ads SDK consists of three main packages:

- **`@vtex/ads-core`** - Core functionality for any JavaScript environment
- **`@vtex/ads-react`** - React-specific components and hooks
- **`@vtex/ads-stories`** - Story ads web component (`<vtex-ads-story-carousel>`) for any HTML5 storefront

## Core concepts

### Advertisement types

The SDK supports different types of advertisements:

- **Sponsored Products** - Product listings with sponsored placement
- **Story ads** - 9:16 video ads in a carousel that opens in a player. To request enablement through **VTEX Support**, see the [VTEX Ads Stories Package Quickstart](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart#before-you-begin).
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
