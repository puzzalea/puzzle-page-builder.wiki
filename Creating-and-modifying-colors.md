This plugin uses PuzzleColor objects to set the colors used throughout sections.

To modify the page builder's colors, use the `ppb_modify_colors` hook.

```php
/* Color modifications */
function puzzle_modify_puzzle_colors($colors) {
    // Your color modifications here
}
add_action('ppb_modify_colors', 'puzzle_modify_puzzle_colors');
```

You will apply changes to the `$colors` object.

## Creating a PuzzleColor

To create a color, initialize a new PuzzleColor object.

```php
$primary = new PuzzleColor(array(
    'name'              => __('Primary Color'),
    'id'                => 'primary',
    'color'             => '#3b54a5',
    'text_color_scheme' => 'light',
    'order'             => 0
));
```

## PuzzleColor properties

You can set these properties in the array of arguments when you construct a new PuzzleColor object.

Properties | | |
--- | --- | ---
`id` | String | the slug of the color. This is what will be saved to the database when a user selects the color.
`name` | String | the user-friendly name of the color, used on the plugin customization page and options in the page builder.
`color` | String | the color in hexadecimal
`text_color_scheme` | String | the text color scheme for text displayed on top of this color. Must be 'light' or 'dark'
`order` | Integer | the order in which this color will appear in the page builder relative to other colors. The first and second colors (the two colors with the lowest `order` values) will be the primary and secondary colors respectively, meaning by default they will be the most used throughout the page builder, such as for buttons, etc.

## PuzzleColor methods

Once you have a PuzzleColor object, you can call the following methods on it.

Method | Description | Params | Returns
--- | --- | --- | ---
set_id($new_id) | set a new ID | **$new_id** - string | PuzzleColor object
id() | returns the ID | | string
set_name($new_name) | set a new name | **$new_name** - string | PuzzleColor object
name() | returns the color name | | string
set_color($new_color) | set a new hex color | **$new_color** - string | PuzzleColor object
color() | returns the hex color | | string
set_text_color_scheme( $new_text_color_scheme) | set a new text color scheme | **$new_text_color_scheme** - string, must be 'light' or 'dark' | PuzzleColor object
text_color_scheme() | returns the text color scheme | | string
set_order($new_order) | set a new order value | **$new_order** - integer | PuzzleColor object
order() | returns the order value | | integer

## Default colors

Puzzle Page Builder comes with these colors by default.

Name | ID | Color | Text Color Scheme | Order
--- | --- | --- | --- | ---
Primary Color | primary | #3b54a5 ![blue swatch](http://placehold.it/15/3b54a5/fff?text=+) | light | 0
Secondary Color | secondary | #2cb799 ![sea green swatch](http://placehold.it/15/2cb799/fff?text=+) | light | 10
White | white | #fff | dark | 20
Light Gray | light-gray | #eee ![light gray swatch](http://placehold.it/15/eee/fff?text=+) | dark | 30
Medium Gray | medium-gray | #aaa ![medium gray swatch](http://placehold.it/15/aaa/fff?text=+) | light | 40
Dark Gray | dark-gray | #444 ![dark gray swatch](http://placehold.it/15/444/fff?text=+) | light | 50
Black | black | #000 ![black swatch](http://placehold.it/15/000/fff?text=+) | light | 60

## PuzzleColors methods

In the `ppb_modify_colors` hook, `$colors` is a PuzzleColors object which serves as a container for many PuzzleColor objects, as well as arrays of key/value pairs for text colors and link colors.

### Theme colors

These methods are for manipulating theme colors.

Method | Description | Params | Returns
--- | --- | --- | ---
add_theme_color($new_color) | Adds a theme color | **$new_color** - PuzzleColor object | null
theme_color($id) | Returns a theme color by its ID | | PuzzleColor object
add_theme_colors($new_colors) | Adds an array of theme colors | **$new_colors** - an array of PuzzleColor objects | null
theme_colors() | Returns the theme colors | | array of PuzzleColor objects
theme_colors_for_dropdown() | Returns the theme colors as key-value pairs for a dropdown | | array
replace_theme_colors( $new_theme_colors) | Sets all new theme colors, allowing the developer to add more than 'primary', 'secondary', 'white', 'black', etc., and removing any colors that are not explicitly set. | **$new_theme_colors** - array of PuzzleColor objects | null
remove_theme_color($id) | Remove a theme color by its slug | **$id** - string | null
remove_theme_colors($ids) | Remove multiple theme colors by their ids | **ids** - array | null
keep_theme_colors($ids) | Keeps only white-listed theme colors by their ids | **ids** - array | null

### Text colors

Text colors are stored as an array of key-value pairs. By default, these are:

```php
array(
    'headline_dark'     => '#333',
    'text_dark'         => '#555',
    'headline_light'    => '#fff',
    'text_light'        => '#fff'
);
```

The developer can only update existing values in this array; they cannot add, change, or remove keys.

Method | Description | Params | Returns
--- | --- | --- | ---
set_text_color($id, $hex) | set a text color | **$id** - string, **$hex** - string | null
set_text_colors($new_text_colors) | sets multiple text colors | **$new_text_colors** - array where the keys are the text color IDs and the values are the hex colors | null
text_colors() | returns the text colors | | array

### Link colors

Link colors are similar to text colors in that they are also an array of key-value pairs. By default, these are:

```php
array(
    'link_dark'         => '#3b54a5', // Default primary color
    'link_dark_hover'   => '#2cb799', // Default secondary color
    'link_light'        => '#fff',
    'link_light_hover'  => 'rgba(255, 255, 255, 0.75)'
);
```

The developer can only update existing values in this array; they cannot add, change, or remove keys.

Method | Description | Params | Returns
--- | --- | --- | ---
set_link_color($id, $hex) | set a link color | **$id** - string, **$hex** - string | null
set_link_colors($new_text_colors) | sets multiple link colors | **$new_text_colors** - array where the keys are the link color IDs and the values are the hex colors | null
link_colors() | returns the link colors | | array

## Examples

```php
function puzzle_modify_puzzle_colors($colors) {
    /* Edit existing theme colors */
    $colors->theme_color('primary')->set_color('#f6a4cd')
        ->set_name(__('Pink'))
        ->set_text_color_scheme('dark');

    /* Remove existing theme colors */
    $colors->remove_theme_color('dark-gray');

    /* Add a new color */
    $accent = new PuzzleColor(array(
        'name'              => __('Accent Color'),
        'id'                => 'accent',
        'color'             => '#f00',
        'text_color_scheme' => 'light',
        'order'             => 11
    ));
    $colors->add_theme_color($accent);

    /* Replace theme colors */

    $blue = new PuzzleColor(array(
        'name'              => __('Blue'),
        'id'                => 'blue',
        'color'             => '#6e90ca',
        'text_color_scheme' => 'light',
        'order'             => 0
    ));
    
    $orange = new PuzzleColor(array(
        'name'              => __('Orange'),
        'id'                => 'orange',
        'color'             => '#f2af56',
        'text_color_scheme' => 'light',
        'order'             => 1
    ));
    
    $light_blue = new PuzzleColor(array(
        'name'              => __('Light Blue'),
        'id'                => 'light-blue',
        'color'             => '#e5edf9',
        'text_color_scheme' => 'dark',
        'order'             => 2
    ));

    $colors->replace_theme_colors(array(
        $blue, $orange, $light_blue, $white
    ));

    /* Edit text colors */
    $colors->set_text_colors(array(
        'headline_dark'     => '#333',
        'text_dark'         => '#555',
        'headline_light'    => '#fff',
        'text_light'        => '#fff'
    ));
    
    /* Edit link colors */
    $colors->set_link_colors(array(
        'link_dark'         => '#3b54a5',
        'link_dark_hover'   => '#2cb799',
        'link_light'        => '#fff',
        'link_light_hover'  => 'rgba(255, 255, 255, 0.75)'
    ));
}
add_action('ppb_modify_colors', 'puzzle_modify_puzzle_colors');
```