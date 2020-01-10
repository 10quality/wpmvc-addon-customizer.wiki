**NOTE:** Read the [WordPress customizer objects](https://developer.wordpress.org/themes/customize-api/customizer-objects/) documentation to undestand what a [section](https://developer.wordpress.org/themes/customize-api/customizer-objects/#sections) is.

## Add a section

In the `app/Config/customizer.php` configuration file add a new array setting named `sections`:

```php
return [
    // Custom sections
    'sections' => [
    ];
];
```

Then the number of sections needed:

```php
return [
    // Custom sections
    'sections' => [
        'section_id' => [
            'title' => __( 'Custom Section' ),
            'description' => __( 'Description here' ),
            'panel' => 'panel_id',
            'priority' => 160,
        ],
        'custom_css' => [
            'title' => __( 'Custom CSS' ),
            'priority' => 205,
            'capability' => 'edit_theme_options',
        ],
    ];
];
```
