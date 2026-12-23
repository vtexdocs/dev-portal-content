---
title: "FastStore Release Notes — Version 4.13.0"
slug: "2027-01-04-faststore-release-notes-4-13-0"
type: improved
excerpt: "FastStore v4.13.0 brings fixes to page loading, search, and cart, along with a new option to improve your store's accessibility"
createdAt: "2027-01-04T00:00:00.000Z"
updatedAt: "2027-01-04T00:00:00.000Z"
hidden: true
tags:
  - FastStore
---

FastStore `v4.13.0` brings fixes to page loading, search, and cart, along with a new option to improve your store's accessibility. Pages no longer get stuck on loading skeletons when a query fails; product listing and search pages avoid hydration errors; product pages load less code; and shoppers keep newly added cart items while their session starts. You can also turn on an optional `<main>` landmark to help keyboard and screen reader users reach the main content.

For stores in the B2B Buyer Portal closed beta, buyers now see only the products covered by their contract.

> ⚠️ Follow the instructions in [Updating the CLI package version](https://developers.vtex.com/docs/guides/faststore/developer-tools-updating-the-cli-package-version) to upgrade to `v4.13.0` and keep your store up to date with the following improvements.
## Features

### Help keyboard and screen reader users reach the main content (PR: [#3632](https://github.com/vtex/faststore/pull/3632))

Added an opt-in `experimental.mainLandmark` flag in `discovery.config.default.js` (defaulting to `false` in v4). When enabled, `RenderSections` wraps page sections and `children` (between global header/footer sections) in `<main id="main-content" tabIndex={-1} data-fs-main>`, `@faststore/ui` styles `[data-fs-main]` with `display: block`, `overflow: visible`, and `outline: none` on focus so `position: sticky` and section margins are preserved, and `OrderDetailsContent` switches from `<main>` to `<div>` to avoid nested `<main>` elements.

Stores that need a semantic `<main>` landmark and skip-link target (`#main-content`) can now opt in without patching `@faststore/core`. No action is required if you do not need the landmark; to enable it, set `experimental: { mainLandmark: true }` in `discovery.config.js` and verify any custom CSS or tests that assume sections are direct children of `#__next`. See [Configuration options for discovery.config.js](https://developers.vtex.com/docs/guides/faststore/developer-tools-config-options) for configuration details.

---

## Bug Fixes

### Lighter pages without endless loading skeletons or hydration errors (PR: [#3598](https://github.com/vtex/faststore/pull/3598))

Fixed several runtime and bundle issues in `@faststore/core`: `useQuery` now chains `request` after the `setTimeout` deferral so GraphQL errors reject the promise instead of leaving SWR pending indefinitely; `ProductListing`, `SearchPage`, `SearchWrapper`, and `pages/s/index.tsx` memoize `PageProvider` context and `serverData` (and call hooks before early returns) to prevent React hydration error `#421`; `pages/[slug]/p.tsx` loads `BannerNewsletter` and `Newsletter` dynamically with `next/dynamic` (`ssr: false`) to keep the rich text editor out of the initial PDP bundle; `parseJwt` in `getCookie.ts` decodes base64url payloads using `atob` and `TextDecoder` instead of `Buffer`; and `next.config.js` silences the benign webpack warning when the optional `discovery.config.local` file is absent.

Storefronts avoid sections staying stuck on loading skeletons when a query fails, avoid hydration errors on PLP and search pages, and ship smaller PDP and client bundles. No developer action is required beyond upgrading.

### Shoppers keep newly added cart items while their session starts (PR: [#3639](https://github.com/vtex/faststore/pull/3639))

Updated `isOrderFormStale` in `packages/api/src/platforms/vtex/resolvers/validateCart.ts` to treat an orderForm as up to date when the stored `cartEtag` matches the ETag computed for the same items with no session, and the incoming request now carries a `vtex_session` cookie. During the first cart validation that carries the session, `bindEtagFromBeforeSession` rewrites `cartEtag` with the session ID, so the empty-session ETag is accepted only once.

This prevents first-time and returning shoppers from losing newly added items in the browser cart when an initial `validateCart` runs before `vtex_session` is available. No developer action is required beyond upgrading.

### Fewer catalog requests for invalid URLs (PR: [#3643](https://github.com/vtex/faststore/pull/3643))

Updated `getCollectionLoader` in `packages/api/src/platforms/vtex/loaders/collection.ts` to throw `NotFoundError` immediately when the category lookup fails and the normalized slug contains `/`, skipping the subsequent `byLinkId.brand` and `byLinkId.collection` catalog calls.

Because brands and collections are always single-segment, invalid multi-segment URLs hitting the catch-all `[...slug]` route now perform one catalog call instead of three before returning a 404, while multi-segment categories and single-segment slugs continue to resolve as before. No developer action is required beyond upgrading.

---

## B2B Buyer Portal (Closed beta)

### B2B buyers see only the products covered by their contract (PR: [#3637](https://github.com/vtex/faststore/pull/3637))

Updated `concatSelectedFacets` in `packages/api/src/platforms/vtex/utils/intelligentSearchRequest.ts` so positive `productClusterIds` facets coming from `vtex_segment` are sent with the Intelligent Search `and:` prefix (`and:productClusterIds`), while `not:` exclusion values keep the plain key after trimming.

In B2B stores, where a buyer's contract restricts the catalog via segment collections, shelves, and pages configured with their own collection, these now intersect with the contract assortment instead of combining with OR and displaying products outside the contract. No developer action is required beyond upgrading.
