---
title: "Seller management API integration guide"
slug: "seller-management-api-integration-guide"
hidden: false
excerpt: "Learn which Seller Register API calls to use, and in what order, to invite, activate, configure, and set commissions for sellers in your marketplace."
createdAt: "2026-12-04T00:00:00.000Z"
updatedAt: "2026-12-04T00:00:00.000Z"
---

As a marketplace, you can manage the full seller lifecycle through the API. You can invite a seller to join your marketplace, follow the invitation, activate the seller, create the seller account, configure the account and its sales channels, and define commissions.

This guide shows which calls to use, in what order, and how they connect. It does not repeat the request and response details of each endpoint. For those, see the [Marketplace API reference](https://developers.vtex.com/docs/api-reference/marketplace-apis).

The calls follow the order below. Each step depends on the status or the ID returned by the previous one. The table lists the goal, endpoint, and condition of each step, and the diagram shows the same flow. The sections after this introduction describe each step in detail.

| Step | Goal | Endpoint | Condition |
| :--- | :--- | :--- | :--- |
| [1. Invite the seller](#1-invite-the-seller) | Send the invitation email | [Invite seller lead](https://developers.vtex.com/docs/api-reference/marketplace-apis#post-/seller-register/pvt/seller-leads) | None |
| [2. Track the invitation](#2-track-the-invitation) | Check the status of the lead | [List seller leads](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/seller-leads) and [Get seller lead's data by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/seller-leads/-sellerLeadId-) | None |
| [3. Resend the invitation](#3-resend-the-invitation-optional) | Send the invitation email again | [Resend seller lead invite](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/seller-leads/-sellerLeadId-/status) | Lead status is `invited` |
| [4. Accept the invitation](#4-accept-the-invitation) | Confirm that the seller joins | [Accept seller lead](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/seller-leads/-sellerLeadId-) | None |
| [5. Create the seller account](#5-create-the-seller-account) | Create the seller account and affiliation | [Create seller from lead](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/seller-leads/-sellerLeadId-/seller) | Lead status is `accepted` |
| [6. Configure the seller account](#6-configure-the-seller-account) | Add or update account settings | [Configure seller account](https://developers.vtex.com/docs/api-reference/marketplace-apis#post-/seller-register/pvt/sellers) and [Update seller by seller ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#patch-/seller-register/pvt/sellers/-sellerId-) | Seller exists |
| [7. Map sales channels](#7-map-sales-channels) | Connect your sales channels to the seller's affiliate | [Upsert sales channel mapping](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/sellers/-sellerId-/sales-channel/mapping) | Seller exists |
| [8. Configure commissions](#8-configure-commissions) | Define the commission per category | [Upsert seller commissions in bulk](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/sellers/-sellerId-/commissions) | Seller exists |

```mermaid
flowchart LR
  A[Invite seller lead] --> B[Accept seller lead]
  B --> C[Create seller from lead]
  C --> D[Configure seller account]
  D --> E[Map sales channels]
  E --> F[Configure commissions]
```

> ℹ️ The seller invitation flow applies to sellers invited through the [Seller Portal](https://developers.vtex.com/docs/guides/marketplace-overview).

## Before you begin

Make sure you have the following in place before you start.

- **Credentials:** An `appKey` and `appToken` for your marketplace account. To create them, see [Authentication](https://developers.vtex.com/docs/guides/getting-started-authentication#creating-the-appkey-and-apptoken).
- **Permissions:** The `appKey` profile must include the Seller Register resources. Since March 1, 2026, requests without them return `403 Forbidden`.
  - `View Seller`: required for GET requests.
  - `Save Seller`: required for POST, PUT, and PATCH requests.
  - `Access the Marketplace Network`: required if your integration also uses Marketplace Network features.

  For details, see the release note [Granular permissions for Seller Register API and Marketplace Network](https://developers.vtex.com/docs/release-notes/2025-12-23-granular-permissions-seller-marketplace-api).
- **Sales channels:** The trade policies (sales channels) that you will map to sellers. Define them in the VTEX Admin before you configure sellers. For more information, see [Integrating VTEX stores](https://developers.vtex.com/docs/guides/integrating-vtex-stores).
- **Affiliate ID (VTEX sellers):** The seller creates an affiliate in their own store, under **Store Settings > Orders > Settings > Affiliates**, and shares the affiliate ID with you. You use it when you map sales channels.

## Identifiers used in the flow

Two IDs identify a seller during the flow. Use the right one for each call.

- **`sellerLeadId`:** Identifies the invitation. Use it for all calls on the invitation, from step 2 to step 5. You can find it with [List seller leads](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/seller-leads).
- **`sellerId`:** Identifies the seller account. Use it for all calls from step 6 onward. It exists after the seller account is created, and you can find it with [List sellers](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/sellers).

## 1. Invite the seller

Send the invitation with [Invite seller lead](https://developers.vtex.com/docs/api-reference/marketplace-apis#post-/seller-register/pvt/seller-leads). The request sends an email to the seller with a link to activate their store.

- The link is unique for each seller and is valid for seven days.
- You can customize the email template in the **Message Center** section of the VTEX Admin.

## 2. Track the invitation

Use the following calls to check where each invitation is:

- [List seller leads](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/seller-leads) returns all invitations sent by your marketplace. You can filter the results with optional query parameters.
- [Get seller lead's data by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/seller-leads/-sellerLeadId-) returns the data of one invitation.

Each lead includes the following fields: `id`, `createdAt`, `status`, `isConnected`, `sellerEmail`, `sellerName`, `salesChannel`, and `email`.

The `status` field shows the stage of the lead. The calls in the next steps depend on this value:

| Status | Meaning |
| :--- | :--- |
| `invited` | The invitation was sent and the seller has not accepted it yet. |
| `accepted` | The seller accepted the invitation. You can create the seller account. |
| `connected` | The lead is already connected. Calls that require the status `invited` or `accepted` are not fulfilled. |

## 3. Resend the invitation (optional)

If the seller did not act on the invitation, use [Resend seller lead invite](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/seller-leads/-sellerLeadId-/status) to send it again.

This call only works for leads with the status `invited`. For leads with the status `accepted` or `connected`, the call is not fulfilled.

## 4. Accept the invitation

The seller onboarding wizard calls [Accept seller lead](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/seller-leads/-sellerLeadId-) when the seller confirms the invitation. Your marketplace can call the same endpoint to accept the lead manually and continue the onboarding process.

After this step, the lead status is `accepted`.

## 5. Create the seller account

Call [Create seller from lead](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/seller-leads/-sellerLeadId-/seller) to create the seller account. The account is created by an internal billing service.

This call only works for leads with the status `accepted`. For leads with the status `invited` or `connected`, the call is not fulfilled.

> ⚠️ Without this step, the seller has no account and is not affiliated with your marketplace. Continue to the next steps only after the account is created.

After the account is created, use [List sellers](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/sellers) to find the new `sellerId`. You need it for the rest of the flow.

## 6. Configure the seller account

Use the account endpoints to add or update the settings of a seller account.

- [Configure seller account](https://developers.vtex.com/docs/api-reference/marketplace-apis#post-/seller-register/pvt/sellers) (`POST`) configures the account of a seller that accepted the invitation. Call it after you create the seller account in step 5.
- [Update seller by seller ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#patch-/seller-register/pvt/sellers/-sellerId-) (`PATCH`) updates the settings of an existing seller. Send only the fields you want to change.

To check the result, use the following calls:

- [List sellers](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/sellers) lists the sellers registered in your marketplace. Use the `sc` query parameter to filter by trade policy (sales channel).
- [Get seller data by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/sellers/-sellerId-) returns the data of one seller. Use the `sc` query parameter to filter by sales channel.

> ℹ️ For VTEX sellers that use Multilevel Omnichannel Inventory (MOI), set the `fulfillmentEndpoint` field when you configure the seller account. For the required format, see [Multilevel Omnichannel Inventory](https://developers.vtex.com/docs/guides/multilevel-omnichannel-inventory#setup-for-vtex-marketplaces).

## 7. Map sales channels

### Affiliates

Each sales channel mapping connects your trade policy to the seller's affiliate. The affiliate endpoints manage affiliate configurations:

- [List affiliates](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/fulfillment/pvt/affiliates) (`GET`) lists all affiliate configurations in a store.
- [Get affiliate by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/fulfillment/pvt/affiliates/-affiliateId-) (`GET`) retrieves one affiliate configuration.
- [Update affiliate by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/fulfillment/pvt/affiliates/-affiliateId-) (`PUT`) updates one affiliate configuration.
- [Delete affiliate by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#delete-/fulfillment/pvt/affiliates/-affiliateId-) (`DELETE`) deletes one affiliate configuration.

### Mapping

Use [Upsert sales channel mapping](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/sellers/-sellerId-/sales-channel/mapping) to connect your trade policies (sales channels) to the seller's affiliate. A seller can have more than one trade policy with your marketplace, each with its own affiliate. The mapping defines which catalog, prices, inventory, logistics, and payment settings apply to each sales channel.

To check the mapping, use [Get sales channel mapping data](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/sellers/-sellerId-/sales-channel/mapping).

> ℹ️ An approved offer appears in the storefront only if the seller is mapped to the sales channel that your store uses. If an offer does not appear, check this mapping first.

## 8. Configure commissions

Commissions are defined per seller and per category. Use the following endpoints:

- [Upsert seller commissions in bulk](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/sellers/-sellerId-/commissions) (`PUT`) defines commissions for one or more categories in the same call. Send an array with one object for each category.
- [List seller commissions by seller ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/sellers/-sellerId-/commissions) (`GET`) returns all commissions configured for a seller.
- [Get seller commissions by category ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/sellers/-sellerId-/commissions/-categoryId-) (`GET`) returns the commission applied to one category of a seller.
- [Remove seller commissions by category ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#delete-/seller-register/pvt/sellers/-sellerId-/commissions/-categoryId-) (`DELETE`) removes the commission of one category.

The request body of the bulk upsert is an array of commission objects. Each object has the following fields:

| Field | Type | Description |
| :--- | :--- | :--- |
| `categoryId` | String | ID of the category that the commission applies to. |
| `categoryFullPath` | String or `null` | Full path of the category. The example below sends `null`. |
| `productCommissionPercentage` | Number | Commission percentage applied to the products of the category. |
| `freightCommissionPercentage` | Number | Commission percentage applied to the shipping of the orders in the category. |

Example for one category:

```json
[
  {
    "categoryId": "6",
    "categoryFullPath": null,
    "productCommissionPercentage": 9.85,
    "freightCommissionPercentage": 2.43
  }
]
```

To define commissions for more than one category, add one object to the array for each category.

> ℹ️ Commission values are also used to split payments between the marketplace and sellers. For more information, see [Split payouts on payment provider protocol](https://developers.vtex.com/docs/guides/split-payouts-on-payment-provider-protocol).

## Delete an invitation

Use [Delete seller lead](https://developers.vtex.com/docs/api-reference/marketplace-apis#delete-/seller-register/pvt/seller-leads/-sellerLeadId-) to permanently delete an invitation that the seller has not accepted yet. This action cannot be undone.

If the seller has already accepted the invitation, you cannot delete the lead through the API. To stop the seller from selling, pause the seller in the VTEX Admin.

To start the process again for a seller who has not accepted the invitation, delete the lead and invite the seller again.

## What you can't do through the API

The following actions are available only in the VTEX Admin:

- Customize the invitation email template, in the **Message Center** section.
- Pause an accepted seller.
- Map categories, brands, and specifications, and approve received SKUs. For more information, see [Integrating VTEX stores](https://developers.vtex.com/docs/guides/integrating-vtex-stores#map-catalog-architecture).

Some approval settings for received SKUs can be managed through the API. For more information, see the [Marketplace API suggestions endpoints](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions).

## Troubleshooting

| Symptom | Likely cause | What to do |
| :--- | :--- | :--- |
| `403 Forbidden` | The `appKey` profile does not have the `View Seller` or `Save Seller` resource. | Add the resources to the profile in **Account Settings > User Roles**. See [Granular permissions](https://developers.vtex.com/docs/release-notes/2025-12-23-granular-permissions-seller-marketplace-api). |
| Create seller from lead is not fulfilled | The lead status is `invited` or `connected`. | Accept the lead first, if its status is `invited`. Check the status with [List seller leads](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/seller-leads). |
| Resend invite is not fulfilled | The lead status is `accepted` or `connected`. | The seller already responded. You do not need to resend the invitation. |
| Delete seller lead is not possible | The seller accepted the invitation. | Pause the seller in the VTEX Admin. |
| Offer does not appear in the storefront | The seller is not mapped to the sales channel used by your store. | Check the mapping with [Get sales channel mapping data](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/sellers/-sellerId-/sales-channel/mapping). |