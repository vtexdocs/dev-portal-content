---
title: "Views"
slug: "views"
excerpt: "Track views for banner and Story ads."
hidden: false
createdAt: "2025-05-21T22:18:24.684Z"
updatedAt: "2026-12-03T20:05:37.000Z"
---

VTEX Ads uses view tracking to measure when banner and Story advertisements are effectively displayed to users. This guide explains how to properly send view events when banner ads and Story ads become visible to users.

## View event rules

- Send view events only for banner ads and Story ads. For a banner, send a view when the ad occupies at least 50% of the viewport for at least 1 second.
- Send `session_id` with each view. Include `user_id` when you have an opaque ID for the shopper.
- View URLs are unique to each ad and should be obtained from the [Get ads](https://developers.vtex.com/docs/api-reference/vtex-ads-api#post-/v1/rma/-publisher_id-) response.

>ℹ️ For Story ads, send a view when the video plays in a card or the open player for 2 continuous seconds with at least 50% of the video on screen and the page visible. For details, see [VTEX Ads Stories Package Events](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-events#ad-events) and [Integrating Story ads](https://developers.vtex.com/docs/guides/integrating-story-ads).

View events are not budget-gated the way impressions are. When a campaign reaches its daily budget cap, impression counting is interrupted while view events may still be recorded, so reported views can exceed reported impressions. See [Understanding ads events](https://developers.vtex.com/docs/guides/understanding-ads-events) for the full budget-validation model.

## Sending a view event

Use the `POST` [Track ad views](https://developers.vtex.com/docs/api-reference/vtex-ads-api#post-/v1/beacon/view/-ad_id-) endpoint to send view events. Check the endpoint documentation for detailed information about all available fields.

> ⚠️ Don't construct event URLs manually. Always use the URL provided from the `POST` [Get ads](https://developers.vtex.com/docs/api-reference/vtex-ads-api#post-/v1/rma/-publisher_id-) request.
>
> This is extremely important to ensure long-term stability of the integration, because the parameters of the event URL may change over time, but the integration itself does not.

Request example:

```json
POST https://events.newtail-media.newtail.com.br/v1/beacon/view/4a94bc6e-7db1-425f-8430-cb4d17488b3b?pos=1 HTTP/1.1
accept: application/json
content-type: application/json

{
  "user_id": "6f92d1e9-00b6-4f8b-9645-faeab321e1cc",
  "session_id": "5898b8d1-c250-4bb5-931b-8b9d0ee7b499"
}
```

Successful response example:

>ℹ️ A successful response will have HTTP code 202.

```json
{
 "messages": [
  "view will be processed soon"
 ]
}
```

Failed response example:

>ℹ️ A failed response will have HTTP code 422. The error message follows the [RFC 8927](https://datatracker.ietf.org/doc/rfc8927/) format.

```json
[
  {
    "instancePath": "",
    "keyword": "required",
    "message": "must have required property 'user_id'",
    "params": { "missingProperty": "user_id" },
    "schemaPath": "#/anyOf/0/required"
  },
  {
    "instancePath": "",
    "keyword": "required",
    "message": "must have required property 'session_id'",
    "params": { "missingProperty": "session_id" },
    "schemaPath": "#/anyOf/1/required"
  },
  {
    "instancePath": "",
    "keyword": "anyOf",
    "message": "must match a schema in anyOf",
    "params": {},
    "schemaPath": "#/anyOf"
  }
]
```
