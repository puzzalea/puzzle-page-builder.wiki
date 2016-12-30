You can override any or all of the section templates. By default, this is how Puzzle Page Builder renders the content:

First it loads [the built-in template](https://github.com/puzzalea/puzzle-page-builder/blob/master/views/template_page_builder.php), which is simply the theme header, the sections, and the footer.

```php
<?php

/*
 * Template Name: Page Builder
 */

get_header();
ppb_get_template_part('sections');
get_footer();

?>
```

You can change this template by adjusting the settings in your `puzzle_config.php` file (see [General settings: Template](https://github.com/puzzalea/puzzle-page-builder/wiki/General-settings#template).

`ppb_get_template_part` is a function that first looks to see if your theme has the applicable template part (in this case, `sections.php`), and if it doesn't, it looks for that template part in the plugin.

You can copy and paste [the plugin's sections.php template](https://github.com/puzzalea/puzzle-page-builder/blob/master/views/partials/sections.php) to your theme and revise however you like. Make sure you name it `sections.php` and save it to whichever templates directory you specified in your `puzzle_config.php` (see [General settings: Templates Directory](https://github.com/puzzalea/puzzle-page-builder/wiki/General-settings#templates-directory). You can also copy and paste [any of the other section column loops](https://github.com/puzzalea/puzzle-page-builder/tree/master/views/partials) to override the content displayed for individual columns.

By default the plugin will look for your templates in the root of your theme. If, for example, you set the templates directory to `'/includes/loops'`, it would look for your templates in the `includes/loops` folder in your theme, and if it does not find a match, it will look in the plugin's built-in template parts.

You are not held to this template structure; if you would like to create your own, you do not have to use the `ppb_get_template_part` and `ppb_locate_template` functions. The Puzzle Page Builder structure is in place if you don't want to code the partials completely from the ground up. But sometimes it's understandably easier to start over with just the raw data, depending on your frontend markup needs. Once you have the page section data from the database, you can do whatever you like with it, so really all you need is this at the top of your `sections.php`:

```php
$page_sections = (new PuzzlePageBuilder)->sections_data();
```

## Formatting and templating helpers

There are several helper functions to make formatting and templating easier.

### Formatting helpers

Function | Description | Params | Returns
--- | --- | --- | ---
`ppb_hex2rgb( $hex [, $return_array = false])` | Converts a hex value to rgb | **$hex** - string, hex color, e.g. '#abc123', **$return_array** - whether or not to return an array of the rgb values, false by default (returns a string, e.g. '171, 193, 35', not an array) | string (or array)
`ppb_humanize( $string)` | Makes a string more human-readable by removing special characters and adding spaces | **$string** - string | string
`ppb_parameterize( $string [, $sep = '-'])` | Removes special characters and replaces spaces with dashes. | **$string** - string to convert, **$sep** - string, separator, a dash by default | string

### Template logic helpers

Function | Description | Params | Returns
--- | --- | --- | ---
`ppb_locate_template( $template_name)` | Locates a template part. A theme's templates take precedence over the plugin's templates. If neither template can be found, nothing will load. | **$template_name** - string | string
`ppb_get_template_part( $template_name)` | Loads a template part. A theme's templates take precedence over the plugin's templates. If neither template can be found, nothing will load. | **$template_name** - string | 

### View helpers

Function | Description | Params | Returns
--- | --- | --- | ---
`ppb_section_classes( $page_section)` | Determines classes for a section, including a class for the section type, background color class, and top and bottom padding classes | **$page_section** - array of data pertaining to the section | string
`ppb_section_id( $s, $page_section)` | Determines the ID for a section. If the user did not set the section ID/slug, the ID will be the headline lowercase with words separated by dashes (symbols will be deleted). If neither the section ID nor the headline are set, the section slug will be "section-n" where "n" is the place that the section is in on the page (e.g. the 4th section on the page will be "section-4"). | **$s** - integer, the section number we are on; $page_section - array of data pertaining to the section | string
`ppb_col_classes( $total [, $args = array()])` | Generates width classes for an item using the built-in grid. | **$total** - integer, the total number of items; **$args** - array, arguments for customizing the width classes: `'prefix'` - string, the grid class prefix, defaults to 'pz-', `'min'` - integer, the minimum number of items per row, defaults to 3, `'max'` - integer, the maximum number of items per row, defaults to 4, MUST be greater than $min or results will be strange, `'size1'` - string, what size to make the first resize, defaults to 'md', `'size2'` - string, what size to make the final resize, defaults to 'lg' | string of grid classes
`ppb_format_content( $content)` | Sanitizes content, then formats content by applying the usual WordPress formatting (automatic paragraphs, etc.) | **$content** - string, the content to format | string