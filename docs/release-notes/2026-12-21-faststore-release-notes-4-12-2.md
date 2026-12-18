---
title: "FastStore Release Notes — Version 4.12.2"
slug: "2026-12-21-faststore-release-notes-4-12-2"
type: improved
excerpt: "FastStore 4.12.2 corrects SEO metadata and structured data, stops cart message toasts from reappearing, and raises the Next.js minimum version for security fixes"
createdAt: "2026-12-21T00:00:00.000Z"
updatedAt: "2026-12-21T00:00:00.000Z"
hidden: true
tags:
  - FastStore
---

FastStore `v4.12.2` covers the changes from `v4.12.1` through `v4.12.2`, after `v4.12.0`. It corrects the SEO metadata and structured data that `@faststore/core` renders on product, home, landing, listing, and search pages, and it stops cart message toasts from reappearing when shoppers switch browser tabs. It also raises the minimum `next` version to receive Next.js security fixes. See the fixes and the dependency update below.

> ⚠️ Follow the instructions in [Updating the CLI package version](https://developers.vtex.com/docs/guides/faststore/developer-tools-updating-the-cli-package-version) to upgrade to `v4.12.2` and keep your store up to date with the following improvements.

## Bug Fixes

### SEO tags and structured data now render correctly on product, home, and landing pages (PR: [#3599](https://github.com/vtex/faststore/pull/3599))

This fix changes the HTML and JSON-LD that `@faststore/core` renders on stores that use these pages without overriding them:

- **Product pages (PDP):** `og:type` is now `product` instead of the invalid `og:product`. The last `BreadcrumbList` item, which is the product, now points to the page's canonical URL instead of the SKU path (`/<slug>-<skuId>/p`). The meta description and `og:description` are plain text, with HTML tags removed and entities decoded. The `Product` JSON-LD `description` is now the full product description as plain text, which can be longer than before because it is not truncated.
- **Home and landing pages:** `og:url` uses the page's canonical URL. Landing pages previously used the store home URL for every page, and the home page ignored a canonical set in the CMS.
- **Home, landing, listing (PLP), and search pages:** when a CMS or catalog SEO field is empty, such as a cleared title, description, or canonical, the page now falls back to the values in `discovery.config` instead of rendering empty tags. Fields with values are unchanged.
- **Sitelinks search box markup:** the `WebSite` JSON-LD on the home page no longer includes `potentialAction` (`SearchAction`), which Google retired in November 2024. The `WebSite` structured data with `name` and `url` is kept. Landing pages no longer render the `WebSite` JSON-LD.

No configuration or CMS schema changes are required. Stores should expect the changes above in their rendered markup after upgrading, so review any SEO tooling or tests that check for the previous values.

### Cart messages no longer reappear when shoppers switch tabs (PR: [#3630](https://github.com/vtex/faststore/pull/3630))

When cart validation returned a message, for example, `Freight type has changed` or an out-of-stock warning, the toast appeared once and then appeared again each time the shopper switched browser tabs and returned, and after a page reload, even when the cart hadn't changed. The cart store restored the persisted messages from the browser's IndexedDB storage, and the toast treated them as new. This was a regression in `v4.11.0` for stores with `api.preserveCartLines` enabled, and was reported on `@faststore/core` `4.12.0`.

The cart store now reconciles the cart read from IndexedDB: persisted messages are dropped on hydration and kept as they are on tab switches, while items and other fields still sync across tabs. New messages from cart validation still display their toast. The `createCartStore` function in `@faststore/sdk` accepts a new optional `options` parameter, which doesn't affect existing calls. No action is required beyond upgrading.

---

## Dependency updates

### Stores receive Next.js security fixes with the new `next` 16.4.5 minimum version (PR: [#3620](https://github.com/vtex/faststore/pull/3620))

> ℹ️ Included in v4.12.1.

FastStore now requires `next` and `@next/third-parties` `^16.4.5`, up from `^16.4.3`, and resolves to `next` `16.4.5`. According to the PR, this version includes Next.js security fixes for `'use cache'` cross-tenant cache disclosure and poisoning, cache poisoning of shared fallback shells, cross-client response injection when forwarding fetched responses in self-hosted setups, SVG rejection bypass in image optimization, and HttpOnly cookie exposure on Edge runtime routes.

Because `next` is a direct dependency of `@faststore/core`, stores inherit the new minimum version. Upgrade to `v4.12.2` and make sure your lockfile resolves `next` to `16.4.5` or later, so a lockfile pinned to `16.4.3` or `16.4.4` doesn't keep a vulnerable version.
