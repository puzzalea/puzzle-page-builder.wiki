Sections in the page builder are PuzzleSection objects.

To modify the plugin's sections, use the `ppb_modify_sections` hook.

```php
function puzzle_modify_puzzle_sections($puzzle_sections, $f) {
    // Your section modifications here
}
add_action('ppb_modify_sections', 'puzzle_modify_puzzle_sections', 10, 2);
```

`$puzzle_sections` is a PuzzleSections object which contains many PuzzleSection objects, and `$f` is a PuzzleFields object which contains many PuzzleField objects (these are used to generate the fields in a section).

For more on PuzzleField objects, their properties, and their methods, refer to [[Creating and modifying fields]].

## Creating a PuzzleSection

You can create a PuzzleSection directly inside your hook, but if you are creating multiple sections, this can quickly become a lot of code. In this example, we will `include` code in other files from inside the hook.

Add this code for your hook, where "/includes/sections/" is a path to a directory of your sections.

```php
function puzzle_modify_puzzle_sections($puzzle_sections, $f) {
    foreach (glob(get_stylesheet_directory() . '/includes/sections/*.php') as $filename) {
        include $filename;
    }
}
add_action('ppb_modify_sections', 'puzzle_modify_puzzle_sections', 10, 2);
```

Create a file in your "includes/sections/" directory and name it whatever you like (perhaps the section name, such as `one-column.php`). In this file, create a new PuzzleSection object, and then add it to the `$puzzle_sections` object so it can be used by the page builder.

```
$new_section = new PuzzleSection($args);
$puzzle_sections->add_section($new_section);
```

## Examples of Creating PuzzleSection Objects

This is how the [One Column](/puzzalea/puzzle-page-builder/wiki/One%2C-Two%2C-and-Three-Column) section is constructed. It uses premade PuzzleFields to construct the column and option sections. The widths of fields are set while constructing the PuzzleSection so they fit nicely in the page builder interface.

```php
$one_column = new PuzzleSection(array(
    'name'          => __('One Column', 'puzzle-page-builder'),
    'single_name'   => __('Column', 'puzzle-page-builder'),
    'columns_num'   => 1,
    'order'         => 10,
    'column_fields' => array(
        $f->field('content')->set_rows(10)
    ),
    'option_fields' => array(
        $f->field('headline')->set_width(6),
        $f->field('id')->set_width(6),
        $f->field('padding_top')->set_width(4),
        $f->field('padding_bottom')->set_width(4),
        $f->field('text_color_scheme')->set_width(4),
        $f->field('background_image')->set_width(6),
        $f->field('background_color')->set_width(6),
        $f->field('overlay')
    )
));

$puzzle_sections->add_section($one_column);
```

Here is how the [[Features]] section is constructed. In this example, you can see that you can create a new PuzzleField on the fly; it does not need to come from `$f` (the PuzzleFields object).

```php
$features = new PuzzleSection(array(
    'name'                  => __('Features', 'puzzle-page-builder'),
    'single_name'           => __('Feature', 'puzzle-page-builder'),
    'columns_num'           => -1,
    'admin_column_width'    => 4,
    'order'                 => 40,
    'column_fields'         => array(
        $f->field('icon'),
        $f->field('subhead'),
        $f->field('content'),
        $f->field('button_text'),
        $f->field('button_link'),
        $f->field('open_link_in_new_tab'),
        new PuzzleField(array(
            'name'          => __('Make icon into a link', 'puzzle-page-builder'),
            'id'            => 'icon_link',
            'input_type'    =>'checkbox'
        ))
    ),
    'option_fields'         => array(
        $f->field('headline')->set_width(6),
        $f->field('id')->set_width(6),
        $f->field('layout')->set_width(3),
        $f->field('padding_top')->set_width(3),
        $f->field('padding_bottom')->set_width(3),
        $f->field('text_color_scheme')->set_width(3),
        $f->field('background_image')->set_width(6),
        $f->field('background_color')->set_width(6),
        $f->field('overlay'),
        new PuzzleField(array(
            'name'          => __('Icon Color', 'puzzle-page-builder'),
            'id'            => 'icon_color',
            'input_type'    => 'select',
            'options'       => array_merge(
                $puzzle_colors->theme_colors_for_dropdown(),
                array(
                    'text-color'        => __('Text Color', 'puzzle-page-builder'),
                    'headline-color'    => __('Headline Color', 'puzzle-page-builder')
                )
            ),
            'width'         => 4
        )),
        $f->field('button_color')->set_width(4),
        $f->field('button_style')->set_width(4),
        $f->field('main_content')
    )
));

$puzzle_sections->add_section($features);
```

## PuzzleSection properties

PuzzleSection objects have many attributes and methods. You can set these properties in the array of arguments when you construct a new PuzzleSection object.

Properties | | |
--- | --- | ---
`name` | string | the user-friendly name of the section
`single_name` | string | the user-friendly name of a single column in the section
`columns_num` | integer | the number of columns. Either set a positive integer to have a fixed number of columns, set to 0 (zero) to have no columns, or set to -1 to allow the user to add unlimited columns (like Features or Accordions).
`admin_column_width` | integer | the width of the columns in the page builder, in the context of a 12 column grid. This can be set to 3 (fourth width), 4 (third width), 6 (half width), or 12 (full width). By default, this is set to 12.
`order` | integer | the order in which this section will appear in the page builder relative to other sections
`column_fields` | array | PuzzleField objects, needed for admin column fields and front-end markup
`option_fields` | array | PuzzleField objects for the option fields. Setting this variable is optional. Use if a section needs general options, such as a headline, main content, top and bottom padding, etc.

## PuzzleSection methods

Once you have a PuzzleSection object, you can call the following methods on it. Most of these methods are just used by the page builder, but you might want to be familiar with them for creating custom front-end templates.

Method | Description | Params | Returns
--- | --- | --- | ---
set_name($new_name) | set a new name | **$new_name** - string | PuzzleSection object
name() | returns the section name | | string
slug() | returns a CSS-friendly slug of the section name | | string
set_single_name( $new_single_name) | set a new name of a single column in the section | **$new_single_name** - string | PuzzleSection object
single_name() | returns the name of a single column in the section | | string
set_columns_num( $new_columns_num) | set the number of available columns in the page builder | **$new_columns_num** - integer, set to `-1` to allow to user to add unlimited columns | PuzzleSection object
columns_num() | returns the number of columns | | integer
set_admin_column_width( $new_admin_column_width) | set the width of the columns in the page builder, in the context of a 12 column grid | **$new_admin_column_width** - integer, must be 3 (1/4th width), 4 (1/3rd width), 6 (1/2 width), or 12 (full width, the default) | PuzzleSection object
admin_column_width() | returns the width of the columns in the page builder | | integer
set_order($new_order) | set the order in which this section will appear in the page builder relative to other sections | **$new_order** - integer | PuzzleSection object
order() | returns the order value | | integer
set_column_fields( $new_column_fields) | set the fields to use in the section's columns | **$new_column_fields** - an array of PuzzleField objects | PuzzleSection object
column_fields() | returns the column fields | | array
column_field($id) | return a column field by its ID | | PuzzleField object
add_column_field( $new_column_field [, $index = false]) | adds a column field to a section | **$new_column_field** - PuzzleField object, **$index** - integer, where to place the the new field in the existing array of fields; if left blank, the field will be added to the end | PuzzleSection object
remove_column_field( $field_id) | remove a column field by its ID | **$field_id** - string | PuzzleSection object
remove_column_fields( $field_ids) | remove multiple column fields by their IDs | **$field_ids** - array, a list of strings of IDs of fields to remove | PuzzleSection object
set_option_fields( $new_option_fields) | set the fields to use for general section options | **$new_option_fields** - an array of PuzzleField objects | PuzzleSection object
option_fields() | returns the option fields | | array
add_option_field( $new_option_field [, $index = false]) | adds an option field to a section | **$new_option_field** - PuzzleField object, **$index** - integer, where to place the the new field in the existing array of fields; if left blank, the field will be added to the end | PuzzleSection object
remove_option_field( $field_id) | remove an option field by its ID | **$field_id** - string | PuzzleSection object
remove_option_fields( $field_ids) | remove multiple option fields by their IDs | **$field_ids** - array, a list of strings of IDs of fields to remove | PuzzleSection object

## Examples of Modifying PuzzleSection Objects

In this example, we're going to add a checkbox to the Two Column section for vertically centering columns, and we'll remove the overlay background color on background image option.

```php
/* Create new field */
$vertical_center = new PuzzleField(array(
    'name'          => __('Vertically center columns'),
    'id'            => 'vertical_center',
    'input_type'    => 'checkbox'
));

/* Modify the page builder's existing section */
$two_column = $puzzle_sections->section('two-column');

$two_column->add_option_field($vertical_center, 6)
    ->remove_option_field('overlay');
```

In this example, we'll add a width field to the One Column section, add more fields to the column itself including a background color field but add a "none" option, and completely replace the One Column option fields and column fields. It's recommended that if you are making a lot of modifications to a PuzzleSection that you just replace the option/column fields with the specific fields you want, instead of calling `add_column_field`, `remove_column_field`, etc. multiple times, so it's easier to keep track of the state of your section edits.

```php
/* Create new fields */
$width = new PuzzleField(array(
    'name'          => __('Width'),
    'input_type'    => 'select',
    'options'       => array(
        'full'      => 'Full Width',
        'medium'    => 'Medium',
        'narrow'    => 'Narrow'
    )
));

$align_items = new PuzzleField(array(
    'name'          => __('Position Content'),
    'id'            => 'align_items',
    'input_type'    => 'select',
    'options'       => array(
        'left'      => 'Left',
        'center'    => 'Center',
        'right'     => 'Right'
    ),
    'selected'      => 'center'
));

/* Modify the page builder's existing section */
$one_column = $puzzle_sections->section('one-column')
    ->set_column_fields(array(
        $width->set_width(4),
        $f->field('text_color_scheme')->set_width(4),
        $f->field('background_color')
            ->add_option('', 'None', 0)
            ->set_width(4),
        $f->field('content')->set_rows(10)
    ))
    ->set_option_fields(array(
        $f->field('headline')->set_width(6),
        $f->field('id')->set_width(6),
        $align_items->set_width(3),
        $f->field('padding_top')->set_width(3),
        $f->field('padding_bottom')->set_width(3),
        $f->field('text_color_scheme')->set_width(3),
        $f->field('background_image')->set_width(6),
        $f->field('background_color')->set_width(6)
    ));
```

Once you override the templates, you can do whatever you like with the values from your new fields (see [[Creating and modifying section templates]]).

## PuzzleSections methods

In the `ppb_modify_sections` hook, `$puzzle_sections` is a PuzzleSections object which serves as a container for many PuzzleSection objects.

Method | Description | Params | Returns
--- | --- | --- | ---
sections() | returns the page builder sections | | array
add_section($new_section) | add a section | **$new_section** - PuzzleSection object | 
section($slug) | returns a section by its slug | **$slug** - string | PuzzleSection object
remove_section($slug) | remove a section by its slug | **$slug** - string | 
remove_sections($slugs) | remove multiple sections by their slugs | **$slugs** - array, a list of slugs of sections to remove | 
keep_sections($slugs) | keeps only white-listed sections by their slugs | **$slugs** - array, a list of slugs of sections to remove | 
reset_sections() | removes all sections | | 

For example, if you want to create all of your own custom sections and just keep a couple from the plugin, add this to your `puzzle_config.php`:

```php
/* Section modifications */
function puzzle_modify_puzzle_sections($puzzle_sections, $f) {
    $puzzle_sections->keep_sections(array('one-column', 'two-column'));
    
    foreach (glob(get_stylesheet_directory() . '/includes/sections/*.php') as $filename) {
        include $filename;
    }
}
add_action('ppb_modify_sections', 'puzzle_modify_puzzle_sections', 10, 2);
```

Then create your custom sections in the `includes/sections` directory in your theme.