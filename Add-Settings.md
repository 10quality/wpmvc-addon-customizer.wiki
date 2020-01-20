**NOTE:** Read the [WordPress customizer objects](https://developer.wordpress.org/themes/customize-api/customizer-objects/) documentation to undestand what a [setting](https://developer.wordpress.org/themes/customize-api/customizer-objects/#settings) is.

## Add a setting

In the `app/Config/customizer.php` configuration file add a new array setting named `settings`:

```php
return [
    // Custom settings
    'settings' => [
    ],
];
```

Then the number of settings needed:

```php
return [
    // Custom settings
    'settings' => [
        'setting_id' => [
            'type' => 'theme_mod',
            'default' => #FFFFFF,
            'sanitize_callback' => 'sanitize_hex_color',
        ],
        'my_plugin[custom_css]' => [
            'type' => 'option',
            'title' => __( 'Custom CSS' ),
            'transport' => 'refresh',
            'capability' => 'edit_theme_options',
        ],
    ];
];
```
