Sections in the page builder are PuzzleSection objects.

To modify the plugin's sections, use the `ppb_modify_sections` hook.

```php
function puzzle_modify_puzzle_sections($puzzle_sections, $f) {
    // Your section modifications here
}
add_action('ppb_modify_sections', 'puzzle_modify_puzzle_sections', 10, 2);
```

`$puzzle_sections` is a PuzzleSections object which contains many PuzzleSection objects, and `$f` is a PuzzleFields object which contains many PuzzleField objects (these are used to generate the fields in a section).