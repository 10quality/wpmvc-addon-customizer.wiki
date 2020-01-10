Rendering configuration into CSS styles has never been easier.

In the `app/Config/customizer.php` configuration file add a new array setting named `rendering`:

```php
return [
    // CSS rendering
    'rendering' => [
    ];
];
```

Then add number of css rules needed:

```php
return [
    // Custom panels
    'rendering' => [
        'setting_id' => [
            'default' => false,
            'selectors' => [
                'h1.blog-title' => [
                    'padding-top: %spx;',
                    'display: block;',
                ],
                'div.with-padding' => [
                    'padding-top: %spx;',
                ],
            ],
        ],
        'my_plugin[color]' => [
            'default' => #FFFFFF,
            'selectors' => [
                'body' => [
                    'background-color: %spx !important;',
                ],
            ],
        ],
    ];
];
```

Take notice that rendering is defined based on setting IDS. Each setting should contain at least the `selectors` property.

## Default

The default replaces an empty value. If the default is set to `false` and the setting value is empty, the rendering will not be applied.

## CSS mapping

Taking a closer look, defining the rendering is quite easy.

For example, if we want to change the width percentage of div, the CSS should be:

```css
div.class {
    width: 50%;
}
```

In the example above, `50` is the setting value. We use the wildcard `%s` to indicate where in our style lines should the value be placed:

```php
return [
    // Custom panels
    'rendering' => [
        'setting_id' => [
            'default' => false,
            'selectors' => [
                'div.class' => [
                    'width: %s%%;',
                ],
            ],
        ],
    ];
];
```

## Resolution Breakpoint

If the setting is a numeric value. It can be used as a screen resolution breakpoint for responsiveness. For example:

```php
return [
    // Custom panels
    'rendering' => [
        'setting_id' => [
            'default' => false,
            'breakpoint' => true,
            'selectors' => [
                'desktop-only' => [
                    'display: none;',
                ],
            ],
        ],
    ];
];
```