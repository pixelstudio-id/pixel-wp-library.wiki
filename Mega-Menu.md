![Edje WordPress - Mega Menu](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-4columns.jpg)

Create a large menu split into multiple columns.

⚠️ Requires: ACF Pro and Theme Support `h-mega-menu`

## Features

1. No custom walker. The mega menu can be echoed using the native `wp_nav_menu()`.
1. Shortcode now works inside menu items. This means you can easily insert any content into the menu.
1. Everything is just a standard WP Menu with a bit of ACF fields.

    ![Edje WordPress - Mega Menu Standard WP Menu](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-standard.jpg)

1. Choose between 2, 3, or 4 columns.  

    ![Edje WordPress - Mega Menu Settings 2 Columns](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-settings-2col.jpg)

1. Child items become a "Column" and you can change its background color.

    ![Edje WordPress - Mega Menu Settings 2](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-settings-2.jpg)

1. Grandchild items can have Descriptions, Icons, and Images. If you choose to use image, it will make the item non-clickable.

    ![Edje WordPress - Mega Menu Settings 3](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-settings-3.jpg)

## How to Render

### With Widget

If you're using our [Header Builder](https://github.com/hrsetyono/edje-wp-library/wiki/Header-and-Footer-Builder), render it with "Navigation Menu" widget.

![Edje WordPress - Mega Menu Set in Widget](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/mega-menu-set-in-widget.jpg)

### With Code

If you're not using our Header Builder, simply render it with WordPress built-in function:

```php
wp_nav_menu([ 'menu' => 'Main Menu' ]);
```

## Styles and Scripts

This plugin doesn't provide any frontend CSS or JS because it's intended to be used alongside [Edje Theme](https://github.com/hrsetyono/edje-wp-theme).

If you want to use another theme, refer to these CSS, JS, and HTML markup: https://gist.github.com/hrsetyono/a2483b8e52297f08d92747b0ca2e0f26