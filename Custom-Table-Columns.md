# Edit Post Columns

```
H::edit_post_columns($post_type, $columns);
```

Override all the post type's columns

**PARAMETER**

**`$post_type`** (string)

**`$columns`** (array) - Collection of column's array in `$slug => $args` format. **$slug** is unique key and has some [reserved name](#reserved-column-slugs). Each **$args** contains:

- `name` (string) - The column's title. Default is the titleized slug.

- `content` (callable) - Callback to return string content. Accepts two parameters:

    - `$post` (WP_Post)
    - `$fields` (array) - all the ACF fields.

- `sortable` (boolean) - Whether the column can be sorted or not. Can only sort by alphabet or number. To sort date, it can only sort YYYY-MM-DD format

- `icon` (string) - Replace the column name with Icon from [dashicons](https://developer.wordpress.org/resource/dashicons/).

## EXAMPLE

We have a Product table and want to add "Thumbnail", "Price", and "Discount" column like this:

![Edje WordPress - Complex Column](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/column.jpg)

```php
H::override_columns('product', [
  'name' => [], // empty array means using default title and content
  'price' => [],
  'discount' => [
    'name' => 'Discount',
    'content' => 'show_discounted_price'
  ],
  'date' => [],
]);

function show_discounted_price($post, $fields) { 
  $discount = $fields['discount'] ?? 1;
  $price = $fields['price'] ?? null;
  
  if ($price) {
    $total = $price - ($price * $discount / 100);
    $saving = $price - $total;
    return $discount . '% Discount - You save ' . $saving;
  }

  return '';
}
```

## Reserved Column Slugs

Using one of the reserved slug means the content is automatically populated. They are:

1. Built-in Columns

    - `title` - Post's title with edit, quick edit, etc links
    - `author`
    - `thumbnail` - Featured image 75x75 size
    - `content`
    - `comments`
    - `date` - Published date

2. Taxonomy Slug like `category`.

    - List all terms in comma-separated string.

3. ACF Custom Field
