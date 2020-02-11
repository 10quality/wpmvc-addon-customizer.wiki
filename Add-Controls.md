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

## Available control types

| Type | Origin | Description | Documentation |
| --- | --- | --- | --- |
| `text` | _WordPress_ | Text HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `hidden` | _WordPress_ | Hidden HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `number` | _WordPress_ | Number HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `range` | _WordPress_ | Number HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `url` | _WordPress_ | URL HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `tel` | _WordPress_ | Telephone HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `email` | _WordPress_ | Email HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `search` | _WordPress_ | Search HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `time` | _WordPress_ | Time HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `date` | _WordPress_ | Date HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `datetime` | _WordPress_ | Datetime HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `week` | _WordPress_ | Week HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `checkbox` | _WordPress_ | Checkbox HTML inputs. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `radio` | _WordPress_ | Redio group HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `textarea` | _WordPress_ | Textarea HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `select` | _WordPress_ | Select HTML input. | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `dropdown-pages` | _WordPress_ | Pages dropdown (select). | [Link](https://developer.wordpress.org/themes/customize-api/customizer-objects/#controls) |
| `color` | _WordPress_ | Color picker. | [Link](https://github.com/10quality/wpmvc-addon-customizer/wiki/Add-Controls#special-wordpress-controls) |
| `media` | _WordPress_ | Media uploader caller (new uploads or select from library). | [Link](https://github.com/10quality/wpmvc-addon-customizer/wiki/Add-Controls#special-wordpress-controls) |
| `cropped-image` | _WordPress_ | Media uploader caller (new uploads or select from library) with cropping tool. | [Link](https://github.com/10quality/wpmvc-addon-customizer/wiki/Add-Controls#special-wordpress-controls) |
| `upload` | _WordPress_ | Upload tool, returns an url value. | [Link](https://github.com/10quality/wpmvc-addon-customizer/wiki/Add-Controls#special-wordpress-controls) |
| `separator` | _Add-on_ | Separator line in between controls. | [Link](https://github.com/10quality/wpmvc-addon-customizer/wiki/Add-Controls#separator) |
| `heading` | _Add-on_ | Heading title and description. | [Link](https://github.com/10quality/wpmvc-addon-customizer/wiki/Add-Controls#heading) |
| `alert` | _Add-on_ | Alert message box. | [Link](https://github.com/10quality/wpmvc-addon-customizer/wiki/Add-Controls#alert) |
| `switch` | _Add-on_ | On/Off switch. | [Link](https://github.com/10quality/wpmvc-addon-customizer/wiki/Add-Controls#switch) |
| `choose` | _Add-on_ | Option choose. | [Link](https://github.com/10quality/wpmvc-addon-customizer/wiki/Add-Controls#choose) |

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
![Separator control](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-wordpress-customizer-separator-control.jpg)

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
![Heading control](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-wordpress-customizer-heading-control.jpg)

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
![Alert control](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-wordpress-customizer-alert-control.jpg)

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

### Switch
![Switch control](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-wordpress-customizer-switch-control.jpg)

Adds On/Off switch control, sample:
```php
return [
    // Custom controls
    'controls' => [
        'setting_id' => [
            'type' => 'switch',
            'label' => __( 'Header' ),
            'description' => __( 'Enable or disable header.' ),
            'section' => 'section_id',
        ],
    ];
];
```

To turn the switch **ON** by default, set the default to `yes` in the setting attributes, sample:
```php
return [
    'settings' => [
        'switch_setting_id' => [
            'default' => 'yes',
        ],
    ],
];
```

### Choose
![Choose control](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-wordpress-customizer-choose-control.jpg)

Choose control sample:
```php
return [
    // Custom controls
    'controls' => [
        'setting_id' => [
            'type' => 'choose',
            'label' => __( 'Layout' ),
            'description' => __( 'Based on custom images.' ),
            'choices' => [
                'left'  => assets_url( 'img/layout-left.png', __DIR__ ),
                'center'  => assets_url( 'img/layout-center.png', __DIR__ ),
                'right'  => assets_url( 'img/layout-right.png', __DIR__ ),
            ],
            'input_attrs' => [
                'style' => 'background: #b5b5b5;',
            ],
            'section' => 'section_id',
        ],
    ];
];
```

#### Adding a title

You can opt to add an HTML title attribute to display a description when the mouse is hovering the option, sample:
```php
return [
    // Custom controls
    'controls' => [
        'setting_id' => [
            'type' => 'choose',
            'label' => __( 'Layout' ),
            'choices' => [
                'left'  => [
                    'title' => __( 'With left sidebar' ),
                    'value' => assets_url( 'img/layout-left.png', __DIR__ )
                ],
                'center'  => [
                    'title' => __( 'Without sidebar' ),
                    'value' => assets_url( 'img/layout-center.png', __DIR__ )
                ],
                'right'  => [
                    'title' => __( 'With right sidebar' ),
                    'value' => assets_url( 'img/layout-right.png', __DIR__ )
                ],
            ],
            'section' => 'section_id',
        ],
    ];
];
```

#### Using dashicons
![Choose control with dashicons](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-wordpress-customizer-choose-control-dashicons.jpg)

You can opt to use [Dashicons](https://developer.wordpress.org/resource/dashicons/#media-spreadsheet) as choices, sample:
```php
return [
    // Custom controls
    'controls' => [
        'setting_id' => [
            'type' => 'choose',
            'label' => __( 'Dashicons' ),
            'choices' => [
                'globe1'  => 'dashicons-admin-site',
                'globe2'  => 'dashicons-admin-site-alt',
                'globe3'  => 'dashicons-admin-site-alt2',
                'globe4'  => 'dashicons-admin-site-alt',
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
