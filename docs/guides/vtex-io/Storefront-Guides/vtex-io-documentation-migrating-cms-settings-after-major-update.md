---
title: "Migrating CMS settings after a major theme update"
slug: "vtex-io-documentation-migrating-cms-settings-after-major-update"
hidden: false
excerpt: "Learn how to migrate Site Editor content and template settings to a new major version of your Store Theme app."
createdAt: "2020-09-22T20:44:01.218Z"
updatedAt: "2026-12-04T11:58:00.000Z"
---

When making changes to the peer dependencies of your [Store Theme](https://developers.vtex.com/docs/guides/vtex-io-documentation-store-theme) app, you may need to perform a major update. However, transitioning to a new major version of the Store Theme may lead to undesired consequences, such as losing the configured Admin page template settings.

To handle this situation, follow the steps below to migrate template settings.

>❗These instructions must be followed even when downgrading to a previous major theme version, such as from 5.x to 4.x.

Site Editor content is saved per template name, theme app (vendor and name), theme major version, and block path. To migrate content after a major version change, follow the `updateThemeIds` steps on this page.

>⚠️ Changing the theme app name, renaming a template, or changing a block's ID or position in the tree also prevents the saved content from appearing in the Site Editor and on the store. The content is not deleted. It appears again if you restore the original name, ID, or position. If you changed the theme app name, you can also move the content by running the `updateThemeIds` mutation described in the [Instructions](#instructions) section, using the old and new app names.

## Before you begin

Make sure you have the following tools installed on your machine. They facilitate interactions with the VTEX platform and enhance your development experience:

1. Install the [VTEX IO CLI](https://developers.vtex.com/docs/guides/vtex-io-documentation-vtex-io-cli-install).
2. Install GraphQL IDE by running the following command:

   ```bash
   vtex install vtex.admin-graphql-ide@3.x
   ```

## Instructions

1. Open the terminal and log in to your account.
2. Switch to the [**production workspace**](https://developers.vtex.com/docs/guides/vtex-io-documentation-creating-a-production-workspace) with your latest changes, and [publish](https://developers.vtex.com/docs/guides/vtex-io-documentation-making-your-new-app-version-publicly-available#step-2---publishing-the-new-app-version) a new major version of your Store Theme app.
3. In the **production workspace**, install the Store Theme version published in the previous steps by running the following command:

   ```sh
   vtex install {appVendor}.{appName}@{appVersion}
   ```

4. Open the VTEX Admin of the production workspace used in the previous steps and go to **GraphQL Admin IDE**:

   ```sh
   vtex browse admin/graphql-ide
   ```

5. From the **Choose an app** dropdown list, select `vtex.pages-graphql@2.x`.
6. Copy the following code and paste it into the GraphQL IDE.

   ```gql
    mutation{
      updateThemeIds(from:"{appVendor}.{appName}@{oldMajor}.x", to:"{appVendor}.{appName}@{newMajor}.x")
   }
   ```

   >❗ Replace only the values in curly brackets with those that apply to your scenario. Keep the `x` without replacing it with the minor and patch versions. If you do that, the mutation won't work.

7. Run the code by clicking `Execute Query` (▶).

   The expected response body is:

   ```json
   {
     "data": {
       "updateThemeIds": true
     }
   }
   ```

8. In the VTEX Admin, go to the **Storefront** module and validate the content in its features, such as **Site Editor**, **Pages**, and **Redirects**.

9. Once you have validated your data in the **Storefront** module, [promote your workspace to master](https://developers.vtex.com/docs/guides/vtex-io-documentation-promoting-a-workspace-to-master/).
