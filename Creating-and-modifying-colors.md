This plugin uses PuzzleColor objects to set the colors used throughout sections.

## Creating a color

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
id() | | | the ID (string)
set_name($new_name) | set a new name | **$new_name** - string | PuzzleColor object
name() | | | the color name (string)
set_color($new_color) | set a new hex color | **$new_color** - string | PuzzleColor object
color() | | | the hex color (string)
set_text_color_scheme($new_text_color_scheme) | set a new text color scheme | **$new_text_color_scheme** - string, must be 'light' or 'dark' | PuzzleColor object
text_color_scheme() | | | the text color scheme (string)
set_order($new_order) | set a new order value | **$new_order** - integer | PuzzleColor object
order() | | | the order value (integer)

## Default colors

Puzzle Page Builder comes with these colors by default.

Name | ID | Color | Text Color Scheme | Order
--- | --- | --- | --- | ---
Primary Color | primary | #3b54a5 | light | 0
Secondary Color | secondary | #2cb799 | light | 10
White | white | #fff | dark | 20
Light Gray | light-gray | #eee | dark | 30
Medium Gray | medium-gray | #aaa | light | 40
Dark Gray | dark-gray | #444 | light | 50
Black | black | #000 | light | 60

## Modifying colors

To modify the page builder's colors, use the `ppb_modify_colors` hook.

```php
function puzzle_modify_puzzle_colors($colors) {
    $accent = new PuzzleColor(array(
        'name'              => __('Accent Color'),
        'id'                => 'accent',
        'color'             => '#f00',
        'text_color_scheme' => 'light'
    ));
    $colors->add_theme_color($accent);
}
add_action('ppb_modify_colors', 'puzzle_modify_puzzle_colors');
```