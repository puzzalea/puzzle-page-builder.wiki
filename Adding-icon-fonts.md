![Icon library popup](https://s3-us-west-2.amazonaws.com/puzzle-page-builder-wiki/features-icon-library.jpg)

Puzzle Page Builder's icon library allows users to search for and choose icons for their content in an easy to use interface. By default the only section with icons is the [[Features]] section, and the plugin comes with the full [Font Awesome](http://fontawesome.io/) and the [Elegant Icon Font](https://www.elegantthemes.com/blog/resources/elegant-icon-font) sets. You can also add other icon fonts and even your own icon fonts (which you can create using services like [Icomoon](https://icomoon.io/).

After you've added your icon font and necessary CSS to your theme, make sure your icon font's CSS is enqueued on the admin side. You can add this code to your functions.php:

```php
function my_admin_styles() {
    wp_enqueue_style('my-icon-font-style', get_template_directory_uri() . '/css/my-icons.css');
}
add_action('admin_print_styles', 'my_admin_styles');
```

This will enqueue a stylesheet called `my-icons.css` from your `css` directory in your theme.

Next, in your `puzzle_config.php` file, make sure you have the `ppb_modify_icon_libraries` hook:

```php
function puzzle_modify_puzzle_icon_libraries($libraries) {
    // Your icon library modifications here
}
add_action('ppb_modify_icon_libraries', 'puzzle_modify_puzzle_icon_libraries');
```

You can either place the code to activate your icon font directly in the hook or `include` it from another file. If you have a lot of icons, you may want to place that code in another file. In this example, we'll `include` it.

```php
function puzzle_modify_puzzle_icon_libraries($libraries) {
    foreach (glob(get_stylesheet_directory() . '/includes/icon_libraries/*.php') as $filename) {
        include $filename;
    }
}
add_action('ppb_modify_icon_libraries', 'puzzle_modify_puzzle_icon_libraries');
```

In your `includes/icon_libraries` directory in your theme, create a file that will contain the construction for your icon library. You'll create a new `PuzzleIconLibrary` object and add it to the `$libraries` object (a PuzzleIconLibraries instance) which was passed into your hook.

```php
$font_awesome = new PuzzleIconLibrary(array(
    'name'          => 'Font Awesome',
    'example_icon'  => 'font-awesome',
    'icon_class'    => 'fa',
    'prefix'        => 'fa-',
    'order'         => 10,
    'icons'         => array('500px', 'adjust', 'adn', 'align-center', 'align-justify', /* etc. */)
));

$libraries->add_library($font_awesome);
```

That's all you need to add your own icons to Puzzle Page Builder.

When a user selects and saves your icon, the information that is saved is a string of the full class name (e.g. 'fa fa-gavel').

## PuzzleIconLibrary properties

You can set these properties in the array of arguments when you construct a new PuzzleIconLibrary object.

Properties | | |
--- | --- | ---
`name` | String | The name of your icon font
`example_icon` | String | The name of the example icon. Default is the first icon in the library.
`icon_class` | String | The icon CSS class, such as how 'fa' is applied to all Font Awesome icons. You can leave this blank if not applicable.
`prefix` | String | The icon CSS prefix, such as how 'fa-' prefixes all individual Font Awesome icon classes. You can leave this blank if not applicable.
`postfix` | String | The icon CSS postfix, not required.
`order` | Integer | The order in which this library will appear in the page builder relative to other libraries
`icons` | Array | An array of strings listing the CSS classes of all your icons, minus any prefix/postfix.

## PuzzleIconLibraries methods

In the `ppb_modify_icon_libraries` hook, `$libraries` is a PuzzleIconLibraries object which serves as a container for many PuzzleIconLibrary objects to use in the page builder. As well as adding your own icon fonts by calling `$libraries->add_library($your_icon_font)`, you can further customize the icon library experience.

Method | Description | Params | Returns
--- | --- | --- | ---
`libraries()` | Returns the icon libraries | | array
`add_library( $new_library)` | Adds an icon library | **$new_library** - PuzzleIconLibrary object | 
`library($slug)` | Returns an icon library by its slug, which is the the name downcased with spaces replaced with dashes (e.g. Font Awesome is 'font-awesome', Elegant Icons is 'elegant-icons') | **$slug** - string | PuzzleIconLibrary object
`remove_library( $slug)` | Remove an icon library by its slug | **$slug** - string |
`remove_libraries( $slugs)` | Remove multiple icon libraries by their slugs | **$slugs** - array | 
`set_default_icon( $new_icon)` | Sets the default icon to be used in the page builder. This needs to be the full string of classes to display the icon. By default this is 'ei ei-star-alt' (a star outline from Elegant Icons). | **$new_icon** - string | 
`default_icon()` | Returns the default icon | | string
`set_choice_none( $boolean)` | Set if a "no icon" choice is available in the icon library. By default this is false (users must choose an icon). | **$boolean** - boolean | 
`has_choice_none()` | Returns if the "no icon" choice is available | | boolean

## Examples

```php
/*
 * Icon library modifications
 * This will only take effect if the icon library is active.
 */
function puzzle_modify_puzzle_icon_libraries($libraries) {
    /* Remove libraries by their slugs */
    $libraries->remove_library('font-awesome');
    $libraries->remove_libraries(array('font-awesome', 'elegant-icons'));

    /*
     * Set default icon in page builder
     * Default is 'ei ei-star-alt'
     */
    $libraries->set_default_icon('ei ei-star-alt');

    /*
     * Add a "no icon" choice to Icon Library
     * Default is false, users do not have a "no icon" choice
     */
    $libraries->set_choice_none(false);
    
    /* Add new libraries */
    foreach (glob(get_stylesheet_directory() . '/includes/icon_libraries/*.php') as $filename) {
        include $filename;
    }
}
add_action('ppb_modify_icon_libraries', 'puzzle_modify_puzzle_icon_libraries');
```