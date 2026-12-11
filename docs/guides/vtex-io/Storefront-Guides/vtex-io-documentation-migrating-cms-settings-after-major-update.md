---
title: "Migrating CMS settings after a major theme update"
slug: "vtex-io-documentation-migrating-cms-settings-after-major-update"
hidden: false
excerpt: "Learn how to migrate Site Editor content and template settings to a new major version of your Store Theme app."
createdAt: "2020-09-22T20:44:01.218Z"
updatedAt: "2026-12-04T11:58:00.000Z"
---

When you change the peer dependencies of your [Store Theme](https://developers.vtex.com/docs/guides/vtex-io-documentation-store-theme) app, you may need to perform a major update.

Transitioning to a new major version can cause you to lose configured Admin page template settings, because [Site Editor](https://help.vtex.com/docs/tutorials/site-editor-overview) content is saved per template name, theme app (vendor and name), theme major version, and block path.

>⚠️ Changing the theme app name, renaming a template, or changing a block's ID or position in the tree also prevents saved content from appearing in the Site Editor and on the store. The content isn't deleted and reappears if you restore the original name, ID, or position. If you change the theme app name, you can move the content by running the `updateThemeIds` mutation described in the [Instructions](#instructions) section with the old and new app names.

Follow the steps in this guide to migrate your template settings and preserve your Site Editor content.

>❗ Follow these instructions even when downgrading to a previous major theme version, such as from 5.x to 4.x.

## Before you begin

Make sure you meet the following prerequisites:

- Install the [VTEX IO CLI](https://developers.vtex.com/docs/guides/vtex-io-documentation-vtex-io-cli-install).
- Install the GraphQL IDE app in your workspace by running:

  ```bash
  vtex install vtex.admin-graphql-ide@3.x
  ```

## Instructions

1. Open the terminal and log in to your account.
2. Switch to the [**production workspace**](https://developers.vtex.com/docs/guides/vtex-io-documentation-creating-a-production-workspace) with your latest changes, and [publish](https://developers.vtex.com/docs/guides/vtex-io-documentation-making-your-new-app-version-publicly-available#step-2---publishing-the-new-app-version) a new major version of your Store Theme app.
3. Install the newly published Store Theme version in your **production workspace** by running the following command:

   ```sh
   vtex install {appVendor}.{appName}@{appVersion}
   ```

4. Open the VTEX Admin for your production workspace and go to **GraphQL Admin IDE** by running:

   ```sh
   vtex browse admin/graphql-ide
   ```

5. Select `vtex.pages-graphql@2.x` from the **Choose an app** dropdown list.
6. Copy the following code and paste it into the GraphQL IDE.

   ```gql
    mutation{
      updateThemeIds(from:"{appVendor}.{appName}@{oldMajor}.x", to:"{appVendor}.{appName}@{newMajor}.x")
   }
   ```

   >❗ Replace only the values in curly brackets with those that apply to your scenario. Keep the `x` without replacing it with the minor and patch versions. Otherwise, the mutation does not work.

7. Run the code by clicking `Execute Query` (▶).

   The expected response body is:

   ```json
   {
     "data": {
       "updateThemeIds": true
     }
   }
   ```

8. Go to the **Storefront** module in the VTEX Admin and validate the content in its features, such as **Site Editor**, **Pages**, and **Redirects**.
9. [Promote your workspace to master](https://developers.vtex.com/docs/guides/vtex-io-documentation-promoting-a-workspace-to-master/) after validating your data in the **Storefront** module.
