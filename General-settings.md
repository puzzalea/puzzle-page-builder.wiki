The `ppb_modify_settings` hook is for adjusting the general settings for the plugin from within your theme.

```php
/* General settings */
function puzzle_modify_settings($settings) {
    // Your settings here
}
add_action('ppb_modify_settings', 'puzzle_modify_settings');
```

You can set the following options through the `$settings` object.

### Page Builder Post Types

```php
$settings->set_page_builder_post_types($post_types);
```

This function accepts an array of post types that the page builder will be activated for.

Default is `array('page')`, the page builder is only available for pages.

### Template

```php
$settings->set_display_sections_in($template_option);
$settings->set_custom_template($template);
```

By default, the plugin uses its own template to display sections on the page. This simply contains the theme `header.php`, the sections, and the theme `footer.php`. You can alter how and where the plugin displays sections by passing in one of these options to the `set_display_sections_in` argument as a string:

- 'plugin_template' - the default setting; the template built into the plugin will be used, which combines the active theme's `header.php` and `footer.php` with the sections
- 'the_content' - sections will replace the main content of a page (wherever `the_content()` is), using the theme's templates
- 'custom' - the developer can set a specific one of their theme's templates and add `ppb_get_template_part('sections');` to the template where they want the sections to appear (this template can be set in the 'set_custom_template' function)

If you set `set_display_sections_in` to `'custom'`, **you must set the template in the `set_custom_template` function.** This should be a string of the full path to any theme template, relative to the root directory of your theme.

### Templates Directory

```php
$settings->set_templates_directory($directory);
```

This function accepts a string where your theme's custom templates for sections will be located. By default this is an empty string (template parts are located in the root directory of the theme). For example, if you placed your section templates in a directory called ppb-templates in your theme, you would add `$settings->set_templates_directory('/ppb-templates');`

### Owl Carousel

```php
$settings->set_owl_carousel($boolean);
```

Set if the plugin's built-in Owl Carousel assets will be loaded. By default this is set to `true` for the [[Carousel]] section, but if you are not planning on using the Carousel, you can set this to `false`.

### Icon Library

```php
$settings->set_icon_library($boolean);
```

Set if the [icon library](/puzzalea/puzzle-page-builder/wiki/Features#icon-library) is available for icon selection in the page builder. By default this is set to `true`.

### Button Formats

```php
$settings->set_button_formats($boolean);
```

Puzzle Page Builder comes with many button styles that can be applied through the Formats dropdown in the WordPress editor. By default, these formats are available, but you can turn them off by passing `false` into `set_button_formats`.

### Spacing

```php
$settings->set_spacing($args);
```

You can adjust the section and column spacing by passing an array of the appropriate arguments into `set_spacing`.

The default arguments are:

```php
$settings->set_spacing(array(
    'unit'              => 'px',
    'section_padding'   => 30,
    'column_padding'    => 15,
    'column_margin'     => 10
));
```

You can set the unit for spacing measurement to any valid CSS unit (px, rem, em, etc.).

`section_padding` alters the top and bottom padding on sections. Whatever number you set this to, it will be used for "normal" padding and doubled for "large" padding.

`column_padding` and `column_margin` alter the padding and margin on all four sides of individual columns in sections.