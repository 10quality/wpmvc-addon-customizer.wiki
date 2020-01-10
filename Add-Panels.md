**NOTE:** Read about [WordPress customizer objects](https://developer.wordpress.org/themes/customize-api/customizer-objects/) documentation what a [panel](https://developer.wordpress.org/themes/customize-api/customizer-objects/#panels) is.

## Add a panel

In the `app/Config/customizer.php` configuration file add a new array setting named `panels`:

```php
return [
    // Custom panels
    'panels' => [
    ];
];
```

Then the number of panels needed:

```php
return [
    // Custom panels
    'panels' => [
        'menus' => [
            'title' => __( 'Menus' ),
            'description' => __( '<p>Description</p>' ),
            'priority' => 160,
        ],
        'tabs' => [
            'title' => __( 'tavs' ),
            'description' => __( '<p>Tabs</p>' ),
            'priority' => 161,
        ],
    ];
];
```
