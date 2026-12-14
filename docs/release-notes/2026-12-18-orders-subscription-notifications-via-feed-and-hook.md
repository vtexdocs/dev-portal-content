---
title: "Orders: Subscription notifications via Feed and Hook"
slug: "2026-12-18-orders-subscription-notifications-via-feed-and-hook"
hidden: false
type: "added"
excerpt: "Feed v3 and Hook now notify you of changes in subscriptions and subscription cycles. Existing integrations require no action."
createdAt: "2026-12-18T00:00:00.000Z"
updatedAt: "2026-12-18T00:00:00.000Z"
---

We added a new filter type to Feed v3 and Hook so you can be notified about changes in subscriptions and subscription cycles without querying the Subscriptions APIs. This feature lets you follow subscription changes with the same mechanism you already use for orders. This is available for all accounts.

## What has changed?

Before, the only way to know which subscriptions were created, changed, or executed was to query the Subscriptions APIs. Now, you can set the `FromSubscriptionUpdates` filter in the [Create or update Feed configuration](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/orders/feed/config) or [Create or update hook configuration](https://developers.vtex.com/docs/api-reference/orders-api#post-/api/orders/hook/config) endpoints to receive events about changes in subscriptions (`SUBSCRIPTIONS_UPDATE`) and subscription cycle executions (`SUBSCRIPTIONS_CYCLE`).

Instead of a JSONata expression, you filter the events by `domain`, `eventType`, and `status`, using the new `subscriptionUpdate` object. The event data comes in the new `sourceData` field, which is `null` for the `FromOrders` and `FromWorkflow` filters.

The payload includes the `customerId` but not the customer's email. Events aren't guaranteed to arrive in order, and events from before the configuration aren't sent.

## What needs to be done?

To receive subscription notifications, configure Feed v3 or Hook with the `FromSubscriptionUpdates` filter. Existing integrations require no action.

To learn more, read the [Feed v3](https://developers.vtex.com/docs/guides/orders-feed#fromsubscriptionupdates) and [Subscriptions](https://developers.vtex.com/docs/guides/subscriptions) guides.
