---
title: "VTEX Ads Stories Package Product Hydration"
slug: "vtex-ads-stories-package-product-hydration"
hidden: false
createdAt: "2026-12-01T00:00:00.000Z"
updatedAt: "2026-12-03T20:05:37.000Z"
excerpt: "Configure product hydration for the vtex-ads-story-carousel element with Intelligent Search or a custom strategy, including price fallbacks, availability rules, and request timeouts."
---

The `<vtex-ads-story-carousel>` element of the `@vtex/ads-stories` package can hydrate the product offers returned by the **VTEX Ads** API with current product data from your store. Hydration retrieves product prices and availability in one request after the carousel appears, then displays that data instead of the `product_metadata` values from the ad response.

If you haven't installed the package yet, see the [VTEX Ads Stories Package Quickstart](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart).

> ⚠️ Story ads are off by default. Request enablement for your store through **VTEX Support** before displaying Stories. For the setup steps, see [Before you begin](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart#before-you-begin).

## Choose a hydration strategy

Choose how the element retrieves product data with these options:

- Set the element's `hydration` property to a custom strategy object with `fetcher`, `matcher`, `price`, and, optionally, `available` members. Set the property before adding the element to the page. Setting it later makes the element request the Stories again.
- Set the `hydration="none"` attribute to prevent the element from requesting product data.
- Set neither option and provide `account-name` to use the default **Intelligent Search** strategy. It requests products from `https://{account-name}.vtexcommercestable.com.br`.
- Set neither option and omit `account-name` to display the product data from the ad response without requesting product data.

The `hydration-timeout` attribute limits the product request duration in milliseconds. Its default value is `5000`. For details about `account-name`, `hydration`, and `hydration-timeout`, see [VTEX Ads Stories Package Configuration](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-configuration#attributes).

If your store uses a Content Security Policy, allow the **Intelligent Search** host or any host called by your custom `fetcher`. See [VTEX Ads Stories Package Content Security Policy](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-content-security-policy).

## Configure a custom strategy

A custom hydration strategy contains the following members:

| Member | Type | Description |
| --- | --- | --- |
| `fetcher` | `ProductFetcher` | Fetches the products for the Story offers in one request. |
| `matcher` | `ProductMatchesOffer` | Identifies which fetched product belongs to each offer. |
| `price` | `ProductPriceReader` | Returns an offer's current price as `{ price, listPrice? }`. |
| `available` | `ProductAvailabilityReader` | Optional. Returns whether the shopper can buy the product. |

This example matches products and offers by SKU. Replace `fetchMyProducts` with your store's function for fetching catalog products.

```javascript
const story = document.querySelector("vtex-ads-story-carousel");

story.hydration = {
  fetcher: async (offers, identity, { signal }) =>
    fetchMyProducts(offers, signal),
  matcher: (product, offer) => product.sku === offer.skuId,
  price: (product) => ({
    price: product.price,
    listPrice: product.listPrice,
  }),
};
```

The `fetcher` receives the shopper's identity with the offers and request options. Use the identity only within the hydration strategy and don't forward it to another service or third party.

In TypeScript, use `StoryHydration` from `@vtex/ads-stories`. Replace `MyProduct` with the type of product your fetcher returns.

```typescript
import type { StoryHydration } from "@vtex/ads-stories";

const hydration: StoryHydration<MyProduct> = {
  fetcher: async (offers, identity, options) =>
    fetchMyProducts(offers, options?.signal),
  matcher: (product, offer) => product.sku === offer.skuId,
  price: (product) => ({
    price: product.price,
    listPrice: product.listPrice,
  }),
};
```

For REST API and GraphQL `fetcher` and `matcher` examples, see [VTEX Ads Core Package Custom Hydration](https://developers.vtex.com/docs/guides/vtex-ads-core-package-custom-hydration).

## Handle loading and fallback data

While the product request is pending, the price and the product panel's `Add to cart` button show placeholders. After the request succeeds, the element displays the price returned by the strategy. A `listPrice` is struck through only when it is higher than `price`.

The element falls back to the product's `product_metadata` from the ad response when a fetched price isn't available. This happens in any of these cases:

- No hydration strategy is active.
- The product request fails or exceeds `hydration-timeout`.
- The strategy doesn't find the product.
- The product doesn't have a price.
- The `price` member doesn't return an amount.

The fallback uses `promotional_price` as the current price when the product is on sale and `price` as its original price. If neither value is available, the card displays only the product name.

## Configure availability

Add the optional `available(product, offer)` member to a custom strategy when the store needs to determine whether a product can be bought. When it returns `false`:

- The Story keeps playing.
- The product price remains visible. If there is no price, **Sold out** appears instead.
- The `Add to cart` button becomes a disabled `Product unavailable` button.
- `View product` remains available and opens the product page.

When `available` is omitted or doesn't return a value, the element treats the product as available. For the corresponding player behavior, see [Sold-out products](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-layout-and-player#sold-out-products).

The default **Intelligent Search** strategy reads `AvailableQuantity`. It treats a SKU with an `AvailableQuantity` value of `0` or less as sold out. This can incorrectly mark a product as **Sold out** when the store allows backorders or doesn't track stock. To keep the **Intelligent Search** price and product lookup, reuse its fetcher, matcher, and price reader and supply your own `available` function.

If you installed the element through npm, add `@vtex/ads-core` as a direct dependency to import those three functions. Keep the element's `account-name` attribute set so the fetcher can query your store's catalog.

```bash
npm install @vtex/ads-core
```

Replace `isAvailableInMyStore` with a function that returns whether the shopper can buy the SKU from the offer's seller.

```javascript
import {
  intelligentSearchFetcher,
  intelligentSearchMatcher,
  intelligentSearchPrice,
} from "@vtex/ads-core";

const story = document.querySelector("vtex-ads-story-carousel");

story.hydration = {
  fetcher: intelligentSearchFetcher,
  matcher: intelligentSearchMatcher,
  price: intelligentSearchPrice,
  available: isAvailableInMyStore,
};
```

If your store treats every product as available, omit `available` from the custom strategy. If you use only the CDN script, implement `fetcher`, `matcher`, and `price` yourself, plus `available` if needed. The CDN script doesn't expose the **Intelligent Search** functions.

## Next steps

- **[VTEX Ads Stories Package Configuration](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-configuration):** Configure `account-name`, hydration, and request timeouts.
- **[VTEX Ads Stories Package Layout and Player](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-layout-and-player):** Understand how product prices and availability appear in the carousel and player.
- **[VTEX Ads Stories Package Content Security Policy](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-content-security-policy):** Allow the hosts used by **Intelligent Search** or a custom product fetcher.
