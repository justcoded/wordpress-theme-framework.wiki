[Just Responsove Images](https://wordpress.org/plugins/just-responsive-images/) ([github docs](https://github.com/justcoded/just-responsive-images))
 is a plugin to make your images on your site true responsive with retina support.

This simple extension registers configuration hook to load plugin settings from
 `{theme}/config/just-responsive-images.json` file.

To enable this feature you need to create an instance of feature class:

```php
<?php
\JustCoded\WP\Framework\Supports\Just_Responsive_Images::instance();
```