---
title: "Managing landing pages in cross-border stores"
slug: "vtex-io-documentation-managing-landing-pages-in-cross-border-stores"
hidden: false
createdAt: "2020-10-05T13:01:54.912Z"
updatedAt: "2026-12-04T17:00:00.000Z"
category: "Storefront Development"
excerpt: "Learn how to link landing pages to and unlink them from bindings in cross-border stores."
seeAlso:
  - "/docs/guides/vtex-io-documentation-indicating-alternate-pages-in-cross-border-stores"
  - "/docs/guides/vtex-io-documentation-creating-a-new-custom-page"
  - "/docs/guides/vtex-io-cross-border-stores"
---

To meet your store's specific needs, you may want to [create custom landing pages](https://developers.vtex.com/docs/guides/vtex-io-documentation-creating-a-new-custom-page). In a cross-border context, you may also want them to be distinct depending on the locations in which your shop operates.

In this case, after creating a custom page, you must link its path to the desired _binding_ as presented in the [Linking a landing page to a binding](#linking-a-landing-page-to-a-binding) section.

Finally, you may want to remove your landing page from the _default binding_. Check the [Unlinking a landing page from a binding](#unlinking-a-landing-page-from-a-binding) section.

## Before you begin

Before proceeding with these instructions:

- Create your custom landing pages as presented in the [Creating a new custom page](https://developers.vtex.com/docs/guides/vtex-io-documentation-creating-a-new-custom-page) guide.
- [Check your account's binding ids](https://developers.vtex.com/docs/guides/checking-your-stores-binding-id) and keep the returned data with you.

It's also worth noting that this technique only works if the custom pages were created via the CMS rather than the Store Theme.

## Instructions

### Linking a landing page to a binding

After you create a new page, its route becomes available only in the store associated with your account's default binding. The following shows how to associate your page with the desired binding.

1. Open the terminal and install the `vtex.admin-graphql-ide@3.x` app:

   ```sh
   vtex install vtex.admin-graphql-ide@3.x
   ```

2. Open the Admin and go to the GraphQL IDE section.
3. From the GraphQL IDE dropdown list, choose the `vtex.rewriter` app.
4. Run the following query to get the internal data related to your custom page's path.

   - _Replace the values between the curly brackets according to your scenario._

   ```graphql
   {
     internal {
       get(path: "/{URL}") {
         from
         declarer
         type
         id
         query
         binding
         endDate
         imagePath
         imageTitle
         resolveAs
         origin
         disableSitemapEntry
       }
     }
   }
   ```

   > ℹ️ Without the `locator` argument, the query searches for the route only in the store's default binding. If the query returns `null` for a page that exists, pass the `locator` argument with the page path and the binding `id` where the page was created, as in the following example. As an alternative, find the route with `listInternals`, which returns each route with its `binding`. For more information, see [`QueryInternal`](https://developers.vtex.com/docs/guides/rewriter#queryinternal) and [`RouteLocator`](https://developers.vtex.com/docs/guides/rewriter#routelocator) in the Rewriter reference.

   ```graphql
   get(path: "/{URL}", locator: { from: "/{URL}", binding: "{bindingId}" })
   ```

5. Copy and save the returned data.
6. Erase the previous query and enter the following mutation in the main text box.

   ```graphql
   mutation saveInternal($args: InternalInput!) {
     internal {
       save(route: $args) {
         id
       }
     }
   }
   ```

7. Click _Query Variables_ at the bottom of the page and complete the _Query Variables_ section as follows:

   ```json
   {
     "args": {
       "from": "/US/about-us",
       "declarer": "vtex.store@2.x",
       "type": "userRoute",
       "id": "vtex.store@2.x:store.custom::{URL}",
       "query": null,
       "binding": "7cf37a3b-efc0-4e47-8201-d8b58kd4d3fd",
       "endDate": null,
       "imagePath": null,
       "imageTitle": null,
       "resolveAs": null,
       "origin": "vtex.pages-graphql@2.99.1",
       "disableSitemapEntry": null
     }
   }
   ```

   - Replace the `args` values with the information obtained in Step 4.
   - Update the `binding` value with the binding `id` of the store where you want to have your new custom landing page live.

Your landing page will now be accessible in both the default and the desired bindings.

> ℹ️ If you want to link the same landing page to other stores, repeat this process considering their respective binding `id`s.

If you don't want to have this landing page in the _default_ binding, see the section on [Unlinking a landing page from a binding](#unlinking-a-landing-page-from-a-binding).

### Linking a landing page to several bindings at once

To link a landing page to several bindings in a single call, use the `internal.saveMany` mutation instead of `internal.save`. `saveMany` returns a Boolean, so you don't need to specify fields in the mutation.

1. Open the Admin and go to the GraphQL IDE section.
2. Select the `vtex.rewriter` app from the GraphQL IDE dropdown list.
3. Enter the following mutation in the main text box:

   ```graphql
   mutation saveManyInternal($routes: [InternalInput!]!) {
     internal {
       saveMany(routes: $routes)
     }
   }
   ```

4. Click _Query Variables_ at the bottom of the page and add one element to the `routes` array for each binding. Each element uses the same fields as the `args` object in the [previous procedure](#linking-a-landing-page-to-a-binding). Set `binding` in every element. If you omit it, the route is saved in the store's default binding. For example:

   ```json
   {
     "routes": [
       {
         "from": "/US/about-us",
         "declarer": "vtex.store@2.x",
         "type": "userRoute",
         "id": "vtex.store@2.x:store.custom::{URL}",
         "query": null,
         "binding": "7cf37a3b-efc0-4e47-8201-d8b58kd4d3fd",
         "endDate": null,
         "imagePath": null,
         "imageTitle": null,
         "resolveAs": null,
         "origin": "vtex.pages-graphql@2.99.1",
         "disableSitemapEntry": null
       },
       {
         "from": "/BR/about-us",
         "declarer": "vtex.store@2.x",
         "type": "userRoute",
         "id": "vtex.store@2.x:store.custom::{URL}",
         "query": null,
         "binding": "ab12cd34-ef56-7890-ab12-cd34ef567890",
         "endDate": null,
         "imagePath": null,
         "imageTitle": null,
         "resolveAs": null,
         "origin": "vtex.pages-graphql@2.99.1",
         "disableSitemapEntry": null
       }
     ]
   }
   ```

5. Run the mutation.

### Listing internal routes

Use the `internal.listInternals` query to list the internal routes of all bindings. Each route includes its `binding`.

1. Open the Admin and go to the GraphQL IDE section.
2. Select the `vtex.rewriter` app from the GraphQL IDE dropdown list.
3. Enter the following query in the main text box. You can add other fields of the [`Internal`](https://developers.vtex.com/docs/guides/rewriter#internal) type to the selection set.

   ```graphql
   query listInternals($limit: Int, $next: String) {
     internal {
       listInternals(limit: $limit, next: $next) {
         routes {
           from
           binding
         }
         next
       }
     }
   }
   ```

4. Click _Query Variables_ at the bottom of the page and set `limit` to define the page size. Leave `next` empty in the first call.
5. Run the query.
6. Repeat the query using the `next` string returned in the previous response. When `next` returns `null`, there are no more routes to list.

For more information, see [`MutateInternal`](https://developers.vtex.com/docs/guides/rewriter#mutateinternal) and [`QueryInternal`](https://developers.vtex.com/docs/guides/rewriter#queryinternal) in the Rewriter reference.

### Unlinking a landing page from a binding

1. Open the Admin and go to the GraphQL IDE section.
2. From the GraphQL IDE dropdown list, choose the `vtex.rewriter` app.
3. Enter the following mutation in the main text box.

   - _Replace the values between the curly brackets according to your scenario._

   ```graphql
   mutation deleteInternal($args: RouteLocator) {
     internal {
       delete(path: "/{URL}", locator: $args) {
         from
       }
     }
   }
   ```

4. Click _Query Variables_ at the bottom of the page and complete the _Query Variables_ section as follows.

   - _Replace the values between the curly brackets according to your scenario._

   ```json
   {
     "args": {
       "from": "/{URL}",
       "binding": "{bindingId}"
     }
   }
   ```

Once you run this mutation, you'll remove the page related to the specified `{URL}` from the `{bindingId}` provided.
