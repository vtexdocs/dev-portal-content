---
title: "FastStore Release Notes — Version 4.12.0"
slug: "2026-12-08-faststore-release-notes-4-12-0"
type: improved
excerpt: "FastStore 4.12.0 adds an optional header Sign up button and fixes My Account, search, cart address, and CMS loading issues"
createdAt: "2026-12-08T00:00:00.000Z"
updatedAt: "2026-12-08T00:00:00.000Z"
hidden: false
tags:
  - FastStore
---

FastStore `v4.12.0` adds an optional `Sign up` button to the header and merges plugin CMS schemas in `cms-sync` for stores using CMS. It also fixes issues in My Account for B2B Buyer Portal, search dropdown labels, cart address coordinates, CMS requests, plugin pages, and analytics page types.

> ⚠️ Follow the instructions in [Updating the CLI package version](https://developers.vtex.com/docs/guides/faststore/developer-tools-updating-the-cli-package-version) to upgrade to `v4.12.0` and keep your store up-to-date with the following improvements.

## Features

### Let shoppers sign up from the store header (PR: [#3596](https://github.com/vtex/faststore/pull/3596))

The account area of the header, shared by the desktop navbar and the mobile navbar slider, can now show a **Sign up** button next to **Sign in** for signed-out visitors. The button is configured through a new `signUp` object in the Navbar section's CMS schema, with `enabled` (default `false`), `label` (default `Sign up`), and `url` (default `/register`).

Because the button is off by default, stores that don't enable it see no change. To show it, set `signUp.enabled` to `true` in the Navbar section and set `url` to your organization registration page.

### Configure plugin CMS fields without copying schemas manually (PR: [#3597](https://github.com/vtex/faststore/pull/3597))

In CMS mode (`contentSource.type` set to `CP`), `cms-sync` now merges the CMS schemas of installed plugins into the schema it publishes. Before this change, plugins couldn't deliver CMS schemas to CP stores, and stores had to copy a plugin's schema by hand. Legacy CMS mode already merged plugin schemas.

Stores using the CMS that copied a plugin's CMS schema by hand no longer need that copy after upgrading `@faststore/cli`.

---

## Bug Fixes

### Show pickup options when the cart has only a postal code (PR: [#3586](https://github.com/vtex/faststore/pull/3586))

When the session had a postal code but no coordinates, cart validation created the checkout address without `geoCoordinates`. With `api.incrementAddress` set to `false`, Checkout kept that address without coordinates, so it listed no pickup points and pickup-only items came back as `cannotBeDelivered`. Cart validation now looks up the coordinates for the postal code before it creates the address. If the lookup fails, validation continues without coordinates and logs a warning.

### Prevent invalid CMS responses from breaking page generation (PR: [#3590](https://github.com/vtex/faststore/pull/3590))

A single bad CMS response, such as a body that isn't valid JSON or a `Content-Encoding` that doesn't match the body, failed every page that depended on it during static generation, because listings fetch their pages together. The CMS client now retries the request once with a cache-busting `cb` query parameter. Retries for the same URL share one cache-busting value per 60-second window, and a URL whose retry also fails isn't retried again for the same window.

### Keep product listing pages up to date between deployments (PR: [#3595](https://github.com/vtex/faststore/pull/3595))

Product listing pages (PLPs) were cached until the next deploy, so the server-rendered first page kept the price, stock, and product order from its first render. The new opt-in `experimental.revalidatePLP` setting in `discovery.config.js` regenerates PLPs on a fixed interval. Set it to a positive integer number of seconds. Values below 60 are raised to 60, and invalid values fall back to `false` with a warning. The default is `false`, so PLP caching doesn't change unless you set it.

Each regeneration reruns the CMS, collection, and first-page search queries, so choose an interval that fits your upstream load. For all available settings, see [Configuration options for `discovery.config.js`](https://developers.vtex.com/docs/guides/faststore/developer-tools-config-options).

### Localize search dropdown labels through the CMS (PR: [#3600](https://github.com/vtex/faststore/pull/3600))

The search dropdown ignored the titles set in the Navbar's `searchInput` CMS configuration, so "Top Search" and "History" stayed in English on stores in other locales. "Suggested Products" and "Clear History" had no CMS field at all. The dropdown now uses the CMS titles again, and `searchInput` has two new fields: `searchProductsTitle` for "Suggested Products" and `searchHistoryClearLabel` for "Clear History".

The default for the top search title is now `Top Search`, which was previously `Top search`. Stores that keep the default see the new capitalization. To translate these labels, set the new fields in the Navbar section.

### Show the store header and footer on plugin pages (PR: [#3607](https://github.com/vtex/faststore/pull/3607))

Plugin pages declared with `appLayout: true` in `plugin.config.js` are meant to render inside the store layout, but they rendered without the global header and footer. They now include both. If the global sections can't be loaded, the page logs the error and still renders without them.

No other change is needed for plugin pages that already set `appLayout: true`.

### Classify product and home page views correctly in analytics (PR: [#3608](https://github.com/vtex/faststore/pull/3608))

Product and home page `page_view` events reached Request Capture without a `type`, so the analytics integration sent them as `otherView` instead of `productView` or `homeView`. The product and home pages now include their page type, so these views are reported with the correct type.

### Prevent repeated queries after unrelated component updates (PR: [#3612](https://github.com/vtex/faststore/pull/3612))

`useLazyQuery` returned a new `execute` function on every render. Components that listed `execute` in a `useEffect` dependency array re-ran the effect, and sent the request again, on unrelated re-renders. `execute` now keeps the same identity across renders and always runs the latest operation and options.

## My Account for B2B Buyer Portal (closed beta)

### View details for orders created without a purchase agent (PR: [#3594](https://github.com/vtex/faststore/pull/3594))

Orders created outside the B2B checkout, such as orders from headless order ingestion, have no purchase agent. On My Account, their order details page redirected to the 404 page, even though the orders list showed them. The `userOrder` resolver now skips the shopper lookup when there is no purchase agent, and a failed authorization or shopper lookup no longer fails the whole order. The "Ordered by" card falls back to the client profile data.

### Prevent My Account navigation from redirecting to `/500` (PR: [#3609](https://github.com/vtex/faststore/pull/3609))

Fast navigation between My Account links could send shoppers to `/500`. A Next.js prefetch response with an empty body was cached and then served to the real navigation, and the account pages rendered without their props. My Account pages now use full page navigation for their links and recover once from empty page props, and the account sections render safely when they are missing.

### Load personal and shared cards independently in My Account (PR: [#3611](https://github.com/vtex/faststore/pull/3611))

My Account cards (`/pvt/account/cards`) now load the Personal and Shared tabs with separate GraphQL queries. The new `listPersonalCreditCards` query reads `GET /api/saved-cards/credit-card/personal`, and `listCreditCards` reads the shared list. If one query fails, only its tab shows an error state, and the other tab still shows its cards.

If your store reads `listCreditCards` directly and expects personal cards in the result, also query `listPersonalCreditCards` for personal cards.
