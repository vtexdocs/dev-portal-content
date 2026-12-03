---
title: "Impressions"
slug: "impressions"
excerpt: "Track when an ad is rendered or visible to a user."
hidden: false
createdAt: "2025-05-21T22:18:24.684Z"
updatedAt: "2026-12-03T20:05:37.000Z"
---

Impression tracking is fundamental for measuring ad visibility in VTEX Ads. This guide explains how to properly send impression events when your application displays advertisements to users.

## Impression event rules

- For formats other than Story ads, send an impression when the ad renders in the viewport. The API counts repeated impressions of the same ad once per user and device within a 1-minute window.
- Send `session_id` with each impression. Include `user_id` when you have an opaque ID for the shopper.
- Impression URLs are unique to each ad and should be obtained from the [Get ads](https://developers.vtex.com/docs/api-reference/vtex-ads-api#post-/v1/rma/-publisher_id-) response.

> ℹ️ For Story ads, send an impression when the loading skeleton has cleared and at least 30% of the Story's card is on screen. The API counts repeated impressions of the same Story ad only once per session within 5 minutes. See [VTEX Ads Stories Package Events](https://developers.vtex.com/docs/guides/vtex-ads-stories-package-events#impression).

Impression counting is gated by campaign budget validation for CPM-charged ad types, so it is interrupted when a campaign reaches its daily budget cap, even if the ad continues to render. See [Understanding ads events](https://developers.vtex.com/docs/guides/understanding-ads-events) for the full budget-validation model.

## Sending an impression event

Use the `POST` [Track ad impressions](https://developers.vtex.com/docs/api-reference/vtex-ads-api#post-/v1/beacon/impression/-ad_id-) endpoint to send impression events. Check the endpoint documentation for detailed information about all available fields.

> ⚠️ Don't construct event URLs manually. Always use the URL provided from the `POST` [Get ads](https://developers.vtex.com/docs/api-reference/vtex-ads-api#post-/v1/rma/-publisher_id-) request.
>
> This is extremely important to ensure long-term stability of the integration, because the parameters of the event URL may change over time, but the integration itself does not.

Request example:

```json
POST https://events.newtail-media.newtail.com.br/v1/beacon/impression/4a94bc6e-7db1-425f-8430-cb4d17488b3b?pos=1 HTTP/1.1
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
  "impression will be processed soon"
 ]
}
```

Failed response example:

>ℹ️ A failed response will have HTTP code 422. The error message follows the [RFC 8927](https://datatracker.ietf.org/doc/rfc8927/) format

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
