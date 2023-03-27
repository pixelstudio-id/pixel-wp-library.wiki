    H::register_taxonomy( $taxonomy, $post_type, [$args] )

`$taxonomy` (string) - Unique name of the Taxonomy. Example: "brand", "city". Don't use these [reserved name](https://codex.wordpress.org/Reserved_Terms).

`$post_type` (string) - Where to attach this taxonomy to.

`$args` (array - optional) - Available arguments are:

- **label** (string) - Custom display name in admin panel. Default is `$name` capitalized.

- **slug** (string) - Base URL for taxonomy page, cannot be the same as existing post type. Default is the same as `$name`.

> **IMPORTANT**: Every time you add / change taxonomy, visit "Settings > Permalink" in WP Admin to clear the cache.

## Example

**BASIC**

Registering `brand` taxonomy to `product` post type:

```php
H::register_taxonomy( 'brand', 'product' );
```

![Edje WordPress - Custom Taxonomy](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/register-tax.jpg)

**CHANGE LABEL & SLUG**

```php
H::register_taxonomy('brand', 'product', [
  'label' => 'The Brand',
  'slug' => 'b'
] );
```

With the snippet above, the admin label will say "The Brand" and the URL for taxonomy page will be `/b/brand-name` instead of `/brand/brand-name`.