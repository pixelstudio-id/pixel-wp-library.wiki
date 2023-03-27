> Since v3.7.0

**Customizer** can be accessed from Appearance > Customize.

If you have worked on this before, you know how complex it is. We tried our best at simplifying it.

**TABLE OF CONTENTS**

- [Add New Section](#add-new-section)
- [Add Option or Theme Mod](#add-option-or-theme-mod)
- [Get Option or Theme Mod](#get-option-or-theme-mod)
- [Use Existing Section](#use-existing-section)
- [Store Settings as Array](#store-settings-as-array)
- [Adding Shortcut](#adding-shortcut)

-----

## Terminology

- **Section** - The top-level parent menu. Also known as "Panel".
- **Setting** - Slug that is saved in database.
- **Control** - Field that appears in customizer.
- **Theme Mod** - Type of setting that is bound to theme. The value is not retained if you change theme.
- **Option** - Type of setting that is bound to site. The value is retained even if you change theme. **Suitable for plugin**.

## The Action

All the sample codes in this tutorial **must be run inside this Action**.

```php
add_action( 'customize_register', 'my_customize_register' );

function my_customize_register( $wp_customize ) {
  $c = H::customizer( $wp_customize );

  // write your code here
}
```

# Add Settings

```
$c->add_settings_to_x( $settings )
```

Replace `x` with section slug. Below are the list of default sections:

| Slug | Display Name | Priority | Notes |
| --- | --- | --- | --- |
| title_tagline | Site Identity | 20 | |
| colors| Colors | 40 | Require either theme support Custom Header or Custom Background |
| header_image| Header Image | 60 | Require theme support [Custom Header](https://codex.wordpress.org/Custom_Headers) |
| background_image| Background Image | 80 | Require theme support [Custom Background](https://codex.wordpress.org/Custom_Backgrounds) |
| static_front_page| Homepage Settings | 120 |
| custom_css | Additional CSS| ? |

**EXAMPLE**

Add copyright text and font selector in Site Identity:

```php
$c->add_settings_to_title_tagline( [
  'copyright' => [
    'type' => 'text',
  ],
  'font_family' => [
    'type' => 'select',
    'choices' => [
      'arial' => 'Arial',
      'open_sans' => 'Open Sans',
      'helvetica' => 'Helvetica',
    ],
  ]
] );
```

To get the setting, simply use this function:

```php
echo get_theme_mod( 'copyright' );
```

## Input Type

**STANDARD**

| Type | Information |
| ---      | ---       |
| text  | |
| select  | require `choices` argument |
| radio  | require `choices` argument |
| checkbox | just a single Yes/No checkbox, can't have `choices` |
| textarea | |
| dropdown-pages | |
| email | |
| url | |
| number | |
| hidden | |
| date | |

**SPECIAL**

| Type | Information |
| --- | --- |
| image | |
| cropped_image | Has option to crop image, [detail here](https://make.wordpress.org/core/2015/07/16/new-customizer-media-controls-in-4-3-and-4-2/) |
| color | |
| upload | |
| visual_editor | |
| code_editor | require `code_language` args |

## Setting Arguments

- **type** (string) - Input type. See the table below for available types.
- **label** (string) - Field title. Default: Capitalize the slug.
- **description** (string)
- **priority** (int) - Placement order in the section. Top most is 0.
- **height**, **width** (int) - Only work on some types.
- **input_attrs** (array) - HTML native attribute.
- **setting_type** (string) - Either "option" or "theme_mod". Default: "theme_mod".
- **choices** (array) - Required for type "radio", "checkbox", and "select".
- **code_language** - Required for type "code_editor". Available language: clike, css, diff, htmlmixed, http, javascript, jsx, markdown, gfm, nginx, php, sass, shell, sql, xml, and yaml

**Note:** If your `setting_type` is "option", then use `get_option( $name )` when calling the value.

# Add New Section

```
$c->add_section( $slug, <$args> );
```

**$slug** (string) - The section's unique identifier.

**$args** (array / optional) Available arguments are:
  - **title** (string) - Section title. Default: capitalized the slug.
  - **description** (string)
  - **priority** (int) - Placement order, top most is 0.

**EXAMPLE**

```php
$c->add_section( 'header' );

$c->add_settings_to_header( [
  'head_code' => [
    'type' => 'code_editor',
    'code_language' => 'htmlmixed',
  ],
  'background_color' => [
    'type' => 'color'
  ],
  'phone_no' => [
    'type' => 'text'
  ],
] );
```

Result:

![Edje Customize Example](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/cust-sample-header.jpg)

-----

## Store Settings as Array

Each setting is saved as new row in `wp_option` table which can get messy. To keep all your custom settings in 1 row, use array notation as the slug like `my[background_color]`.

**EXAMPLE**

```php
$c->add_settings_to_header( [
  'my[head_code]' => [
    'type' => 'code_editor',
    'code_language' => 'htmlmixed',
  ],
  'my[background_color]' => [
    'type' => 'color'
  ],
  'my[phone_no]' => [
    'type' => 'text'
  ],
] );

// to get the value:

$my_setting = get_theme_mod( 'my' );
echo $my_setting['background_color'];
```

-----

## Adding Shortcut

![](https://raw.github.com/hrsetyono/cdn/master/edje-wp-library/cust-sample-pencil.jpg)

This is a native function in WP. Clicking the pencil icon will bring you to the section where that setting is located.

To enable this, simply add the setting's slug as HTML ID:

```php
<div id="phone_no">
  <?php echo get_theme_mod( 'phone_no' ); ?>
</div>
```

If the setting name is array notation like `my[phone_no]`, the ID is `my_phone_no`.