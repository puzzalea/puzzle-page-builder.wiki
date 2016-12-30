Fields in the page builder are PuzzleField objects.

To modify the plugin's fields, use the `ppb_modify_fields` hook.

```php
function puzzle_modify_puzzle_fields($f) {
    // Your field modifications here
}
add_action('ppb_modify_fields', 'puzzle_modify_puzzle_fields');
```

`$f` is a PuzzleFields object which contains many PuzzleField objects to be used to generate the fields in a section.

This hook is executed before `ppb_modify_sections`, so any modifications you make to fields will affect sections throughout the page builder. You could take advantage of this to add or remove options from a select field that is used throughout the sections, for example.

## Creating a PuzzleField

You can create new fields directly in the hook, or create them in separate files and include them inside the hook if you would like to organize that way.

Fields have many different properties depending on what type of field they are. The only property that you must set is the name of the field. Here is a simple example:

```php
$headline = new PuzzleField(array(
    'name'      => __('Headline')
));

$f->add_field($headline);
```

This will create a text field labeled "Headline" and add it to the page builder fields.

## PuzzleField properties

These properties are used for all field types. For field-type-specific properties and methods, see [PuzzleField Types](#puzzlefield-types).

Properties | | |
--- | --- | ---
`name` | String | the user-friendly name of the field
`id` | String | the ID of the field, alphanumeric characters and underscores only. The ID is how you will access the data later in the post_meta. If left unset, the ID will be the name in snakecase.
`input_type` | String | the type of field. Default is 'text'. Must be one of the valid [PuzzleField types](#puzzlefield-types).
`width` | Integer | the width of the field, in the context of a 12 column grid. Usually this is adjusted once you start adding fields to a section, to make them fit nicely in a specific context.
`tip` | String | the help tip for the field
`save_as` | String | how to save the field to the post content (see below for more details)
`save_as_link_text` | String | another field's ID. The data in the $save_as_link_text field will be used as the text in the anchor tag when saving this field to the post content, if this field's $save_as is set to 'link'. (see below for more details)

The `save_as` property is special; this is how the page builder knows which fields to save to the actual post content so the user's data isn't locked into the post meta (and therefore they would be locked into the Puzzle Page Builder plugin).

The valid values for the `save_as` property are 'h1', 'h2', 'h3', 'h4', 'h5', 'h6', 'p', 'content', 'link', and null. For example, if the user enters 'Welcome to My Site' into a text field, and 'save_as' for this field has been set to 'h2', the following will be saved to the post content:

```html
<h2>Welcome to My Site</h2>
```

That way, even if the user deactivates and/or removes the plugin, they will still have their content.

Most of the valid `save_as` values are HTML tags, but there are some unique cases.

'content' means WordPress's 'the_content' filter will be applied to the data. This is suitable for large bodies of text/HTML.

'link' will use the data entered into the field for the href attribute in an anchor tag, and will use the field's name for the link text, or another field's data for the link text if the save_as_link_text attribute is specified.

For example, you might have two fields: 'button_text' and 'link'. If the user enters 'Click Here' into the 'button_text' field and `http://google.com` into the 'link' field, and 'link' has set `save_as` to 'link' and the `save_as` for 'button_text' has been set to 'save_as_link_text', it will generate HTML like this in the post content:

```html
<a href="http://google.com">Click Here</a>
```

If `save_as` is left unset or set to null, the field's data will not be saved to the post content. For example, the `padding_top` field is pretty specific to the page builder, and the user will have no use for that data since it does not pertain to their content.

## PuzzleField methods

Once you have a PuzzleField object, you can call the following methods on it.

Method | Description | Params | Returns
--- | --- | --- | ---
set_name($new_name) | set a new name | **$new_name** - string | PuzzleField object
name() | returns the color name | | string
set_id($new_id) | set a new ID | **$new_id** - string | PuzzleField object
id() | returns the ID. If `id` is not set, the ID will be the name in snakecase. | | string
set_input_type( $new_input_type) | set the type of field | **$new_input_type** - string | PuzzleField object
input_type() | returns the input type | | string
set_width($new_width) | set the width of the field in the page builder, in the context of a 12 column grid | **$new_width** - integer, must be 2 (1/6th width), 3 (1/4th width), 4 (1/3rd width), 6 (1/2 width), or 12 (full width) | PuzzleField object
width() | returns the width | | string
set_tip($new_tip) | sets the help tip for the field | **$new_tip** - string | PuzzleField object
tip() | returns the help tip | | string
set_save_as( $new_save_as) | sets how to save the field to the post content | **$new_save_as** - string, must be 'h1', 'h2', 'h3', 'h4', 'h5', 'h6', 'p', 'content', 'link', or null | PuzzleField object
save_as() | returns how to save the field to the post content | | string
set_save_as_link_text( $new_save_as_link_text) | set as another field's ID. The data in the `save_as_link_text` field will be used as the text in the anchor tag when saving this field to the post content, if this field's `save_as` is set to 'link'. | **$new_save_as_link_text** - string | PuzzleField object
save_as_link_text() | returns the save_as_link_text field ID | | string

## PuzzleField types

Not all HTML input types are supported by Puzzle Page Builder, and not all input types are necessarily HTML input types.

Valid field types are:

- [checkbox](#checkbox)
- [color](#color)
- [editor](#editor)
- [icon](#icon)
- [image](#image)
- [number](#number)
- [select](#select)
- [text](#text)
- [textarea](#textarea)

### Checkbox

```php
$overlay = new PuzzleField(array(
    'name'          => __('Overlay background color on background image'),
    'id'            => 'overlay',
    'input_type'    => 'checkbox'
));
```

### Color

Generates a color picker field.

```php
$background_color = new PuzzleField(array(
    'name'          => __('Background Color'),
    'input_type'    => 'color'
));
```

### Editor

Generates a textarea with a button to open the WordPress Editor.

```php
$content = new PuzzleField(array(
    'name'          => __('Content'),
    'input_type'    => 'editor',
    'rows'          => 5,
    'save_as'       => 'content'
));
```

The additional properties and methods for editor fields are the same as the ones for [textarea fields](#textarea).

### Icon

Prompts the user to choose an icon from the icon library. The data that is saved for this field is the full class string, such as 'fa fa-paper' for the paper icon from Font Awesome.

```php
$icon = new PuzzleField(array(
    'name'          => __('Icon'),
    'input_type'    => 'icon'
));
```

### Image

Generates an image thumbnail with buttons to select/remove the image. The data that is saved for this field is the attachment ID.

```php
$image = new PuzzleField(array(
    'name'          => __('Image'),
    'input_type'    => 'image'
));
```

### Number
```php
$carousel_speed = new PuzzleField(array(
    'name'          => __('Carousel Speed'),
    'id'            => 'speed',
    'input_type'    => 'number',
    'tip'           => __('Enter in milliseconds, or 0 (zero) if you do not want the slider to play automatically. Defaults to 10000 (10 seconds between each slide) if left blank.'),
    'placeholder'   => '10000',
    'width'         => 6
));
```

The additional properties and methods for number fields are the same as the ones for [text fields](#text).

### Select

```php
$padding_top = new PuzzleField(array(
    'name'          => __('Top Padding'),
    'id'            => 'padding_top',
    'input_type'    => 'select',
    'options'       => array(
        'large'     => __('Large'),
        'normal'    => __('Normal'),
        'no'        => __('None')
    ),
    'selected'      => 'normal'
));
```

Additional properties and methods for select fields:

Properties | | |
--- | --- | ---
`options` | Array | options to be used for the 'select' field. The key should be the option value, and the value should be the human-readable text that will appear for the user in the dropdown.
`selected` | String | the option key to be preselected for 'select' fields

Method | Description | Params | Returns
--- | --- | --- | ---
set_options( $new_options) | sets the options to be used for the 'select' field. | **$new_options** - array of key/value pairs where the key is the option value, and the value is the human-readable text that will appear for the user in the dropdown | PuzzleField object
options() | returns the options | | array
add_option( $option_key, $option_value [, $index = false]) | adds an option. If $index is specified, the new option will be inserted into that place in the array, else the new option will be added to the end of the options array. | **$option_key** - string, the option's key, how it will be saved to the database; **$option_value** - string, the option's value, how it will be displayed in the select field; **$index** - integer, where to insert the new option, can be omitted | PuzzleField object
remove_option( $option_key) | remove an option by its key
set_selected( $new_selected) | sets the option key to be preselected for 'select' fields | **$new_selected** - string | PuzzleField object
selected() | returns the selected option key | | string

### Text

```php
$headline = new PuzzleField(array(
    'name'          => __('Headline'),
    'input_type'    => 'text',
    'save_as'       => 'h2'
));
```

Additional properties and methods for text fields:

Properties | | |
--- | --- | ---
`placeholder` | String | the placeholder text for the field in the admin interface

Method | Description | Params | Returns
--- | --- | --- | ---
set_placeholder( $new_placeholder) | sets the placeholder text | **$new_placeholder** - string | PuzzleField object
placeholder() | returns the placeholder text | | string

### Textarea

```php
$content = new PuzzleField(array(
    'name'          => __('Content'),
    'input_type'    => 'textarea',
    'rows'          => 5,
    'save_as'       => 'content'
));
```

Additional properties and methods for textarea fields:

Properties | | |
--- | --- | ---
`rows` | Integer | the rows (height) for the textarea in the admin interface

Method | Description | Params | Returns
--- | --- | --- | ---
set_rows($new_rows) | sets the textarea rows | **$new_rows** - integer | PuzzleField object
rows() | returns the textarea rows value | | integer

## PuzzleFields methods

In the `ppb_modify_fields` hook, `$f` is a PuzzleFields object which serves as a container for many PuzzleField objects. `$f` is used again in the `ppb_modify_sections` hook so you have access to all the premade fields when you are [creating/modifying sections](https://github.com/puzzalea/puzzle-page-builder/wiki/Creating-and-modifying-sections).

Method | Description | Params | Returns
--- | --- | --- | ---
add_field($new_field) | adds a field | **$new_field** - PuzzleField object | 
field($id [, $clone = true]) | returns a field by its id. By default this function returns a clone of the field so its properties can be modified on a section by section basis, such as changing the width. Set to `false` if you want to edit the field globally. | **$id** - string, **$clone** - boolean, defaults to true| PuzzleField object

## Default fields

These are the fields that are built into the plugin that you can access from `$f`.

ID | Type | Description
--- | --- | ---
`align_text` | select | Align text. Options are `center`, `left`, and `right`.
`background_color` | select | Background color. Options are the theme colors. `white` is selected by default.
`background_image` | image | Background image
`button_color` | select | Button color. Options are the theme colors.
`button_link` | text | Button link (e.g. `http://google.com`)
`button_style` | select | Button style. Options are `solid` or `outline`.
`button_text` | text | Text for the button
`content` | editor | Content, usually used as a column field
`headline_color` | select | Headline color. Options are the theme colors plus `default`/"Default Headline Color" first.
`headline` | text | Headline, usually an option field (the headline for the entire section)
`icon` | icon | Icon
`id` | text | Section slug/id. Used for linking directly to a section.
`image` | image | Image
`layout` | select | Layout, used for features and team members. Options are `columns` and `rows`.
`main_content` | editor | Main content, usually used as an option field (the main content above the columns content)
`open_link_in_new_tab` | checkbox | Open link in a new tab
`overlay` | checkbox | Overlay background color on background image
`padding_bottom` | select | Bottom padding, usually an option field (the bottom padding on the entire section). Options are `large`, `normal`, and `no`/"None", with `normal` preselected.
`padding_top` | select | Top padding, usually an option field (the top padding on the entire section). Options are `large`, `normal`, and `no`/"None", with `normal` preselected.
`subhead` | text | Subhead, usually a column field
`tagline` | text | Tagline
`text_color_scheme` | select | Text color scheme. Options are `dark` and `light`.

## Examples

```php
/* Field modifications */
function puzzle_modify_puzzle_fields($f) {
    /* Modify fields */
    $f->field('background_color', false)
        ->remove_option('black');
    
    /* Add new fields */
    $paragraph_spacing = new PuzzleField(array(
        'name'          => __('Paragraph Spacing', 'side-projects-club'),
        'input_type'    => 'select',
        'options'       => array(
            'loose'     => 'Loose',
            'tight'     => 'Tight'
        ),
        'width'         => 6
    ));

    $f->add_field($paragraph_spacing);
}
add_action('ppb_modify_fields', 'puzzle_modify_puzzle_fields');
```