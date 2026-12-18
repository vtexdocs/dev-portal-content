---
title: "Managing content reuse with references"
hidden: false
slug: "cms-content-referencing"
createdAt: "2026-12-03T12:00:00.000Z"
updatedAt: "2026-12-03T12:00:00.000Z"
excerpt: "Learn how to reuse an entry's content in other entries by declaring a reference field in a content type schema and adding references in the CMS Admin."
---

A reference lets you reuse the content of one entry in other entries, without copying it. For example, you can write a legal disclaimer once and reference it from every product page.

Use references when the same content appears in several places and you want to keep it consistent. With references:

- You manage shared content in one place. To update it, edit the referenced entry and merge the change to `main`.
- Every page that references the entry shows its latest approved version. You don't need to edit or republish each page.
- Your storefront receives the referenced content in the same response as the entry that references it.

```mermaid
flowchart LR
  A["Edit the referenced entry"] --> B["Merge to `main`"]
  B --> C["Product page 1 shows the new content"]
  B --> D["Product page 2 shows the new content"]
  B --> E["Product page 3 shows the new content"]
```

In this article, learn how to:

- Declare a reference field in a content type schema.
- Add a reference to an entry.
- Preview, find, and delete referenced entries.
- Understand how references behave on branches and across languages.

## Before you begin

Make sure that:

- You completed the [Setting up your CMS environment](https://developers.vtex.com/docs/guides/setting-up-your-cms-environment) guide. This means you have the VTEX CLI and the Content plugin (`@vtex/cli-plugin-content`) installed, you're logged in to your account, and your project has the `cms/` folder structure.
- Your [user role](https://help.vtex.com/docs/tutorials/roles-and-permissions) allows you to create branches and edit content. To merge, you also need merge permission.
- The entry you want to reference is merged to `main`. References always resolve to the latest version of the target on `main`, and you can't pin a specific version.

## How references work

When you add a reference, the entry doesn't store a copy of the other entry's content. It stores a pointer, which is a link to the entry you referenced (the target).

When your storefront requests the entry through REST or GraphQL, the API replaces the pointer with the target's latest approved content. Because the content is added at request time, any change you approve and merge to `main` shows up on every page that references the target.

The following diagram shows what happens when your storefront requests a page that contains a reference:

```mermaid
sequenceDiagram
  participant S as Storefront
  participant A as API (REST or GraphQL)
  participant E as Product page entry
  participant T as Legal block (target)

  S->>A: Request the product page
  A->>E: Read the entry
  E-->>A: Content with a pointer to the legal block
  A->>T: Get the latest approved content
  T-->>A: Legal block content
  A-->>S: Product page with the legal block content in place of the pointer

  Note over T: After you approve and merge a change to `main`, the next request returns the new content
```

| Stage | Description |
| :---- | :---- |
| Authoring | The editor stores the pointer, which includes the account, store, content type, and entry ID. |
| Reading | The API resolves the pointer and returns the target's content, with its identity under `$reference`. |
| Updating | You change the target and merge to `main`. Every referencing page shows the change without being republished. |

### Referencing content across accounts

When referencing content across accounts, the store using the content must define the referenced content type with the same ID as the source store.

## Reference field properties

A reference field is a field in a content type schema that uses the `$reference` keyword. These properties exist only in your schema files. What you define here controls what content operators see in the Admin: which content types appear when they search for an entry to reference, and the name of the option they select.

```jsonc
"disclaimer": {
  "title": "Legal disclaimer",
  "$reference": { "contentTypes": ["legal-block", "brand-statement"] }
}
```

| Property | Required | Description |
| :---- | :---- | :---- |
| `$reference` | Yes | Marks the field as a reference. `$reference` is a reserved keyword, so you can't use it as a property name for anything else. The schema upload rejects it, because the key is reserved for the target identity in resolved content. |
| `contentTypes` | No | Lists the content types the field accepts. Content operators can only search for and select entries of these types. If you omit it, any object-root entry in the same store is a valid target. |
| `title` | No | The name editors see. When the field is an item in a list, such as `sections`, it names the "add reference" option in the section picker. |

## Instructions

### Step 1 - Add a reference field to a content type

Content types are defined as files in your store's code. If you haven't defined content types yet, see [Defining content types](https://developers.vtex.com/docs/guides/defining-content-types).

1. Open your store's project in a code editor.
2. Open the content type file where you want to add the reference. Content type files are in the `cms/` folder of your project and follow the `cms_content_type__{contentTypeId}.jsonc` pattern. For example, in a FastStore project, the product page content type is in `cms/faststore/pages/cms_content_type__productPage.jsonc`.
3. Inside `properties`, add the reference field. The following example declares a root-level `disclaimer` field that accepts two content types:

    ```jsonc
    {
    "title": "Product page",
    "type": "object",
    "$singleton": false,
    "identifierKeys": ["slug"],
    // `disclaimer` isn't listed here, so the reference is optional
    "required": ["slug"],
    "properties": {
        "slug": { "title": "Slug", "type": "string" },
        "disclaimer": {
        "title": "Legal disclaimer",
        "$reference": { "contentTypes": ["legal-block", "brand-statement"] }
        }
    }
    }
    ```

4. Make sure the content types you list in `contentTypes` exist in your schema. The upload fails if they don't. For a content type from another account, use the same content type ID as the source store.
5. Save the file.

> ⚠️ If you add a reference field to an existing content type, keep it optional by leaving it out of the `required` array, as in the example above. A required field would invalidate existing entries that don't have a reference yet, because the system always resolves the latest version of the target and can't pin a version.

### Step 2 - Upload the schema

After saving your changes, sync the schema so the CMS Admin can offer the reference field.

1. Open a terminal in the root of your store's project.
2. Run the following command:

    ```bash
    vtex content upload-schema
    ```

3. When the CLI prompts you, select the store ID and enter the new schema version. Adding an optional field is a backward-compatible change, so increase the minor version, for example, from `1.5.0` to `1.6.0`.

   > ⚠️ A stable version replaces your current production schema. To test the reference first, publish a pre-release version, such as `1.6.0-beta.0`, and use it in a [development branch](https://developers.vtex.com/docs/guides/working-with-development-branches). For more details, see [Schema versioning](https://developers.vtex.com/docs/guides/schema-versioning).

4. Confirm the upload and check that the CLI finishes without validation errors. If the upload fails with an error about `$reference`, a property in your schema is named `$reference`. Rename it, because the key is reserved. For more details, see [Reference field properties](#reference-field-properties).

> ℹ️ For the full sync flow, see [Local setup and development](https://developers.vtex.com/docs/guides/local-setup-and-development#step-2---syncing-the-schema).

### Step 3 - Add a reference to an entry

1. In the VTEX Admin, go to **Storefront > Content > All Content**.
2. Create a branch, or open an existing one. For more details, see [Versions and branches](https://help.vtex.com/en/docs/tutorials/managing-versions-and-branches).
3. Open the entry where you want to add the reference, for example, a product page.
4. Do one of the following, depending on how the field is declared:
   - **Root-level field:** Find the field, for example, **Legal disclaimer**, and click it to search for an entry.
   - **Item in a list of sections:** In the entry's sections, open the section picker, and choose the reference option. The option uses the `title` set in the schema.
5. Search for the entry you want to reference. The search shows only entries of the content types the field accepts.
6. Select the entry and confirm.

If you can't select an entry, the Admin shows the reason before you confirm:

- **The entry doesn't appear in the search results.** Its content type isn't in the field's `contentTypes` list. Ask a developer to add the content type to `contentTypes` and upload the schema again, or select an entry of an accepted type.
- **The reference would create a cycle**, for example, when entry A references entry B, and B references A.
- **The reference would exceed the maximum depth.** A reference chain can be five levels deep at most, where each level is an entry that references another entry. The system also blocks a change that would create a deeper chain when you save it.

> ℹ️ The commit is rejected with a validation error if the reference creates a cycle, exceeds five levels, or points to a deleted entry. Remove the reference that causes the problem, then save again.

The Admin writes the pointer for you, and you don't need to edit it in code. Behind the scenes, the pointer is saved in the entry's content, and it looks like this:

```json
"disclaimer": {
  "$fnType": "reference",
  "target": {
    "account": "cmsdev",
    "storeId": "mystore",
    "contentTypeId": "legal-block",
    "entryId": "disc-123"
  }
}
```

### Step 4 - Preview a referenced entry

After you select an entry, the Admin shows the referenced content inside the entry you're editing, so you can preview it without leaving the page. The preview is read-only. To change the content, edit the referenced entry directly.

### Step 5 - Edit and delete referenced entries

When you open an entry that other entries reference, the Admin lists the entries that reference it. Check this list before you change or delete the entry, so you know where the change will appear.

![Opening the Referenced by panel for a legal block to identify entries that reference it](https://cdn.jsdelivr.net/gh/vtexdocs/dev-portal-content@main/docs/guides/CMS/cms-content-referencing-referenced-by.gif)

When you delete an entry that other entries reference, the system displays a warning and lists those entries. You can still delete the entry. After deletion, the references show no content, and the rest of the page still loads. To fix this, restore the deleted entry, or replace the reference with a new one.

## Working with references on branches

Preview and branch reads resolve a reference differently depending on the branch. The live storefront always shows the version on ``main``.

| Situation on the branch | Reference shows |
| :---- | :---- |
| You changed the referenced entry on the branch | The branch version |
| You didn't change the referenced entry | The `main` version |
| You deleted the referenced entry on the branch | No content |

If a reference on a branch shows old content, it's because the target wasn't changed on the branch, so the `main` version is used. This is expected. Change the target on the branch if you need a different version.

## Languages

A referenced entry appears in the language of the page that displays it. Each entry applies its own language fallback rules: the referenced entry's fallback applies to its content, and the referencing entry keeps its own rules. Before you reference an entry, confirm that it's translated into the languages your pages use. For more details, see [Understanding locale fallback rules](https://help.vtex.com/en/docs/tutorials/understanding-locale-fallback-rules).

## Use case: add a legal disclaimer to product pages

This example reuses one legal block across all product pages in a store. It involves a developer, who prepares the schema, and a content operator, who creates and links the content.

1. Create a `legal-block` content type with a `text` field. For more details, see [Defining content types](https://developers.vtex.com/docs/guides/defining-content-types).
2. In the `productPage` content type, add an optional `disclaimer` reference field that accepts `legal-block`, as described in [Step 1](#step-1---add-a-reference-field-to-a-content-type).
3. Upload the schema, as described in [Step 2](#step-2---upload-the-schema).
4. In the VTEX Admin, go to **Storefront > Content > All Content**, and create a branch.
5. In the branch, create an entry of type `legal-block` with the disclaimer text.
6. Review the branch and merge it to `main`.
7. Create another branch. For each product page, open the entry, select the **Legal disclaimer** field, and choose the legal block.
8. Review the branch and merge it to `main`.

When a shopper opens a product page, the response includes the legal block's text, with its identity under `$reference`:

```json
"disclaimer": {
  "$reference": {
    "account": "cmsdev",
    "storeId": "mystore",
    "contentTypeId": "legal-block",
    "entryId": "disc-123"
  },
  "text": "Prices and availability are subject to change without notice."
}
```

Later, if the disclaimer changes, a content operator edits the legal block in a branch and merges it to `main`. The product pages show the new text without any changes to the pages themselves.
