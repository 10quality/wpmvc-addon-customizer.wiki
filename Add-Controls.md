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
    'controls' => [
        'setting_id' => [
            'type' => 'color',
            'label' => __( 'Custom setting' ),
            'section' => 'section_id',
        ],
        'my_plugin[custom_css]' => [
            'type' => 'text',
            'label' => __( 'Custom CSS' ),
            'section' => 'section_id',
        ],
    ];
];
```

## Special WordPress controls

`WP_Customize_Color_Control` should be used as type `color`.
```php
return [
    // Custom controls
    'controls' => [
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
    'controls' => [
        'custom_image' => [
            'type' => 'media',
            'label' => __( 'Custom media' ),
            'mime_type' => 'image',
            'section' => 'images',
        ],
    ];
];
```

`WP_Customize_Upload_Control` should be used as type `upload`.
```php
return [
    // Custom controls
    'controls' => [
        'custom_file' => [
            'type' => 'upload',
            'label' => __( 'Uploaded url' ),
            'section' => 'custom',
        ],
    ];
];
```

`WP_Customize_Cropped_Image_Control` should be used as type `cropped-image`.
```php
return [
    // Custom controls
    'controls' => [
        'custom_file' => [
            'type' => 'cropped-image',
            'label' => __( 'Image' ),
            'section' => 'section_id',
        ],
    ];
];
```

## Additional controls

The following controls are included with the Add-on:

### Separator

Adds a separation line in between controls, sample:
```php
return [
    // Custom controls
    'controls' => [
        'setting_id' => [
            'type' => 'separator',
            'section' => 'section_id',
        ],
    ];
];
```

### Heading

Adds a heading and description, sample:
```php
return [
    // Custom controls
    'controls' => [
        'setting_id' => [
            'type' => 'heading',
            'label' => __( 'Heading title' ),
            'description' => __( 'Heading description' ),
            'section' => 'section_id',
        ],
    ];
];
```
_NOTE:_ Both, the `label` and `description` are optional.

### Alert

Adds an alert message in between controls, sample:
```php
return [
    // Custom controls
    'controls' => [
        'setting_id' => [
            'type' => 'alert',
            'label' => __( 'Alert title' ),
            'description' => __( 'Alert message' ),
            'input_attrs' => [
                // Type of message alert to display
                'type' => 'warning',
            ],
            'section' => 'section_id',
        ],
    ];
];
```
_NOTE:_ Both, the `label` and `description` are optional.

#### Alert types
| Type | Description |
| --- | --- |
| `default` | Empty string will display the alert in white background. |
| `info` | Light blue background with black text color. |
| `success` | Light green background with black text color. |
| `warning` | Light yellow background with black text color. |
| `danger` | Red background with white text color. |

The coloring and other styles can be overwritten using the `input_attrs` property, sample:
```php
return [
    // Custom controls
    'controls' => [
        'setting_id' => [
            'type' => 'alert',
            'label' => __( 'Alert title' ),
            'description' => __( 'Alert message' ),
            'input_attrs' => [
                'style' => 'background:beige;color:blueviolet;padding:10px;border-radius:3px',
            ],
            'section' => 'section_id',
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
    'controls' => [
        'setting_id' => [
            'type' => 'on_off_switch',
            'label' => __( 'Switch' ),
        ],
    ];
];
```
