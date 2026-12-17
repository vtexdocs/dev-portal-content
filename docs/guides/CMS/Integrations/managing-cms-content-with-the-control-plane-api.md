---
title: "Managing CMS content with the Control Plane API"
slug: "managing-cms-content-with-the-control-plane-api"
hidden: false
excerpt: "Learn how to create, review, and publish VTEX CMS content through branches, commits, and merges with the Control Plane API."
createdAt: "2026-12-17T12:00:00.000Z"
updatedAt: "2026-12-17T12:00:00.000Z"
---

Use the Control Plane API to manage [VTEX CMS](https://developers.vtex.com/docs/guides/getting-started-with-cms) content programmatically. With this API, you can organize content changes in branches, save entry versions as commits, review changes, and publish content by merging branches into `main`.

This guide covers the main content management flows. For all operations and fields, see the [Control Plane API reference](https://developers.vtex.com/docs/api-reference/control-plane-api).

## How content management works

The CMS content architecture has three main surfaces:

- **Schema Registry:** Stores the JSON Schema that defines the store's Content Types. See [Understanding CMS architecture and schema declarations](https://developers.vtex.com/docs/guides/understanding-cms-architecture-and-schema-declarations).
- **Control Plane:** Writes and manages content through stores, branches, entries, commits, and merges.
- **Data Plane:** Serves published content through the [GraphQL API for reading CMS content](https://developers.vtex.com/docs/guides/using-graphql-api-for-querying-cms-content).

The main Control Plane concepts are:

| Concept | Description |
| :---- | :---- |
| **Store** | A CMS content space in a VTEX account. Its ID is the `{storeId}` used in API paths. |
| **Entry** | A piece of content that follows one Content Type. |
| **Branch** | An isolated set of entry changes. |
| **Commit** | A saved entry version on a branch. |
| **`main` branch** | The store's primary published branch. A commit made directly to `main` publishes the content as soon as the API accepts it. |
| **Published branch** | A branch whose content the Data Plane can return when a query passes its branch ID. A store can publish up to two branches besides `main`. |
| **Merge** | The operation that publishes all changes from a branch to `main`. |

## Before you begin

You need:

- [VTEX CLI](https://developers.vtex.com/docs/guides/vtex-io-documentation-vtex-io-cli-installation-and-command-reference) installed.
- Access to the VTEX account that owns the CMS store.
- A store schema published to the Schema Registry. See [Understanding CMS architecture and schema declarations](https://developers.vtex.com/docs/guides/understanding-cms-architecture-and-schema-declarations).
- The [License Manager resources](#required-permissions) required by the write operations you intend to run.

## Set up your environment

### Authenticate

All Control Plane requests require a bearer user token. Log in to the target account and get a token. Replace `{an}` with the VTEX account name:

```bash
vtex login {an}
vtex local token
```

Send the token in the `Authorization` header:

```http
Authorization: Bearer {token}
```

The account associated with the token must match `{an}` in the request path. Otherwise, the request returns 401 Unauthorized.

### Required permissions

Write operations may require a [License Manager resource](https://help.vtex.com/en/tutorial/license-manager-resources--3q6ztrC8YynQf6rdc6euk3). A request without the required resource returns `403 Forbidden`.

| Operation | Required resource |
| :--- | :--- |
| Create a branch | `CreateBranch` |
| Update a branch | `MergeBranch` |
| Delete a branch | `DeleteBranch` |
| Commit to `main` | `SaveToMainBranch` |
| Mark an entry for deletion on merge | `RemoveFromMainBranch` |
| Delete, rename, or duplicate an entry | `DeleteEntry` |
| Merge a branch | `MergeBranch` |
| Cherry-pick entries | `MergeBranch` |
| Update store settings | `CreateStore` |

Commits to branches other than `main` and read operations require a valid token but no extra resource.

### Set the base URL and variables

All requests in this guide use:

```text
https://api.vtexcommercestable.com.br/api/content-platform/manage
```

Replace:

- `{an}` with the VTEX account name.  
- `{storeId}` with the CMS store identifier.  
- `{branchId}`, `{entryId}`, `{commitId}`, and `{versionId}` with IDs returned by the API.

The following examples use shell variables:

```bash
export TOKEN="$(vtex local token)"
export BASE="https://api.vtexcommercestable.com.br/api/content-platform/manage"
export ACCOUNT="apiexamples"
export STORE_ID="faststore"
```

## List stores

List the CMS stores in the account:

```sh
curl -s "$BASE/$ACCOUNT/stores"
  -H "Authorization: Bearer $TOKEN"
```

Use the `id` value of the target store as `{storeId}`.

### Paginate list results

List operations accept the optional `page` and `pageSize` query parameters. `page` starts at 1, and `pageSize` accepts values from 1 to 100, and the default page size depends on the operation. For example, branch lists default to 100, while store lists default to 10\. The following example lists stores with 20 items per page:

```sh
curl -s "$BASE/$ACCOUNT/stores?page=1&pageSize=20"
  -H "Authorization: Bearer $TOKEN"
```

## Create and publish content

You can create a branch, commit entries to it, review and validate the changes, and merge the branch into `main` to publish the content. An entry is a piece of content that follows a Content Type, such as a landing page.

> ⚠️ Repeating a request can create duplicate changes. Make sure to send each write request once, and check the current state before you repeat a request.

### Step 1 - Create a branch

Create a branch to isolate the content changes:

```sh
curl -s -X POST "$BASE/$ACCOUNT/$STORE_ID/branches"
  -H "Authorization: Bearer $TOKEN"
  -H "Content-Type: application/json"
  -d '{
    "name": "summer-campaign",
    "description": "Summer landing page updates"
  }'
```

Save the response's `id` as `{branchId}`. The request must include a branch name and description of up to 255 characters each.

A store can have up to 20 active branches. Creating another branch after reaching the limit returns `BRANCH_LIMIT_EXCEEDED`.

### Step 2 - Commit an entry

A commit saves a version of an entry on a branch. Each commit creates a new entry or updates an existing one and includes a message describing the change and the entry's content in the `data` object, which must follow the entry's Content Type.

Create an entry by committing it to the branch:

```sh
curl -s -X POST "$BASE/$ACCOUNT/$STORE_ID/branches/{branchId}/commits"
  -H "Authorization: Bearer $TOKEN"
  -H "Content-Type: application/json"
  -d '{
    "message": "Add summer landing page",
    "contentTypeId": "landingPage",
    "entryName": "Summer landing page",
    "data": {
      "slug": "/summer",
      "seo": {
        "title": "Summer sale"
      }
    }
  }'
```

The response contains the new `entryId`. To update the entry, send another commit with that ID:

```sh
curl -s -X POST "$BASE/$ACCOUNT/$STORE_ID/branches/{branchId}/commits"
  -H "Authorization: Bearer $TOKEN"
  -H "Content-Type: application/json"
  -d '{
    "message": "Update summer SEO title",
    "contentTypeId": "landingPage",
    "entryId": "{entryId}",
    "data": {
      "slug": "/summer",
      "seo": {
        "title": "Save during the summer sale"
      }
    }
  }'
```

The `data` object replaces the previous entry data on that branch. It must follow the Content Type in the store schema. The API checks commits to `main` and other published branches against that schema. For other branches, validate the branch ([Step 4](#step-4---validate-the-branch)) before merging.

### Step 3 - Review the branch

List the branch's entries:

```sh
curl -s "$BASE/$ACCOUNT/$STORE_ID/branches/{branchId}/entries"
  -H "Authorization: Bearer $TOKEN"
```

To read an entry's current content:

1. List its versions and select the version whose `branchId` matches the branch:

    ```sh
    curl -s "$BASE/$ACCOUNT/$STORE_ID/{contentTypeId}/entries/{entryId}/versions"
      -H "Authorization: Bearer $TOKEN"
    ```

2. Get the selected version:

    ```sh
    curl -s "$BASE/$ACCOUNT/$STORE_ID/{contentTypeId}/entries/{entryId}/versions/{versionId}"
      -H "Authorization: Bearer $TOKEN"
    ```

The response's `data` field contains the entry content.

### Step 4 - Validate the branch

Check every changed entry against the store schema:

```sh
curl -s "$BASE/$ACCOUNT/$STORE_ID/branches/{branchId}/validate"
  -H "Authorization: Bearer $TOKEN"
```

If `hasValidationErrors` is `true`, use `invalidEntries` to identify and correct the entries before merging.

### Step 5 - Merge into main

Publish all branch changes:

```sh
curl -s -X POST "$BASE/$ACCOUNT/$STORE_ID/merges"
  -H "Authorization: Bearer $TOKEN"
  -H "Content-Type: application/json"
  -d '{
    "sourceBranch": "{branchId}",
    "targetBranch": "main"
  }'
```

The target must be `main`. A merge can include up to 5,000 entries.

To schedule the merge, include a future ISO 8601 date and time:

```sh
curl -s -X POST "$BASE/$ACCOUNT/$STORE_ID/merges"
  -H "Authorization: Bearer $TOKEN"
  -H "Content-Type: application/json"
  -d '{
    "sourceBranch": "{branchId}",
    "targetBranch": "main",
    "mergedAt": "2026-12-15T18:00:00Z"
  }'
```

To reschedule, send the merge request again with the new `mergedAt`. To cancel a scheduled merge, update the branch without `mergedAt`.

## Restore a previous version

Restoring creates a new commit from an older entry version:

1. List the entry history:

    ```sh
    curl -s "$BASE/$ACCOUNT/$STORE_ID/{contentTypeId}/entries/{entryId}/history"
      -H "Authorization: Bearer $TOKEN"
    ```

2. Get the `data` from the version you want to restore:

    ```sh
    curl -s "$BASE/$ACCOUNT/$STORE_ID/{contentTypeId}/entries/{entryId}/versions/{versionId}"
      -H "Authorization: Bearer $TOKEN"
    ```

3. Commit that data to the target branch with `commitType` set to `restored`:

    ```sh
    curl -s -X POST "$BASE/$ACCOUNT/$STORE_ID/branches/{branchId}/commits"
      -H "Authorization: Bearer $TOKEN"
      -H "Content-Type: application/json"
      -d '{
        "message": "Restore previous hero",
        "contentTypeId": "landingPage",
        "entryId": "{entryId}",
        "data": {
          "slug": "/summer",
          "seo": {
            "title": "Summer sale"
          }
        },
        "commitType": "restored"
      }'
    ```

    `restored` is the supported `commitType` value for integrations.

## Undo entry changes

You can discard the changes that one entry has on a branch. The entry goes back to the version it inherits from `main`. You can also use this operation to cancel an entry's [deletion on merge](#delete-on-merge).

> ⚠️ Undoing entry changes permanently discards them from the branch. Confirm that you no longer need the changes before you run this operation.

Discard an entry's changes on a branch and restore the version inherited from `main`:

```sh
curl -s -X DELETE "$BASE/$ACCOUNT/$STORE_ID/branches/{branchId}/entries/{entryId}/undo"
  -H "Authorization: Bearer $TOKEN"
```

The operation returns `204 No Content`.

## Delete a branch

Delete a branch you no longer need:

```sh
curl -s -X DELETE "$BASE/$ACCOUNT/$STORE_ID/branches/{branchId}"
  -H "Authorization: Bearer $TOKEN"
  -H "Content-Type: application/json"
  -d '{}'
```

You must send a JSON body even when it has no fields. An empty object (`{}`) is enough. You can't delete the `main` branch.

## Delete an entry

Choose the deletion flow based on when and where you want to remove the entry:

| Flow | Effect | Required resource |
| :---- | :---- | :---- |
| [Delete on merge](#delete-on-merge) | Marks the entry on a branch. Merging the branch deletes the entry from `main`. | `RemoveFromMainBranch` |
| [Delete across all branches](#delete-across-all-branches) | Deletes the entry from every branch, including `main`, without branch review. | `DeleteEntry` |

### Delete on merge

Mark the entry so that merging the branch deletes it from `main`:

```sh
curl -s -X POST "$BASE/$ACCOUNT/$STORE_ID/branches/{branchId}/entries/{entryId}/delete-on-merge"
  -H "Authorization: Bearer $TOKEN"
  -H "Content-Type: application/json"
  -d '{}'
```

You may include a `message` in the body. You must send a JSON body; use `{}` when you don't need a message. You can't run this operation on `main`.

To cancel the deletion before merging, run the \[undo operation\](\#undo-entry-changes) for the entry on that branch.

### Delete across all branches

Delete the entry from every branch, including `main`:

```sh
curl -s -X DELETE "$BASE/$ACCOUNT/$STORE_ID/entries/{entryId}"
  -H "Authorization: Bearer $TOKEN"
```

Use this deletion flow when the change doesn't need branch review.

## Cherry-pick entries

You can publish selected entries from a branch to `main` instead of merging every change in the branch.

> ⚠️ Cherry-picking publishes the selected entries to `main` and removes them from the source branch. If no entries remain, the API deletes the source branch. You can't cherry-pick from main, a development branch, or entries marked for deletion on merge.

To cherry-pick entries, send the source branch and the IDs of the entries:

```sh
curl -s -X POST "$BASE/$ACCOUNT/$STORE_ID/cherry-pick"
  -H "Authorization: Bearer $TOKEN"
  -H "Content-Type: application/json"
  -d '{
    "sourceBranch": "{branchId}",
    "entryIds": [
      "{entryId}"
    ]
  }'
```

## Rename an entry

You can change an entry's name without committing new content. The new name takes effect directly on `main`, without branch review.

To rename an entry, send the new name:

```sh
curl -s -X PUT "$BASE/$ACCOUNT/$STORE_ID/entries/{entryId}/rename"
  -H "Authorization: Bearer $TOKEN"
  -H "Content-Type: application/json"
  -d '{
    "name": "Summer campaign landing page"
  }'
```

The name can contain up to 200 characters. Renaming isn't branch-specific: it takes effect across every branch at once and doesn't create a content commit.

## Duplicate an entry

You can create an independent copy of an entry in the same store.

> ⚠️ Duplicating an entry changes `main` directly, without branch review.

To duplicate an entry, send:

```sh
curl -s -X POST "$BASE/$ACCOUNT/$STORE_ID/entries/{entryId}/duplicate"
  -H "Authorization: Bearer $TOKEN"
```

The API copies the entry's `main` version, assigns a new ID, and adds  `- Copy` to its name. To avoid conflicts, it removes Content Type identifier fields and implicit slug fields from the copied content.

The operation returns an empty `200 OK` response. List the store entries again to find the copy.

## Publish additional branches

The `main` branch is always published. To make up to two other branches available through the Data Plane, update `publishedBranches`:

```sh
curl -s -X PATCH "$BASE/$ACCOUNT/stores/$STORE_ID"
  -H "Authorization: Bearer $TOKEN"
  -H "Content-Type: application/json"
  -d '{
    "publishedBranches": [
      "{branchId}"
    ]
  }'
```

The array replaces the current list and must not include `main`. Query a published branch by passing its ID as `branchId` to the Data Plane GraphQL API.
