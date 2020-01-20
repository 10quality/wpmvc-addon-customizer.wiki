**NOTE:** Read the [WordPress customizer objects](https://developer.wordpress.org/themes/customize-api/customizer-objects/) documentation to undestand what a [control](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) is.

## Add a control

In the `app/Config/customizer.php` configuration file add a new array setting named `controls`:

```php
return [
    // Custom controls
    'controls' => [
    ],
];
```

Then the number of controls needed:

```php
return [
    // Custom controls
    'settings' => [
        'setting_id' => [
            'type' => 'color',
            'label' => __( 'Custom setting' ),
            'section' => 'section_id',
        ],
        'my_plugin[custom_css]' => [
            'type' => 'text',
            'title' => __( 'Custom CSS' ),
            'description' => __( 'Description here' ),
        ],
    ];
];
```

## Special controls

`WP_Customize_Color_Control` should be used as type `color`.
```php
return [
    // Custom controls
    'settings' => [
        'custom_color' => [
            'type' => 'color',
            'label' => __( 'Custom color' ),
            'section' => 'colors',
        ],
    ];
];
```

`WP_Customize_Media_Control` should be used as type `media`.
```php
return [
    // Custom controls
    'settings' => [
        'custom_image' => [
            'type' => 'media',
            'label' => __( 'Custom media' ),
            'mime_type' => 'image',
        ],
    ];
];
```

`WP_Customize_Upload_Control` should be used as type `upload`.
```php
return [
    // Custom controls
    'settings' => [
        'custom_file' => [
            'type' => 'upload',
            'label' => __( 'Uploaded url' ),
        ],
    ];
];
```

`WP_Customize_Cropped_Image_Control` should be used as type `cropped-image`.
```php
return [
    // Custom controls
    'settings' => [
        'custom_file' => [
            'type' => 'cropped-image',
            'label' => __( 'Image' ),
        ],
    ];
];
```

## Custom controls

Use filter hook `wpmvc_addon_customizer_controls`to register custom control classes, for example:

```php
add_filter( 'wpmvc_addon_customizer_controls', function( $controls ) {
    $controls['on_off_switch'] = Custom_On_Off_Switch_Control::class;
    return $controls;
} );
```

Then use the custom control like in the following sample:
```php
return [
    // Custom controls
    'settings' => [
        'setting_id' => [
            'type' => 'on_off_switch',
            'label' => __( 'Switch' ),
        ],
    ];
];
```
