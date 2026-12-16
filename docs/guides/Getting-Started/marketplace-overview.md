---
title: "Marketplace"
slug: "marketplace-overview"
hidden: false
createdAt: "2023-07-19T17:08:52.219Z"
updatedAt: "2026-05-29T00:00:00.000Z"
excerpt: "Integration guide for VTEX or external Marketplaces and Sellers"
hidePaginationPrevious: false
hidePaginationNext: false
seeAlso:
 - "/docs/guides/getting-started-with-storefront-solutions"
 - "/docs/guides/multilevel-omnichannel-inventory"
 - "/docs/guides/orders-overview"
---

>ℹ️ Help us improve our documentation! Tell us about your experience with this article by filling out [this form](https://forms.gle/fQoELRA1yfKDqmAb8).

We define marketplace as the environment where sellers expose their products and also where consumers make purchases and pay for an order. Sellers in turn are commonly the owners of the products and responsible for delivering the products to shoppers. Because VTEX promotes digital collaboration in different settings, in addition to selling their products in other marketplaces, sellers can become marketplaces themselves. Learn more about partners and growth opportunities in [Marketplace Strategies at VTEX](https://help.vtex.com/en/tutorial/estrategias-de-marketplace-na-vtex--tutorials_402).

## Understanding the marketplace architecture

The architecture of a VTEX store allows merchants to become marketplaces or sellers in other VTEX stores without the need for any additional development, that is, every VTEX store is a seller in its own marketplace environment and can also be a seller in other environments like VTEX marketplaces (native marketplaces) or external (certified marketplaces or partners).

![VTEX<>VTEX Integration](https://raw.githubusercontent.com/vtexdocs/dev-portal-content/main/docs/guides/Getting-Started/quick-start-guide-marketplace-integracao-vtex-vtex.jpg)

- **VTEX Marketplace:** Store environment hosted on the VTEX platform responsible for product sales, checkout, and payment.
- **External Marketplace:** Showcase store hosted on platforms external to VTEX and responsible for product sales, checkout, and payment.
- **VTEX Seller**: Store hosted on the VTEX platform that owns the products and is usually responsible for fulfilling orders to the consumer.
- **External Seller:** Store hosted on another platform, or that is not yet hosted on any platform, which owns the products and is usually responsible for fulfilling orders to the consumer. A VTEX marketplace may be interested in integrating with this external store, in order to offer its products.

## Configuring VTEX Marketplace

To operate as a marketplace, it is necessary to configure your store according to the steps described in [Configuring VTEX Marketplace](https://help.vtex.com/en/tutorial/configuring-vtex-marketplace--7splyp5MqIyt2Iyz5jsNzb).

The actions that can be performed via API are the following:

- [Adding seller](#1-marketplace-adding-sellers)
- [Configuring seller selection at checkout](https://developers.vtex.com/docs/guides/checkout-overview)
- [Customizing the marketplace storefront](#customizing-the-marketplace-storefront)
- [Configure payments](https://developers.vtex.com/docs/guides/payments-integration-guide)

## Customizing the marketplace storefront

As a VTEX marketplace, your storefront is where approved seller offers are displayed and where shoppers complete checkout. After integrating sellers and cataloging offers, you can customize how products and seller information appear to customers.

The customization approach depends on your storefront technology. See [Getting started with storefront solutions](https://developers.vtex.com/docs/guides/getting-started-with-storefront-solutions) to compare FastStore, Store Framework, and CMS Portal (Legacy), including marketplace support for each option.

### Store Framework

With Store Framework, you customize the storefront by composing blocks exported by VTEX apps in your theme. For marketplace specific use cases, see [Displaying sellers and approved offers](#displaying-sellers-and-approved-offers).

- [Store Framework](https://developers.vtex.com/docs/guides/store-framework)
- [Seller Selector](https://developers.vtex.com/docs/guides/vtex-seller-selector)
- [Using CSS handles for store customizations](https://developers.vtex.com/docs/guides/vtex-io-documentation-using-css-handles-for-store-customization)
- [Working with Site Editor](https://developers.vtex.com/docs/guides/store-framework-working-with-site-editor)

### FastStore

FastStore does not provide a native seller selector component. To display seller information or offers in a custom way, you can override existing components or create a new section to build the storefront content your marketplace needs.

- [Overrides overview](https://developers.vtex.com/docs/guides/faststore/overrides-overview)
- [Creating a new section](https://developers.vtex.com/docs/guides/faststore/developing-and-overriding-components-creating-a-new-section)
- [Using themes overview](https://developers.vtex.com/docs/guides/faststore/using-themes-overview)

### Common marketplace storefront customizations

Beyond the storefront technology guides above, there are marketplace-specific behaviors that affect what shoppers see, regardless of your storefront stack. These are driven by catalog and seller settings rather than by the theme alone, as described in the sections below.

#### Displaying sellers and approved offers

When more than one seller offers the same SKU, you can let shoppers compare offers and choose where to buy. In Store Framework, the [Seller Selector](https://developers.vtex.com/docs/guides/vtex-seller-selector) app renders the available sellers for a product, including price, shipping, and a buy button per seller.

To enable it, add the `link-seller` block to your product page (`store.product`) template. It displays a link with the number of sellers for the product and opens the Seller Selector page:

```json
"flex-layout.col#right-col": {
  "props": {
    "preventVerticalStretch": true,
    "rowGap": 0
  },
  "children": [
    "product-name",
    "link-seller",
    "product-price#product-details",
    "flex-layout.row#buy-button"
  ]
}
```

Keep in mind that an approved offer is only displayed in the storefront if the seller is mapped to the [Sales channel](https://help.vtex.com/en/tutorial/como-funciona-uma-politica-comercial--6Xef8PZiFm40kg2STrMkMV) used by that store. If an offer is approved but does not appear in the storefront, the trade policy mapping is the first thing to check.

#### Controlling price and availability before the shopper sets a location

During navigation stages where the store does not yet know the shopper's location (such as the home page, category pages, and shelves), the storefront cannot evaluate every seller's delivery area. In this context, VTEX shows price and availability based only on the main seller and on comprehensive sellers.

A seller is comprehensive when its `isBetterScope` property is set to `true`, which tells VTEX that its products can be shown in navigation contexts without a defined location. This behavior also applies in the cart until the shopper informs a delivery ZIP code.

Set a seller as comprehensive only when its delivery area is relevant to most of your customer base. If you set a seller with restricted coverage as comprehensive, shoppers may see price and availability that do not apply to their region, and they will only find out after entering the ZIP code, hurting the experience.

#### Seller selection at checkout

When multiple sellers offer the same SKU, the [white label seller selection algorithm](https://help.vtex.com/en/tutorial/white-label-sellers-selection-algorithm--3MemNQ4pKkWCpMdzI27AHa) determines which seller fulfills the item, considering criteria such as price and delivery conditions for the shopper's address. To configure how sellers are selected and displayed during checkout, see [Checkout overview](https://developers.vtex.com/docs/guides/checkout-overview).

## Integrating External Marketplaces or External Sellers

The Marketplace Protocol is a set of API requests and definitions to help you integrate external sellers into a VTEX marketplace, as well as external marketplaces into VTEX sellers.

- **External seller protocol:** If you are a VTEX marketplace and want to integrate offers from an external seller into your catalog, see our [External Seller Integration Guide](https://developers.vtex.com/docs/guides/external-seller-integration-guide).
- **External marketplace protocol:** If you are an external marketplace that wants to integrate with a VTEX seller, see [External Marketplace Integration Guide](https://developers.vtex.com/docs/guides/external-marketplace-integration-guide) to learn how to develop a custom connector to integrate with the architecture and catalog of VTEX sellers.

### Phase overview

After choosing the appropriate integration model, the marketplace workflow can be broken down into four main phases.

| Phase | Section | Main actors |
| --- | --- | --- |
| Seller onboarding | [1. Marketplace: Adding Sellers](#1-marketplace-adding-sellers) | Marketplace, Seller |
| Suggestions | [2. Sending and managing suggestions](#2-sending-and-managing-suggestions) | Seller |
| Cataloging | [3. Marketplace: Cataloging offers](#3-marketplace-cataloging-offers) | Marketplace |
| Ongoing sync | [4. Managing Catalog](#4-managing-catalog) | Seller, Marketplace |

## 1. Marketplace: Adding Sellers

VTEX marketplaces that want to make products from sellers available in their store must go over some processes. The first step is to find out if the seller you want to connect to is a VTEX seller or an external seller. For *external sellers*, verify the [External Seller Integration Guide](https://developers.vtex.com/docs/guides/external-seller-integration-guide) and for *VTEX sellers*, follow the steps below.

### Marketplace: Adding a seller to the Seller Portal

The [Seller Portal](https://help.vtex.com/en/tutorial/seller-portal-primeiros-passos-para-o-marketplace--6ccErY3mCcfoW0qGXf167) is an edition of the VTEX platform with essential functionalities available, so that external or VTEX sellers can quickly integrate into VTEX marketplaces.

>ℹ️ The Seller Portal has default version developed by VTEX and if the marketplace wants its own customized version, it can develop from the VTEX version following the [Seller Portal Edition App](https://developers.vtex.com/docs/guides/seller-portal-edition-app) guide.

To integrate a partner's products to your marketplace using the Seller Portal as a solution, there is a flow of actions to be performed by marketplace and seller, see the image below.

![Seller_Portal_Steps_Integration](https://raw.githubusercontent.com/vtexdocs/dev-portal-content/main/docs/guides/Getting-Started/quick-start-guide-marketplace-seller-portal-steps.png)

The marketplace is responsible for onboarding new sellers. In other words, it is the role of the marketplace to support the seller's experience in the Seller Portal. For information about seller actions, see [Seller Portal: First Steps for the Seller](https://help.vtex.com/en/tutorial/seller-portal-primeiros-passos--6w1vBdRH2uuBGmUqgNQjwK).

To  invite and activate sellers, the marketplace must follow the endpoints listed below in the order represented. For the complete flow, including account configuration and commissions, see the [Seller management API integration guide](https://developers.vtex.com/docs/guides/seller-management-api-integration-guide). For the action of approving offers, see the section [Cataloging offers](#3-marketplace-cataloging-offers).

   1. POST - [Invite Seller Lead](https://developers.vtex.com/docs/api-reference/marketplace-apis#post-/seller-register/pvt/seller-leads)  
   2. PUT - [Accept Seller Lead](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/seller-leads/-sellerLeadId-)  
   3. PUT - [Create Seller from Lead](https://developers.vtex.com/docs/api-reference/marketplace-apis/#put-/seller-register/pvt/seller-leads/-sellerLeadId-/seller)  

In the same category of Seller invite, you will also find the endpoints:

- GET - [List Seller Leads](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/seller-leads): Returns a list of all sellers that have been invited by the marketplace.
- GET - [Get Seller Lead's Data by Id](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/seller-leads/-sellerLeadId-): Marketplace gets a list of the sellers invited to its own environment.
- PUT - [Resend Seller Lead Invite](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/seller-leads/-sellerLeadId-/status): Marketplace resends the invitation to the desired seller.
- DELETE - [Delete Seller Lead](https://developers.vtex.com/docs/api-reference/marketplace-apis#delete-/seller-register/pvt/seller-leads/-sellerLeadId-): Allows the marketplace to delete a seller previously invited to its environment, if the seller has not yet accepted the invitation.

### Sellers: Configuring your Seller Portal environment

To learn how to configure your brand new Seller Portal environment and other seller actions, see [Seller Portal: First Steps for the Seller](https://help.vtex.com/en/tutorial/how-to-set-up-your-store-on-seller-portal--6w1vBdRH2uuBGmUqgNQjwK). To integrate with your ERP, check out our [ERP integration guide](https://developers.vtex.com/docs/guides/erp-integration-guide).

Catalog integration must be done manually through the Seller Portal interface or massively through REST API, using [Catalog API - Seller Portal](https://developers.vtex.com/docs/api-reference/catalog-api-seller-portal). It is not possible to integrate Catalog via spreadsheet nor via SOAP API (Webservice).

### Marketplace: Adding and configuring a seller's account to VTEX Commerce

To configure the account of a seller that has already accepted the invitation and to update its settings, the marketplace will use the following endpoints.

- POST - [Configure Seller Account](https://developers.vtex.com/docs/api-reference/marketplace-apis#post-/seller-register/pvt/sellers): Configure a specific seller's account, ultimately adding a seller to a marketplace's environment.
- PATCH - [Update Seller by Seller ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#patch-/seller-register/pvt/sellers/-sellerId-): for when the marketplace needs to make updates to the settings of a specific seller.
- PUT - [Upsert Sales Channel Mapping](https://developers.vtex.com/docs/api-reference/marketplace-apis/#put-/seller-register/pvt/sellers/-sellerId-/sales-channel/mapping): when the seller has two affiliates pointing to the same marketplace, the account settings will be done through this endpoint.

After configuring the account, the marketplace will be able to verify the settings made.

- GET - [List Sellers](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/sellers): Retrieve a list of sellers registered in the marketplace, and this list can be filtered by the configured [sales channel](https://help.vtex.com/en/tutorial/como-funciona-uma-politica-comercial--6Xef8PZiFm40kg2STrMkMV).
- GET - [Get Seller data by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#get-/seller-register/pvt/sellers/-sellerId-): Retrieve information on a specific seller, it is also possible to filter by sales channel.
- GET - [Get Sales Channel Mapping Data](https://developers.vtex.com/docs/api-reference/marketplace-apis/#get-/seller-register/pvt/sellers/-sellerId-/sales-channel/mapping): Retrieve information about mapping between your sales channels and a specific seller.

### Configuring seller's commission

The marketplace will configure the seller's commissions after the initial configurations. To perform this action, use the following endpoint.

- PUT - [Upsert Seller Commissions in Bulk](https://developers.vtex.com/docs/api-reference/marketplace-apis#put-/seller-register/pvt/sellers/-sellerId-/commissions): To define commissions for one or more categories of a seller already registered in the marketplace. Send an array with one object for each category.

The query and management of applied commission rules will be performed through the following endpoints.

- GET - [List Seller Commissions by seller ID](https://developers.vtex.com/docs/api-reference/marketplace-apis/#get-/seller-register/pvt/sellers/-sellerId-/commissions): Retrieve the list of commissions defined for a seller.
- GET- [Get Seller Commissions by Category ID](https://developers.vtex.com/docs/api-reference/marketplace-apis/#get-/seller-register/pvt/sellers/-sellerId-/commissions/-categoryId-): Retrieve the commission list defined for a specific category of a specific seller.
- DELETE - [Remove Seller Commission by Category ID](https://developers.vtex.com/docs/api-reference/marketplace-apis#delete-/seller-register/pvt/sellers/-sellerId-/commissions/-categoryId-): Removes a previously defined commission for a category of a seller.

When completing the steps listed above, the marketplace will have completed the integration of a seller into its store.

## Multilevel Omnichannel Inventory (MOI)

[Multilevel Omnichannel Inventory (MOI)](https://developers.vtex.com/docs/guides/multilevel-omnichannel-inventory) is a VTEX setting that allows franchise accounts or white label sellers' inventory to be sold in marketplaces connected to the main seller account — without integrating each franchise individually with the marketplace.

In a three-level architecture, the marketplace (level 1) sells products fulfilled by franchise accounts or white label sellers (level 3) through a direct seller (level 2). Orders follow the [chain order flow](https://developers.vtex.com/docs/guides/orders-overview#chain-flow).

> ⚠️ MOI is available only for integrations between VTEX marketplaces and VTEX sellers. The feature has been [discontinued for external marketplaces](https://developers.vtex.com/docs/guides/multilevel-omnichannel-inventory-api-integration).

### Configuring MOI via API

When adding or updating a seller, configure MOI through the [Configure Seller Account](https://developers.vtex.com/docs/api-reference/marketplace-apis#post-/seller-register/pvt/sellers) endpoint by setting the `fulfillmentEndpoint` field. See [Setup for VTEX marketplaces](https://developers.vtex.com/docs/guides/multilevel-omnichannel-inventory#setup-for-vtex-marketplaces) for the required format and parameters.

For a complete integration guide, see:

- [Multilevel Omnichannel Inventory](https://developers.vtex.com/docs/guides/multilevel-omnichannel-inventory)
- [Multilevel Omnichannel Inventory API integration](https://developers.vtex.com/docs/guides/multilevel-omnichannel-inventory-api-integration)
- [Integrating with the Multilevel Omnichannel Inventory](https://developers.vtex.com/docs/guides/orders-overview#integrating-with-the-multilevel-omnichannel-inventory) (Orders overview)

## 2. Sending and managing suggestions

When the seller is integrated into a marketplace, it will begin to suggest products from its catalog to the marketplace. The APIs mentioned in this section refer to the [Received SKUs](https://help.vtex.com/en/tutorial/manual-sku-cataloging--tutorials_396) page of VTEX Admin.

### Sending and syncing offers by integration scenario

How products, price, inventory, and catalog updates are sent and synchronized depends on the integration model between seller and marketplace:

| Scenario | Seller actions | Marketplace actions |
| --- | --- | --- |
| **VTEX <> VTEX** | Manage products, prices, and inventory in VTEX Catalog. Indexing automatically sends new SKUs and updates to the marketplace; no manual notification API calls are required. | Map catalog, configure matcher/autoApprove, and match offers in **Received SKUs** (or via API). For post-match catalog content updates, retrieve changes via Suggestions API and update the marketplace catalog. |
| **Seller Portal** | Create and update products via Admin or [Catalog API - Seller Portal](https://developers.vtex.com/docs/api-reference/catalog-api-seller-portal). Indexing automatically sends updates to the marketplace. | Same cataloging and post-match catalog update flow as VTEX <> VTEX. |
| **External Seller** | Send catalog notifications (`Change Notification`), submit new offers (`Send SKU Suggestion`), and notify price/inventory changes (`Notificator` APIs). See [External Seller Integration Guide](https://developers.vtex.com/docs/guides/external-seller-integration-guide). | Map catalog, configure matcher/autoApprove, match offers, and query the seller's `Fulfillment Simulation` endpoint when notified. |
| **External Marketplace** | Manage catalog, price, and inventory in VTEX. Configure an affiliate endpoint so VTEX sends catalog, price, and inventory notifications to the connector. | Build a connector to receive VTEX affiliate notifications, fetch SKU/product details via Catalog API, simulate price/inventory, and publish updates on the external marketplace. See [External Marketplace Integration Guide](https://developers.vtex.com/docs/guides/external-marketplace-integration-guide). |

### Sellers: Sending Suggestions

When an external seller wants to suggest that one of their SKUs be sold on a VTEX marketplace, we say that the seller is sending a suggestion.  
Before sending suggestions, the seller can check if the SKU already exists in the marketplace. If it does not exist, the **Get SKU bindings by SKU ID** call should be made after sending the suggestion to notify the marketplace that the SKU in question is a new suggestion.

- GET - [Get SKU Bindings by SKU ID](https://developers.vtex.com/docs/api-reference/sku-bindings-api#get-/catalog/pvt/skusellers/-skuId-)
- PUT - [Send SKU Suggestion](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#put-/suggestions/-sellerId-/-sellerSkuId-)

> ℹ️ In **VTEX <> VTEX** and **Seller Portal** integrations, sellers do not need to call `Send SKU Suggestion` manually; catalog indexing sends suggestions automatically.

### Marketplace: Deleting Suggestions

If the marketplace wants to remove a submitted suggestion, they should use this call to delete the suggestion of a specific SKU.

- DELETE - [Delete SKU Suggestion](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#delete-/suggestions/-sellerId-/-sellerSkuId-)

## 3. Marketplace: Cataloging offers

When the seller sends a product suggestion to the marketplace with configured price and inventory information, after approval by the marketplace, this suggestion becomes an offer. However, before approving a seller's suggestion, it is important to ensure that the product information sent corresponds to the business strategy of the marketplace. When cataloging offers, consider the quality of information sent by the seller, such as price, product description and image.

Cataloging can be performed [manually](https://help.vtex.com/en/tutorial/manual-sku-cataloging--tutorials_396) or automatically by [VTEX Matcher](https://help.vtex.com/en/tutorial/understanding-vtex-matcher-scoring--tutorials_424) and/or by external matchers. VTEX Matcher is a default tool used by marketplaces to analyze offers submitted by sellers and accelerate their cataloging process. To implement custom matching rules, see [Creating an external matcher](https://developers.vtex.com/docs/guides/creating-an-external-matcher).

### Matching

When matching received suggestions, the marketplace can perform this action either in bulk or individually.

- PUT - [Match Received SKUs individually](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#put-/suggestions/-sellerId-/-sellerskuid-/versions/-version-/matches/-matchid-)
- PUT - [Match Multiple Received SKUs](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#put-/suggestions/matches/action/-actionName-)

### autoApprove

Received SKUs will be approved automatically, regardless of their [Matcher score](https://help.vtex.com/en/tutorial/entendendo-a-pontuacao-do-vtex-matcher--tutorials_424), if the autoApprove feature is activated.

- PUT - [Activate autoApprove in the Marketplace's Account](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions/#put-/suggestions/configuration/autoapproval/toggle): Will be used by the marketplace to activate the autoApprove feature with the default parameters for all received SKU modules, so that all sent SKUs are automatically approved.
- GET - [Get Account's Approval Settings](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#get-/suggestions/configuration): After activating the autoApprove feature, the marketplace can use this endpoint to check the current settings of automatic approval acting in its store.
- PUT - [Save Account's Approval Settings](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#put-/suggestions/configuration): Updates the VTEX Matcher's approval parameters in the [Received SKU page](https://help.vtex.com/en/tutorial/manual-sku-cataloging--tutorials_396).
- GET - [Get autoApprove Status in Account Settings](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#get-/suggestions/configuration/autoapproval/toggle): Checks the autoApprove's status for a specific seller.
- PUT - [Activate autoApprove Settings](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#put-/suggestions/configuration/autoapproval/toggle/seller/-sellerId-): The marketplace will use this to activate the autoApprove with the default parameters for a specific seller identified by sellerId.
- GET - [Get Seller's Approval Settings](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#get-/suggestions/configuration/seller/-sellerId-): Checks the current automatic approval configuration for a specific seller identified by sellerId.
- PUT - [Save Seller's Approval Settings](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#put-/suggestions/configuration/seller/-sellerId-): Updates the matcher's approval parameters for a specific seller identified by `sellerId`.

## 4. Managing Catalog

There are several actions that a marketplace or a seller can perform in catalog management. In the following sections, you will find the main actions and the role of each API group.

### For Marketplaces

The following endpoints are used by the marketplace to inspect suggestions, versions, and matched offers from sellers:

**Suggestions** (inspect pending suggestions and post-match updates)

- GET - [Get all SKU Suggestions](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#get-/suggestions): Retrieves information about all suggestions sent by sellers. Can be filtered by `status` (for example, `accepted`) and `type` (for example, `update`) to identify already matched SKUs that received catalog updates.
- GET - [Get SKU Suggestion by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions/#get-/suggestions/-sellerId-/-sellerSkuId-): Retrieves the matcher status, score, and latest `Content` payload of a specific suggestion.

**Versions** (inspect historical versions of a suggestion)

- GET - [Get all Versions](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions/#get-/suggestions/-sellerId-/-sellerskuid-/versions): Lists the `versionId` values of a suggestion sent by the seller (does not return the full changed content).
- GET - [Get Version by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions/#get-/suggestions/-sellerId-/-sellerskuid-/versions/-version-): Retrieves the full `Content` payload of a specific suggestion version.

**Matched Offers** (view offers already approved in the marketplace)

- GET - [Get Matched Offers List](https://developers.vtex.com/docs/api-reference/marketplace-apis/#get-/offer-manager/pvt/offers): Retrieves the available offers in the marketplace.
- GET - [Get Matched Offer's Data by SKU ID](https://developers.vtex.com/docs/api-reference/marketplace-apis/#get-/offer-manager/pvt/product/-productId-/sku/-skuId-): Retrieves the list of offers available for a specific SKU ID in the marketplace catalog.
- GET - [Get Matched Offer's Data by Product ID](https://developers.vtex.com/docs/api-reference/marketplace-apis/#get-/offer-manager/pvt/product/-productId-): Retrieves a list of all offers available for a specific product ID in the marketplace catalog.

#### Handling catalog updates after an offer is matched

Once a seller's SKU is matched and approved in the marketplace:

- **Price and inventory updates** are synchronized automatically in **VTEX <> VTEX** and **Seller Portal** integrations (and via Notificator + Fulfillment Simulation for **External Sellers**).
- **Catalog content updates** (such as product name, description, images, or specifications) **cannot** be re-approved using the [Match Received SKUs](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#put-/suggestions/-sellerId-/-sellerskuid-/versions/-version-/matches/-matchid-) endpoint. Additionally, when an already matched SKU receives a non-price/inventory update, it is removed from the **Approved** tab in the Received SKUs UI.

To review and apply catalog content updates from sellers after the initial match, the marketplace must:

1. Query [Get all SKU Suggestions](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions#get-/suggestions) filtering by `status=accepted` and `type=update` (or call [Get SKU Suggestion by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions/#get-/suggestions/-sellerId-/-sellerSkuId-) / [Get Version by ID](https://developers.vtex.com/docs/api-reference/marketplace-apis-suggestions/#get-/suggestions/-sellerId-/-sellerskuid-/versions/-version-)).
2. Inspect the `Content` object in the response to identify which catalog fields changed.
3. Update the product or SKU directly in the marketplace catalog via VTEX Admin, spreadsheet, or the [Catalog API](https://developers.vtex.com/docs/api-reference/catalog-api).

### For Sellers

External sellers connected to a VTEX marketplace must use the following endpoints to notify the marketplace whenever there is a price, inventory, or catalog update to their SKUs:

- POST - [Notify Marketplace of Price Update](https://developers.vtex.com/docs/api-reference/marketplace-apis/#post-/notificator/-sellerId-/changenotification/-skuId-/price)
- POST - [Notify Marketplace of Inventory Update](https://developers.vtex.com/docs/api-reference/marketplace-apis/#post-/notificator/-sellerId-/changenotification/-skuId-/inventory)
- POST - [Change Notification](https://developers.vtex.com/docs/api-reference/catalog-api#post-/api/catalog_system/pvt/skuseller/changenotification/-skuId-) (for catalog information updates)

> ℹ️ In **VTEX <> VTEX** and **Seller Portal** integrations, sellers do not need to call these notification endpoints manually—catalog indexing automatically sends updates to the marketplace.

## 5. Sellers: Offer Management

[Offer Management](https://help.vtex.com/en/tutorial/offer-management--7MRb9S78aBdZjFGpbuffpE) (Sent Offers) is the VTEX feature that provides sellers with visibility into the process of sending a product to external channels, such as marketplaces. Offer Management helps sellers monitor synchronization status and identify errors during the sending process, rather than triggering catalog updates directly.

Check our [Offer Management Integration Guide](https://developers.vtex.com/docs/guides/sent-offers-integration-guide-connectors) for more details.
