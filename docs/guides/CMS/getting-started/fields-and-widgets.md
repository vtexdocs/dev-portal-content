---
title: "Fields and widgets"
hidden: false
slug: "fields-and-widgets"
createdAt: "2026-12-04T12:00:00.000Z"
updatedAt: "2026-12-04T12:00:00.000Z"
excerpt: "Learn which field types and widgets the CMS supports and how to configure them in JSON Schema."
---

CMS schemas use [JSON Schema](https://json-schema.org/) to define the data that editors can add to a Content Type or component. Each property in a schema becomes a field in the CMS Admin. Its `type` determines the default control, while the optional `widget` property can replace that control with a specialized editing interface.

This guide covers the field types, field properties, and widgets supported by the CMS.

## Field types

The CMS supports the following field types and mappings:

| Field | JSON Schema declaration | CMS Admin control |
| :---- | :---- | :---- |
| Short text | `"type": "string"` | Single-line text input |
| Number | `"type": "number"` | Number input that accepts decimals |
| Integer | `"type": "integer"` | Number input that accepts whole numbers |
| Boolean | `"type": "boolean"` | Checkbox |
| Select | `"type": "string"` with `enum` | Dropdown |
| Object | `"type": "object"` with `properties` | Group of nested fields |
| Array | `"type": "array"` with `items` | Repeatable list of items |

### String

Use `string` for short text values such as titles, labels, and URLs:

```jsonc
"title": {
  "title": "Title",
  "description": "Headline displayed in the banner.",
  "type": "string",
  "default": "Shop the latest collection"
}
```

For long text, slugs, dates, media, or rich text, combine a `string` field with a [widget](#widgets).

### Number and integer

Use `number` for values that can include decimals and `integer` for whole numbers:

```jsonc
"discount": {
  "title": "Discount percentage",
  "type": "number",
  "minimum": 0,
  "maximum": 100
},
"itemsPerPage": {
  "title": "Items per page",
  "type": "integer",
  "minimum": 1,
  "default": 12
}
```

### Boolean

Use `boolean` for true-or-false settings. The CMS automatically renders a checkbox, so you don't need to declare a widget:

```jsonc
"showPromotion": {
  "title": "Show promotion?",
  "type": "boolean",
  "default": true
}
```

### Select

Add `enum` to restrict a field to a list of values. The CMS automatically renders a dropdown. Use `enumNames` to define the labels displayed to editors while keeping stable values in the published content:

```jsonc
"colorVariant": {
  "title": "Color variant",
  "type": "string",
  "enum": ["main", "light", "accent"],
  "enumNames": ["Main", "Light", "Accent"],
  "default": "main"
}
```

### Object

Use `object` to group related fields. Declare each nested field in `properties`:

```jsonc
"link": {
  "title": "Link",
  "type": "object",
  "required": ["text", "url"],
  "properties": {
    "text": {
      "title": "Text",
      "type": "string"
    },
    "url": {
      "title": "URL",
      "type": "string"
    }
  }
}
```

### Array

Use `array` for repeatable content. The `items` property defines the structure of each item:

```jsonc
"links": {
  "title": "Links",
  "type": "array",
  "minItems": 1,
  "maxItems": 8,
  "items": {
    "title": "Link",
    "type": "object",
    "properties": {
      "text": {
        "title": "Text",
        "type": "string"
      },
      "url": {
        "title": "URL",
        "type": "string"
      }
    }
  }
}
```

## Key field properties

Use these properties to control how fields appear and how the CMS validates their values:

| Property | Applies to | Description |
| :---- | :---- | :---- |
| `title` | Any field | Label displayed in the CMS Admin. |
| `description` | Any field | Help text that explains what editors should enter. |
| `type` | Any field | Data type accepted by the field. |
| `default` | Any field | Initial value assigned to new content. The value must match the field type. |
| `required` | Object | List of property names that editors must complete. Declare it on the parent object, not on the individual fields. |
| `minLength`, `maxLength` | String | Minimum and maximum number of characters. |
| `minimum`, `maximum` | Number or integer | Minimum and maximum numeric values. |
| `minItems`, `maxItems` | Array | Minimum and maximum number of items. |
| `enum` | String | Values editors can select from a dropdown. |
| `enumNames` | Field with `enum` | Labels displayed for the corresponding `enum` values. |
| `widget` | String | Specialized CMS Admin control used instead of the default control. |

The following example makes `title` required and limits it to 60 characters:

```jsonc
{
  "type": "object",
  "required": ["title"],
  "properties": {
    "title": {
      "title": "Title",
      "type": "string",
      "maxLength": 60
    }
  }
}
```

## Widgets

Widgets replace a string field's default single-line input with a specialized control. Declare a widget in the field's `widget` object:

```jsonc
"widget": {
  "ui:widget": "widget-name"
}
```

The CMS supports the following widgets:

| Widget | Purpose | Stored value |
| :---- | :---- | :---- |
| `text-area` | Multi-line plain text | String |
| `slug` | URL slug with `/` prefix normalization | String |
| `date-time` | Date and time picker | ISO 8601 string |
| `media-gallery` | Image or video selector | Media asset URL as a string |
| `draftjs-rich-text` | Formatted text editor | Rich text data as a string |
| `draftjs-rich-text-v2` | Formatted text editor with image support | Rich text data as a string |

> ⚠️ Use only supported widget names. An unsupported widget doesn't render an input in the CMS Admin.

### Text area

Use `text-area` for multi-line plain text:

```jsonc
"description": {
  "title": "Description",
  "type": "string",
  "widget": {
    "ui:widget": "text-area"
  }
}
```

### Slug

Use `slug` for a Content Type identifier that represents a URL path. The widget normalizes the value with a `/` prefix:

```jsonc
"slug": {
  "title": "Slug",
  "type": "string",
  "widget": {
    "ui:widget": "slug"
  }
}
```

When using this field to identify a non-singleton Content Type entry, include its name in the Content Type's `identifierKeys`, for example, `"identifierKeys": ["slug"]`.

### Date and time

Use `date-time` to display date and time controls. The CMS stores the selected value as an ISO 8601 string:

```jsonc
"startsAt": {
  "title": "Start date and time",
  "type": "string",
  "widget": {
    "ui:widget": "date-time"
  }
}
```

### Media gallery

Use `media-gallery` to let editors select an image or video reference from the CMS Media Gallery:

```jsonc
"media": {
  "title": "Media",
  "type": "string",
  "widget": {
    "ui:widget": "media-gallery",
    "restrictMediaTypes": {
      "video": true,
      "image": ["png", "jpg", "jpeg", "webp"]
    }
  }
}
```

The optional `restrictMediaTypes` property limits which media editors can select for the field. For supported formats and configuration details, see [Media gallery](https://developers.vtex.com/docs/guides/media-gallery).

### Rich text

Use `draftjs-rich-text` for formatted text without embedded images:

```jsonc
"content": {
  "title": "Content",
  "type": "string",
  "widget": {
    "ui:widget": "draftjs-rich-text"
  }
}
```

Use `draftjs-rich-text-v2` when editors also need to insert images:

```jsonc
"content": {
  "title": "Content",
  "type": "string",
  "widget": {
    "ui:widget": "draftjs-rich-text-v2"
  }
}
```

Your storefront must render the rich text format returned by the CMS. For FastStore implementation instructions, see [Using rich text widgets with FastStore](https://developers.vtex.com/docs/guides/using-rich-text-widgets-with-faststore).

## Migrating widgets from Headless CMS

When adapting a Headless CMS (legacy) schema to the CMS:

- Replace `image-uploader` with `media-gallery`. The CMS doesn't support the `image-uploader` widget.
- Declare checkboxes as `boolean` fields without the legacy `checkboxes` widget.
- Declare dropdowns with `enum` and optional `enumNames`, without a select widget.
- You can keep `date-time`, `media-gallery`, `draftjs-rich-text`, and `draftjs-rich-text-v2` declarations.

For other schema differences, see [Understanding CMS architecture and schema declarations](https://developers.vtex.com/docs/guides/understanding-cms-architecture-and-schema-declarations#schema-declarations-between-cms-and-headless-cms-legacy).
