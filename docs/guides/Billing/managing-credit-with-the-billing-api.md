---
title: "Managing credit with the Billing API"
slug: "managing-credit-with-the-billing-api"
hidden: false
createdAt: "2026-12-16T16:46:00.000Z"
updatedAt: "2026-12-17T16:46:00.000Z"
excerpt: "Learn how to build the credit transfer and add-on monitoring flows with the Billing API."
---

The [Billing API](https://developers.vtex.com/docs/api-reference/billing-api) lets you check the [credit wallet](https://help.vtex.com/en/docs/tutorials/credit-wallet) balance of each company, transfer credit between companies of the same economic group, and monitor the Master Data add-on, all through code. This guide shows how to combine the endpoints into integration flows. For the parameters, request and response schemas, and error codes of each endpoint, see the API reference.

> ℹ️ To transfer credit in the Admin instead, see [Transferring credit between companies in the same economic group](https://help.vtex.com/en/docs/tutorials/transferring-credit-between-companies-in-the-same-economic-group). To learn the transfer rules, see [How credit transfer between companies works](https://help.vtex.com/en/docs/tutorials/how-credit-transfer-between-companies-works).

Use the Billing API if you have two or more companies in the same economic group and want to automate the distribution of credit between them. The typical case is a monthly routine: check the balance of each company, define a percentage to share, and move credit from one company to another. With a single company, there's no credit to transfer, but you can still use the API to check the balance and monitor the Master Data add-on.

Two profiles usually work with these endpoints:

- **Who decides the transfers:** Someone with cross-company access to the economic group, meaning access to all of its companies. They can see the balance of each company and decide how much to move from one to another. This is usually a finance or ecommerce manager.
- **Who integrates:** The team that sets up the automation and stores the API keys.

## Before you begin

Make sure you meet the following requirements:

- **Permissions:** The endpoints require the following [License Manager resources](https://help.vtex.com/docs/tutorials/license-manager-resources), in the **Billing** product and **Credit** category:
  - **View Credits:** Covers the balance, overview, statement, and add-on endpoints.
  - **Transfer Credits:** Covers the destinations and transfer endpoints, but it doesn't include viewing. It must be enabled in the source company, which is the company of the API key.

  Grant both resources when the same user or API key needs to view and transfer credit.
- **Authentication:** Use an [API key](https://developers.vtex.com/docs/guides/api-authentication-using-api-keys) in the `X-VTEX-API-AppKey` and `X-VTEX-API-AppToken` headers. Each API key accesses a single company, so create one per company to check the balance of several. Never use API keys in client-side code.
- **Key concepts:** Be familiar with the following concepts:
  - **Amounts:** Fields ending in `UsdCents` are integers in USD cents. For example, `49950` means 499.50 USD.
  - **Companies and accounts:** Credit belongs to the company, not to the account. A company groups one or more VTEX accounts, so a transfer always happens between companies. To learn more, see [Billing structure](https://help.vtex.com/en/docs/tutorials/credit-wallet#billing-structure).
  - **Economic group:** Transfers only work between companies of the same economic group. A company that doesn't belong to a group can still check its balance and monitor the add-on.
  - **Credit validity:** A company whose credit validity has expired can neither send nor receive credit. Received credit follows the validity date of the destination company.
  - **Terminated companies:** A terminated company can't receive credit, but it can still send its remaining balance.

## Instructions

Choose the flow that fits your integration:

- [Rebalancing credit between companies](#rebalancing-credit-between-companies): Check balances and transfer credit between companies of the same economic group.
- [Monitoring the Master Data add-on](#monitoring-the-master-data-add-on): Track the add-on's estimated cost and how long your credit balance covers it.

### Rebalancing credit between companies

Use this flow to move credit between companies at the end of a period, for example, according to a percentage you define.

> ℹ️ A transfer only offsets the invoice if the credit reaches the destination company before VTEX generates the invoice on the first day of the following month. A transfer made after that applies from the next invoice. If the company pays its invoices in the last days of the month, there may not be enough time to transfer, so plan the monthly transfer ahead of that date.

1. **Check the balance of each company.** Call [Get credit balance](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/current) with each company's API key. Don't cache this amount.
2. **Review the consumption.** Before you decide how much to move, call [Get yearly credit overview](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/overview) for the year (for example, `year=2026`) and [List monthly credit movements](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/statements/-year-/-month-) for a specific month (for example, `2026/11`).
3. **Get the destinations.** Call [List transfer destinations](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/transfer-destinations). It lists only the companies that can receive credit right now, so it excludes the company itself, terminated companies, and companies whose credit validity has expired. Use the `CompanyId` from this list instead of typing a company ID manually.
4. **Send the transfer.** Call [Transfer credit to another company](https://developers.vtex.com/docs/api-reference/billing-api#post-/api/billing/credits/transfers) with the destination, the amount in whole cents, and a unique `IdempotencyKey`. Credit always leaves the company of the API key used in the request.

    > ❗ Transfers can't be undone through the API. Confirm the amount and the destination before you send the request.

5. **Retry safely.** If a request times out or the connection drops, send the identical request again with the same `IdempotencyKey`. The API returns the original transfer and moves no credit a second time. Don't generate a new key to retry, since that could move the credit twice. Reusing a key with a different amount or destination returns a `409` error.
6. **Confirm the result.** Call [Get credit balance](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/current) and [List monthly credit movements](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/statements/-year-/-month-) for the current month, for both companies if you display both.

### Monitoring the Master Data add-on

Master Data is currently the only add-on that consumes credit. Call [Get add-on usage, cost and coverage](https://developers.vtex.com/docs/api-reference/billing-api#get-/api/billing/credits/add-ons/master-data) periodically to check its estimated cost and how long the credit balance covers it. Use the following fields in the response:

- **Coverage alerts:** `CoverageMonths` shows how many months the balance covers the estimated cost. Compare it with a limit you define, such as three months, and notify your finance team when it falls below. The value is `null` when there is no balance or no estimated cost.
- **Estimated cost:** `EstimatedMonthlyCostAmount` and `EstimatedMonthlyCostCurrency` show the monthly cost at the current volume, in the contract currency. Use them for financial forecasting and budgeting. The coverage already accounts for the conversion to your USD balance, so you can display it directly.
- **Pricing tier:** `ActiveTierIndex` shows the pricing tier of the current volume, starting at 1. The tier limits aren't returned.
- **Trend:** `MonthlyDocumentCounts` lists the document volume of the last six months, oldest first. The last item is the current month. Use it to anticipate cost increases.
- **Freshness:** `DocumentCountUpdatedAt` shows when the current month's volume was last measured.
- **Companies without the add-on:** If the company has no Master Data add-on, the endpoint returns a `404` error. This is the normal response for most companies, so hide the Master Data panel instead of displaying an error.

To estimate how long the overall balance lasts, divide the balance by the average `ConsumedUsdCents` of the closed months from the yearly overview. Leave out the current month, since it's incomplete and understates the consumption.

A forecasting routine can follow these steps:

1. Call the endpoint periodically and check `DocumentCountUpdatedAt` to see when the volume was measured.
2. Compare the volume of the last months to see whether the cost tends to rise.
3. Read `CoverageMonths` and compare it with your limit.
4. If the coverage is low, notify your finance team or, in a group with several companies, transfer credit from a company with a surplus.

## Best practices for building an interface

If you display this information in your own interface, consider the following recommendations:

- Request **Get credit balance**, **Get yearly credit overview**, and **Get add-on usage, cost and coverage** in parallel, since they are independent.
- Never cache **Get credit balance**. Overviews and statements of closed periods can be cached.
- After a transfer, refresh the balance, the overview of the current year, and the credit statement of the current month, for both companies if you display both.
- Display the transfer action only to users who can use it. A `403` error on the destinations list is the signal to hide it.
