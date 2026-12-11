---
title: "Optimizing Core Web Vitals"
slug: "vtex-io-documentation-optimizing-core-web-vitals"
hidden: false
createdAt: "2026-12-03T13:00:00.000Z"
updatedAt: "2026-12-03T13:00:00.000Z"
excerpt: "Understand how single-page navigation affects Core Web Vitals in Store Framework and prevent layout shifts caused by lazy-loaded blocks."
seeAlso:
  - "/docs/guides/storefront-getting-started-with-lighthouse"
  - "/docs/guides/vtex-io-documentation-using-the-fold-blocks"
---

Store Framework stores navigate as single-page applications (SPA). After the first page load, `render-runtime` renders the following pages on the client side, without a new document request. This behavior affects how some Core Web Vitals are measured and how you can prevent layout shifts.

In this guide, you'll learn how Core Web Vitals work in a Store Framework store and how to reserve space for [lazy-loaded blocks](https://developers.vtex.com/docs/guides/vtex-io-documentation-using-the-fold-blocks) to prevent layout shifts.

## Core Web Vitals in single-page applications

The following list shows how single-page navigation affects each metric:

- **Largest Contentful Paint (LCP):** Currently, LCP is measured only on the first page load, because the browser stops recording it at the first user interaction. Navigations after the first one aren't measured. This may change, since Chrome and the Chrome User Experience Report (CrUX) are adding [experimental support for soft navigations](https://web.dev/blog/crux-experimental-soft-navs).
- **Cumulative Layout Shift (CLS):** SPA navigation itself rarely causes layout shifts. The score considers only the worst window of layout shifts, which groups shifts that happen within five seconds of each other (see [Evolving CLS](https://web.dev/articles/evolving-cls)), and not the sum of all shifts during the page lifespan. In Store Framework stores, the main cause of CLS is usually lazy-loaded content below the fold appearing as the user scrolls, especially on the homepage.

Because Lighthouse lab scores simulate a single page load, we recommend that you also check field data, such as the data in [PageSpeed Insights](https://pagespeed.web.dev/), and the [Interaction to Next Paint (INP)](https://web.dev/articles/inp) metric. To learn how to run a Lighthouse audit, see [Getting started with Lighthouse](https://developers.vtex.com/docs/guides/storefront-getting-started-with-lighthouse).

## Preventing layout shifts in lazy-loaded blocks

When you use the [`__fold__` block](https://developers.vtex.com/docs/guides/vtex-io-documentation-using-the-fold-blocks), the blocks below it only load as the user scrolls. Until they load, they take no space on the page. When they appear, they push the content below them down, which causes a layout shift.

To prevent this layout shift, reserve the height of each lazy-loaded block using CSS. `render-runtime` helps you do this by adding a class based on the block ID to the `<div>` that wraps the blocks listed at the top level of a template layout, except for the `__fold__` blocks:

```text
vtex-render__container-id-{blockId}
```

The `{blockId}` is the text after the `#` in the block name. If the block name has no `#`, the class uses the full block name. The following table shows examples:

| Block in the template | Class added to the `<div>` |
| --- | --- |
| `flex-layout.row#home-banner` | `vtex-render__container-id-home-banner` |
| `shelf#home` | `vtex-render__container-id-home` |
| `newsletter` | `vtex-render__container-id-newsletter` |

> ℹ️ Reserving space is optional. Each store needs to configure it for its own blocks.

## Reserving space for lazy-loaded blocks

To reserve space for a lazy-loaded block, follow the instructions below:

1. Open your store page and use the browser DevTools to find the blocks below the `__fold__` block.
2. Inspect the `<div>` that wraps each block and identify its class, such as `vtex-render__container-id-home-banner`.
3. Check the height the block has after it loads, on mobile and desktop, in the DevTools.
4. In your Store Theme, add the `styles` builder to the `manifest.json` file, if it isn't there yet:

    ```json
    "builders": {
      "styles": "2.x"
    }
    ```

5. Create a file called `vtex.render-runtime.css` inside the `styles/css` folder.
6. Add the height of each block to the file, using the class from step 2. For example:

    ```css
    .vtex-render__container-id-home-banner {
      min-height: 200px;
    }

    @media (min-width: 64em) {
      .vtex-render__container-id-home-banner {
        min-height: 400px;
      }
    }
    ```

7. [Link your Store Theme](https://developers.vtex.com/docs/guides/vtex-io-documentation-linking-an-app) to a development workspace and test the page.
8. Scroll down the page and check that the content no longer shifts when the lazy-loaded blocks appear.
9. Run a [Lighthouse audit](https://developers.vtex.com/docs/guides/storefront-getting-started-with-lighthouse) and check the CLS result.

> ℹ️ Use `min-height` instead of `height`, so the block can grow if its content is larger than the reserved space. Set a value close to the real height of the block. A value too different from the real height also causes a layout shift.
