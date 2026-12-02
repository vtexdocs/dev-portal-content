---
title: "VTEX Ads Stories Package Content Security Policy"
slug: "vtex-ads-stories-package-content-security-policy"
hidden: false
createdAt: "2026-12-01T00:00:00.000Z"
updatedAt: "2026-12-01T00:00:00.000Z"
excerpt: "Allow the hosts and directives that the vtex-ads-story-carousel element needs in a store with a Content Security Policy to request ads, send events, and load media."
---

The `<vtex-ads-story-carousel>` element of the `@vtex/ads-stories` package reaches several hosts to request ads from the **VTEX Ads** API, send ad events, and load Story media and product images. If your store has a Content Security Policy (CSP), the policy must allow those hosts. This guide lists each host and its directive, explains how the element's styles work under a CSP, and provides an example policy.

If you haven't installed the package yet, see the [VTEX Ads Stories Package Quickstart](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart).

## Before you begin

Story ads are off by default. Before your store can show them, open a ticket with [**VTEX Support**](https://help.vtex.com/en/tutorial/how-does-vtex-support-work--2eAT5EyOvaLoHdIWDVaxC3) to request Story enablement for your store. For a network, it's enabled once for the whole network.

After Story is enabled for your store, go to the [**VTEX Ads** platform](https://app.ads.vtex.com/) and complete these steps:

1. In **Settings** > **Ad types**, select **Story** and save.
2. In **Settings** > **Advertisers**, add **Story** to the ad types of each advertiser that can run Story campaigns.

After this setup, advertisers can create Story campaigns, which run once the store approves them.

You can install the package and build your integration before the store is enabled. Until the placement has eligible Stories, the element renders nothing.

You also need your **VTEX Ads** publisher ID, the Story placement configured for your store (for example, `home_stories`), and the session ID your storefront already uses for **VTEX Ads** events.

## Blocked hosts

When the policy blocks a host, the browser reports a CSP violation in its console, and what that host serves is missing:

- **VTEX Ads API host:** The element renders nothing.
- **Story media hosts:** A card appears without its video.
- **Event host:** The events are never counted.

## Hosts to allow

Allow each host in the directive listed in the following table:

| Directive | Host | Used for |
| :---- | :---- | :---- |
| `connect-src` | `https://newtail-media.newtail.com.br` | The **VTEX Ads** API, which the element requests the Stories from. |
| `connect-src` | `https://events.newtail-media.newtail.com.br` | The event URLs (`impression_url`, `view_url`, and `click_url`) in the **VTEX Ads** API response. See [Event host](#event-host). |
| `connect-src` | `https://<account-name>.vtexcommercestable.com.br` | Product hydration with the default [**Intelligent Search** strategy](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-product-hydration#choose-a-hydration-strategy). `<account-name>` is the value of the element's `account-name` attribute. |
| `media-src` | `https://cdn.newtail.com.br` and `https://cdn2.newtail.com.br` | Story videos. |
| `img-src` | `https://cdn.newtail.com.br` and `https://cdn2.newtail.com.br` | Story covers. |
| `img-src` | Your store's catalog image hosts | Product images. See [Product images](#product-images). |
| `script-src` | `https://unpkg.com` or `https://cdn.jsdelivr.net` | Only when you load the package from the [CDN script](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart#cdn). |

The element sends the [ad events](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-events#ad-events) with `navigator.sendBeacon` or `fetch`, and both follow `connect-src`.

If your store uses a [custom hydration strategy](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-product-hydration#configure-a-custom-strategy), allow the hosts that its `fetcher` calls instead of the **Intelligent Search** host.

A store that builds its own carousel on the **VTEX Ads** API, instead of using the element, must allow each of the **VTEX Ads** API, event, and Story media hosts that its pages reach from the browser. See [Integrating Story ads](https://developers.vtex.com/docs/guides/integrating-story-ads).

### Event host

The event URLs come in the **VTEX Ads** API response, and **VTEX Ads** can set up a publisher with an event host other than the default one. If the events are blocked, check the host of `impression_url` in the **VTEX Ads** API response, in the browser's network tab, and allow that host.

### Product images

A product's `image_url` is your store's own catalog image. **VTEX Ads** sends the URL as is and doesn't copy the image. On **VTEX** stores, the host is usually `https://*.vteximg.com.br` or `https://*.vtexassets.com`. Your store's `img-src` directive likely allows these hosts already.

## Styles

The element doesn't need `'unsafe-inline'` in `style-src`. Its styles are constructable stylesheets in its shadow DOM, and the few styles it sets on elements go through the CSSOM, which a CSP doesn't block.

Browsers without constructable stylesheets (Safari before 16.4) get the styles as `<style>` elements instead. To keep those styles working without `'unsafe-inline'`, set the page's nonce in `window.litNonce` before the element loads:

```html
<script nonce="the-page-nonce">
  window.litNonce = "the-page-nonce";
</script>
```

## Example policy

The following policy is for a **VTEX** store that installs the package from npm. It leaves out the other directives the store already has. Replace `<account-name>` with the value of the element's `account-name` attribute.

```http
Content-Security-Policy:
  connect-src 'self' https://newtail-media.newtail.com.br
    https://events.newtail-media.newtail.com.br
    https://<account-name>.vtexcommercestable.com.br;
  media-src 'self' https://cdn.newtail.com.br https://cdn2.newtail.com.br;
  img-src 'self' https://cdn.newtail.com.br https://cdn2.newtail.com.br
    https://*.vteximg.com.br https://*.vtexassets.com;
```

If you load the package from the [CDN script](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart#cdn), also add the CDN host you use, `https://unpkg.com` or `https://cdn.jsdelivr.net`, to `script-src`.

## Next steps

- **[VTEX Ads Stories Package Quickstart](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-quickstart):** Install the package from npm or load it from the CDN script.
- **[VTEX Ads Stories Package Product Hydration](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-product-hydration):** Choose the hydration strategy, which determines the product hosts to allow.
- **[VTEX Ads Stories Package Events](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-events):** Understand when the element sends the ad events to the event host.
- **[Integrating Story ads](https://developers.vtex.com/docs/guides/integrating-story-ads):** Call the **VTEX Ads** API directly to build your own carousel or a native app.
