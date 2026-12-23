---
title: "Exporting ads reports"
slug: "exporting-ads-reports"
excerpt: "Access and download platform data automatically through API endpoints with JSON or XLSX export options."
hidden: false
createdAt: "2026-06-18T00:00:00.000Z"
updatedAt: "2026-12-15T00:00:00.000Z"
---

Report export allows you to access and download platform information automatically, without the need for manual extraction through the interface. Report routes return data in JSON format by default. Most of them can also be exported as XLSX files by including the `download=true` parameter in the query. The [New to Brand reports](#new-to-brand-reports) return JSON only.

> ℹ️ API Authentication
> To access the endpoints, users must be authenticated. See the [VTEX Ads API overview](https://developers.vtex.com/docs/api-reference/vtex-ads-api) for more details.

> ⚠️ Limited availability of some reports
> Export of certain reports may be restricted based on the account type associated with the authentication. Not all users will have access to all available reports.

> ⚠️ Rate limit on Reports endpoints
> Reports endpoints are limited to 100 requests per minute per account. This limit applies only to API Key-authenticated calls and does not affect normal platform use through the UI. Requests that exceed the limit return `429 Too Many Requests` and the error message `Rate limit exceeded for this account`. Wait for the next window before retrying. Spread large export workloads over time, including historical loads and full daily syncs. Contact [our support](https://help.vtex.com/en/tutorial/how-does-vtex-support-work--2eAT5EyOvaLoHdIWDVaxC3) if your integration needs a higher volume.

## Language of XLSX exports

When you call a report route with `download=true`, the XLSX file is generated in the language sent in the `Accept-Language` header: `pt-BR`, `en`, or `es`. Regional variants such as `en-US` or `es-AR`, and the base tag `pt`, are also accepted. When the header lists several languages, the supported language with the highest priority (`q` value) is used. For example, `fr, es;q=0.8` returns the file in Spanish. Without the header, with `*`, or when no listed language is supported, the file is generated in `pt-BR`.

The language applies to the file's column headers, sheet names, status values, and file name (`Content-Disposition`). The report data, such as numbers, currency values, and names, doesn't change. Without `download=true`, the report data returned as JSON is the same in any language, and status values keep the API codes, such as `enabled`.

For a request example, see [Advertisers](#advertisers). To check which endpoints accept the header, see the [VTEX Ads API reference](https://developers.vtex.com/docs/api-reference/vtex-ads-api).

## Reports

### Advertisers

This endpoint allows you to search for information from all advertisers associated with a publisher account. Data is returned in JSON format by default, but can be exported as XLSX by adding the `download=true` parameter to the query string.

> ℹ️ Only available in publisher view.

#### Request

```http
GET https://api-retail-media.newtail.com.br/report/v2/advertisers?start_date=2025-01-01&end_date=2025-01-01&download=true HTTP/1.1
accept: application/json
accept-language: en
content-type: application/json
x-app-id: <PUBLISHER_APP_ID>
x-api-key: <API_KEY>
```

For the query parameters and response schema, see [Get advertisers report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/v2/advertisers) in the API Reference.

### Publishers

This endpoint allows you to search for publisher information. Data is returned in JSON format by default, but can be exported as XLSX by including the `download=true` parameter in the query string.

> ℹ️ Only available in advertiser view.

#### Request

```http
GET https://api-retail-media.newtail.com.br/report/v2/publishers?start_date=2025-01-01&end_date=2025-01-01 HTTP/1.1
accept: application/json
content-type: application/json
x-app-id: <PUBLISHER_APP_ID>
x-api-key: <API_KEY>
```

For the query parameters and response schema, see [Get publishers report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/v2/publishers) in the API Reference.

### Network publishers

This endpoint allows you to search for information about publishers associated with a **Network** type Publisher account. Data is returned in JSON format by default, but can be exported as XLSX by including the `download=true` parameter in the query string.

> ℹ️ Only publishers operating in Network format have permission to access this report.

#### Request

```http
GET https://api-retail-media.newtail.com.br/report/network/publishers?start_date=2025-01-01&end_date=2025-01-01 HTTP/1.1
accept: application/json
content-type: application/json
x-app-id: <PUBLISHER_APP_ID>
x-api-key: <API_KEY>
```

For the query parameters and response schema, see [Get network publishers report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/network/publishers) in the API Reference.

### Campaigns

This endpoint allows you to search for all available campaigns, applying filters as needed. Data is returned in JSON format by default, but can be exported as XLSX by including the `download=true` parameter in the query string.

#### Request

```http
GET https://api-retail-media.newtail.com.br/campaign/v2?start_date=2025-01-01&end_date=2025-01-01 HTTP/1.1
accept: application/json
content-type: application/json
x-app-id: <PUBLISHER_APP_ID>
x-api-key: <API_KEY>
```

For the query parameters and response schema, see [List campaigns](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/campaign/v2) in the API Reference.

### Ads

This endpoint allows you to search for all available ads, applying filters as needed. Data is returned in JSON format by default, but can be exported as XLSX by including the `download=true` parameter in the query string.

#### Request

```http
GET https://api-retail-media.newtail.com.br/ad/results/v2?start_date=2025-01-01&end_date=2025-01-01 HTTP/1.1
accept: application/json
content-type: application/json
x-app-id: <PUBLISHER_APP_ID>
x-api-key: <API_KEY>
```

For the query parameters and response schema, see [Get ads performance report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/ad/results/v2) in the API Reference.

### New to Brand reports

These endpoints return New to Brand (NTB) metrics for the authenticated advertiser: how many buyers, and how much revenue, came from buyers who had not bought the brand in the previous `lookback_months` months. Data is returned in JSON format only. These endpoints do not accept the `download` parameter. To learn what each metric means, see [New to Brand (NTB) metrics in VTEX Ads](https://help.vtex.com/en/docs/tutorials/vtex-ads-new-to-brand-metrics).

> ⚠️ New to Brand metrics are in open beta, and these endpoints may change. They are available only to advertiser accounts with New to Brand metrics enabled. To enable them, contact the VTEX Ads team. No data is available for periods before the enablement date or before products and brands are mapped, as described in [Mapping products and brands in the VTEX Ads catalog](https://help.vtex.com/en/docs/tutorials/map-products-and-brands-in-vtex-ads-catalog).

#### Request

```http
GET https://api-retail-media.newtail.com.br/report/ntb/advertiser?lookback_months=12 HTTP/1.1
accept: application/json
content-type: application/json
x-app-id: <PUBLISHER_APP_ID>
x-api-key: <API_KEY>
```

When using these endpoints, keep in mind that:

- `lookback_months` is required and accepts `3`, `6`, or `12`.
- Each value refers to the 30-day window ending on the returned `checkpoint_date`, not to a date range of the request. To read an earlier snapshot, send `reference_date`. For a daily series, use `/report/ntb/history` with `start_date` and `end_date`, in an interval of up to 366 days.
- Campaign, publisher, and ad values count only directly attributed purchases, so they do not add up to the advertiser values.
- A `null` field means there is no measure. `0` means no buyer was new to the brand.

For the query parameters and response schema of each endpoint, see the API Reference:

- [Get advertiser New to Brand report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/ntb/advertiser)
- [Get campaigns New to Brand report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/ntb/campaigns)
- [Get publishers New to Brand report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/ntb/publishers)
- [Get ads New to Brand report](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/ntb/ads)
- [Get New to Brand daily history](https://developers.vtex.com/docs/api-reference/vtex-ads-api#get-/report/ntb/history)
