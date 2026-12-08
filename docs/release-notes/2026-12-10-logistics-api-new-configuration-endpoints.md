---
title: "Logistics API: New endpoints for pickup point search radius and weight range settings"
slug: "2026-12-10-logistics-api-new-configuration-endpoints"
hidden: false
type: "added"
createdAt: "2026-12-10T14:00:00.000Z"
excerpt: "Manage the pickup point search radius and the weight range behavior of freight tables through new Logistics API endpoints."
---

The [Logistics API](https://developers.vtex.com/docs/api-reference/logistics-api) now has new endpoints to read and update two account settings through the API: the search radius for [pickup points](https://help.vtex.com/en/tutorial/pickup-points--2fljn6wLjn8M4lJHA6HP3R) and the `alwaysRespectWeightRange` setting, which defines how [freight table](https://help.vtex.com/en/tutorial/shipping-rate-template--tutorials_127) weight ranges are applied in shipping calculation.

Both settings are configured per account. If you have a main account with multiple franchise or seller accounts, each one has its own value for each setting.

## What has been added?

### Pickup point search radius

The search radius is the maximum distance, in kilometers, from the shopper's shipping address within which pickup points are searched and offered at checkout. Two new endpoints are available under the **Pickup points** section:

- `GET` [Get pickup point search radius](https://developers.vtex.com/docs/api-reference/logistics-api#get-/api/logistics/pvt/configuration/pickup-points/radius): Returns the search radius configured in the account. If it has never been configured, the endpoint returns the default value of `100` km.
- `PUT` [Update pickup point search radius](https://developers.vtex.com/docs/api-reference/logistics-api#put-/api/logistics/pvt/configuration/pickup-points/radius): Updates the search radius of the account. The value must be greater than `0` and up to `1000` km. Values outside this range return a `400 Bad Request` error.

>⚠️ The search radius works together with the postal code ranges of your [shipping policies](https://help.vtex.com/en/tutorial/shipping-policy--tutorials_140). Make sure the shipping policies associated with your pickup points cover the area defined by the radius. Otherwise, shoppers outside those postal codes won't see pickup points, even if they are within the radius.

### Weight range configuration

The `alwaysRespectWeightRange` setting defines how shipping is calculated when the order weight doesn't fit any weight range of the freight table:

- `false` (default): The maximum volume fallback is applied, and the shipping cost is calculated based on the maximum volume allowed for the shipment (`MaxVolume` column) instead of the weight ranges.
- `true`: Weight ranges are strictly respected. Orders outside the weight ranges don't receive that shipping option, which may reduce the shipping options available at checkout.

Two new endpoints are available under the **Freight values** section:

- `GET` [Get weight range configuration](https://developers.vtex.com/docs/api-reference/logistics-api#get-/api/logistics/pvt/configuration/always-respect-weight-range): Returns the current value of the setting. If it has never been configured, the endpoint returns `false`.
- `PUT` [Update weight range configuration](https://developers.vtex.com/docs/api-reference/logistics-api#put-/api/logistics/pvt/configuration/always-respect-weight-range): Updates the setting. Requests with a missing or non-boolean `alwaysRespectWeightRange` field return a `400 Bad Request` error.

## What needs to be done?

No action is required. Accounts that don't change these settings keep their current behavior.

To use the new endpoints, keep in mind that:

- Each `PUT` request changes only its own setting and keeps the other logistics settings of the account unchanged.
- Each account has its own values. Updating a setting in a marketplace doesn't change it in its seller or franchise accounts, so you need to send the request to each account you want to configure.
- `PUT` requests require the **Logistics full access** resource. For the weight range configuration, **Logistics shipping full access** also works. `GET` requests also accept **Logistics viewer**. See the [Logistics API reference](https://developers.vtex.com/docs/api-reference/logistics-api) for the full permissions of each endpoint.
