```
H::edit_taxonomy_columns($tax_name, $columns);
```

Override all of the Taxonomy's columns.

**PARAMETER**

**`$tax_name`** (string)

**`$columns`** (array) - Collection of column's array in `$slug => $args` format. **$slug** is unique key and has some [reserved name](#reserved-column-slugs). Each **$args** contains:

- `name` (string) - The column's title. Default is the titleized slug.

- `content` (callable) - Callback to return string content. Accepts two parameters:

    - `$term` (WP_Term)
    - `$fields` (array) - all the ACF fields.

- `sortable` (boolean) - Whether the column can be sorted or not. Can only sort by alphabet or number. To sort date, it can only sort YYYY-MM-DD format

- `icon` (string) - Replace the column name with Icon from [dashicons](https://developer.wordpress.org/resource/dashicons/).

## EXAMPLE

```php
H::edit_taxonomy_columns('product_brand', [
  'name' => [],
  'icon' => [
    'content' => function($term, $fields) {
      $logo = $fields['logo'] ?? null;
      if ($logo) {
        $icon_src = $logo['sizes']['thumbnail'];
        $content = "<img src='{$icon_src}' width='30'>";
        return $content;
      }
    }
  ],
  'description' => [],
  'posts' => [],
]);
```

## Reserved Column Slugs

Using one of the reserved slug means the content is automatically populated. They are:

1. Built-in Columns

    - `name`
    - `description`
    - `slug`
    - `posts` - Number of posts with this term.

1. ACF Custom Field
