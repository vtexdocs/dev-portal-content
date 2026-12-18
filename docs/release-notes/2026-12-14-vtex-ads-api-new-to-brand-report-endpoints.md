---
title: "VTEX Ads API: New to Brand report endpoints (Beta)"
slug: "2026-12-14-vtex-ads-api-new-to-brand-report-endpoints"
hidden: false
type: "added"
createdAt: "2026-12-14T12:00:00.000Z"
excerpt: "The VTEX Ads API now offers five New to Brand (NTB) report endpoints, in beta, that return how many buyers and how much revenue came from customers new to the advertiser's brands, by advertiser, campaign, publisher, and ad, plus a daily history."
---

The **[VTEX Ads API](https://developers.vtex.com/docs/api-reference/vtex-ads-api)** now offers five endpoints that return **New to Brand (NTB)** metrics: buyers and revenue from customers who had not bought the advertiser's brand in the previous `lookback_months` months.

> ℹ️ The **New to Brand** report endpoints are in beta and may change.

## What has changed?

The following endpoints were added under the `Reports` tag:

- [Get advertiser New to Brand report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/ntb/advertiser) (`GET /report/ntb/advertiser`): advertiser totals for all purchases of the brand and for purchases attributed to ads.
- [Get campaigns New to Brand report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/ntb/campaigns) (`GET /report/ntb/campaigns`): one row per campaign.
- [Get publishers New to Brand report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/ntb/publishers) (`GET /report/ntb/publishers`): one row per publisher, plus the **VTEX Ads Network** row.
- [Get ads New to Brand report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/ntb/ads) (`GET /report/ntb/ads`): one row per ad.
- [Get New to Brand daily history](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/ntb/history) (`GET /report/ntb/history`): one point per day between `start_date` and `end_date`, up to 366 days.

When integrating, keep in mind that:

- `lookback_months` is required on all five endpoints and accepts `3`, `6`, or `12`.
- Each value refers to the 30-day window ending on the returned `checkpoint_date`, not to a date range of the request.
- Campaign, publisher, and ad values count only directly attributed purchases, so they do not add up to the advertiser values and must not be compared with them.
- A `null` field means there is no measure, while `0` means no buyer was new to the brand.

## What needs to be done?

No action is required for existing integrations, because no existing endpoint changed behavior.

To adopt the endpoints, authenticate with the same `X-App-Id` and `X-Api-Key` headers used by the other `Reports` endpoints. They are available only to advertiser accounts with **New to Brand** metrics enabled and are limited to 100 requests per minute per account. Values are `null` when no brands are registered.

## Learn more

- [New to Brand (NTB) metrics in VTEX Ads](https://help.vtex.com/en/docs/tutorials/vtex-ads-new-to-brand-metrics)
- [Mapping products and brands in the VTEX Ads catalog](https://help.vtex.com/en/docs/tutorials/map-products-and-brands-in-vtex-ads-catalog)
- [Exporting ads reports](https://developers.vtex.com/docs/guides/exporting-ads-reports)
- [VTEX Ads API](https://developers.vtex.com/docs/api-reference/vtex-ads-api) reference
