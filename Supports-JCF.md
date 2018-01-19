[Just Custom Fields](https://wordpress.org/plugins/just-custom-fields/) is a plugin to create custom fields
for Pages, Posts, Custom Post Types and Taxonomy terms.

This simple extension moves config file to `{theme}/config/just-custom-fields.json`. It helps to better 
organize configuration files inside a theme.

To enable this feature you need to create an instance of feature class:

```php
<?php
\JustCoded\WP\Framework\Supports\Just_Custom_Fields::instance();
```