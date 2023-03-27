    H::register_post_type( $post_type, [$args] )

**$post_type** (string) - Unique name of the post type. Example: "product", "event". Don't use these [reserved name](https://codex.wordpress.org/Function_Reference/register_post_type#Reserved_Post_Types).

**$args** (array - optional) - Available arguments are:

- **menu_icon** (string) - Icon names are listed [here](https://developer.wordpress.org/resource/dashicons/) - Default is "dashicons-admin-post".

- **slug** (string) - The URL base of this CPT - Default is derived from `$name`.

- **menu_position** (int) - The position in Sidebar - Default is 30 (below Comments).

- **supports** (array) - Additional feature. Available values are:

    - **comments**
    - **revisions**
    - **page-attributes** - Set behavior to be like Page (parent/child, can use template).
    - **no-api** - Disable REST API on this post type. Also disable editing via Gutenberg and Jetpack.
    - **no-archive** - Remove all posts view.
    - **no-single** - Remove single page view.

## Example

Create "PRODUCT" post type

```php
H::register_post_type('product' , [
  'menu_icon' => 'dashicons-cart',
  'slug' => 'p',
  'supports' => ['comments', 'revisions']
] );
```

![Edje WordPress - Product Custom Post Type](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/register-cpt.jpg)