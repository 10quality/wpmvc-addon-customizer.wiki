To install, run the following composer command:

```bash
composer require 10quality/wpmvc-addon-customizer
```

This will download the add-on files to your project.

## Setup

In your `app/Config/app.php` configuration file add the following add-on to the list:

```php
    'addons' => [
        'WPMVC\Addons\Customizer\CustomizerAddon',
    ],
```

Create a new configuration file called `app/Config/customizer.php` and add the following content inside:

```php
<?php

/**
 * Customizer configuration file.
 */
return [
];
```

**Customizer configuration**: This file will be your project's customizer configuration.