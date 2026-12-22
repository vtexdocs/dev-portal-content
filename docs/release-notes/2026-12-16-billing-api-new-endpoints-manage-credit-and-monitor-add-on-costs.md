---
title: "Billing API: New endpoints to manage credit and monitor add-on costs"
slug: "2026-12-16-billing-api-new-endpoints-manage-credit-and-monitor-add-on-costs"
hidden: false
type: "added"
createdAt: "2026-12-16T16:46:00.000Z"
updatedAt: "2026-12-17T16:46:00.000Z"
excerpt: "Check your credit balance, transfer credit between companies of the same economic group, and monitor the Master Data add-on cost and coverage through the new Billing API."
---

The new [Billing API](https://developers.vtex.com/docs/api-reference/billing-api) is now available to all merchants. With it, you can check the [credit wallet](https://help.vtex.com/en/docs/tutorials/credit-wallet) balance of each company, follow how credit was earned and spent, and transfer credit between companies of the same economic group programmatically.

The credit transfer feature was already available in the VTEX Admin. Now, if you have two or more companies in the same economic group, you can automate it. The API also returns the usage, estimated cost, and credit coverage of the Master Data add-on.

## What has changed?

The Billing API includes the following endpoints, organized into two sections in the API reference:

### Credit wallet management

- `GET` [Get credit balance](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/current): Returns the credit balance the company can spend now.
- `GET` [Get yearly credit overview](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/overview): Returns the credit totals of a year and a summary of each month.
- `GET` [List monthly credit movements](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/statements/-year-/-month-): Returns every credit movement of a month, with the balance after each line.
- `GET` [List transfer destinations](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/transfer-destinations): Lists the companies of the economic group that can receive credit now.
- `POST` [Transfer credit to another company](https://developers.vtex.com/docs/api-reference/billing-api#post-/api/billing/credits/transfers): Transfers credit to another company of the same economic group. The request uses an `IdempotencyKey`, so it can be safely retried.

### Add-ons cost and consumption

- `GET` [Get add-on usage, cost and coverage](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/add-ons/master-data): Returns the usage, estimated monthly cost, and number of months that the credit balance covers the cost of the Master Data add-on.

## Why did we make this change?

The Billing API lets you automate credit management and gives you visibility into the cost of the Master Data add-on, without relying on manual tasks in the VTEX Admin.

## What needs to be done?

No action is required. Existing integrations aren't affected.

Before using the new endpoints, keep in mind that:

- The endpoints require the following [License Manager resources](https://help.vtex.com/en/docs/tutorials/license-manager-resources), in the **Billing** product and **Credit** category:
  - **View Credits:** Covers the balance, overview, statement, and add-on endpoints.
  - **Transfer Credits:** Covers the destinations and transfer endpoints.

  The resources are independent, so grant both if a user or API key needs to view and transfer credit.
- Each API key accesses a single company. To check the balance of several companies, create one API key per company.

To learn how to use the new endpoints, see [Managing credit with the Billing API](https://developers.vtex.com/docs/guides/managing-credit-with-the-billing-api).
