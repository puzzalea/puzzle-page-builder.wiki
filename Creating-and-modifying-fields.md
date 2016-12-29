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

These properties are used for all field types. For field-type-specific properties and methods

## PuzzleField Types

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

### Icon

Prompts the user to choose an icon from the icon library.

```php
$icon = new PuzzleField(array(
    'name'          => __('Icon'),
    'input_type'    => 'icon'
));
```

### Image

Generates an image thumbnail with buttons to select/remove the image.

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

### Text
```php
$headline = new PuzzleField(array(
    'name'          => __('Headline'),
    'input_type'    => 'text',
    'save_as'       => 'h2'
));
```

### Textarea
```php
$content = new PuzzleField(array(
    'name'          => __('Content'),
    'input_type'    => 'textarea',
    'rows'          => 5,
    'save_as'       => 'content'
));
```