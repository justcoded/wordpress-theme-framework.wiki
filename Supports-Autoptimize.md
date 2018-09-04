[Autoptimize](https://wordpress.org/plugins/autoptimize/) is a plugin,
which helps you to combine all stylesheets into one file and combine all javascript code with 
minification. This plugin is extremely helpful if you want to speed up your site and have better
score on Google Page Speed test. The most important part is that plugin combines not only your
theme assets. It combines all assets included on your page (even from plugins), except external links.

So it's pretty cool, however you can face a problem, that after minification your scripts stop working.
At this point developers usually set a bad rate to a plugin and leave. Let's take a closer look 
to make it works!

### Making your scripts work

Autoptimize has many hooks inside to configure or patch almost everything it does.

The most useful hooks are:

- `autoptimize_filter_js_domove`  - script patterns to be ignored by combine/minification and re-order
them to be placed _before_ combined/minified script
    - jquery.js or jquery.min.js should be the first script here!
    - also we suggest to add patterns for inline scripts which define some global variables 
    (like Contact Form 7 plugin)

- `autoptimize_filter_js_movelast` - script patterns to be ignored by combine/minification and re-order
them to be placed _after_ combined/minified script
    - add share scripts patterns here
    - add security plugins patterns here (like Wordfense plugin scripts) 

- `autoptimize_filter_js_dontmove` - script patters to leave scripts in their original places
    - Google analytics or GTM code is a good example of don't move scripts

- `autoptimize_filter_js_exclude`  - ability to patch "exclude" option, available from plugin options page

_(We never got problems with stylesheets combine, so we skipped hooks for css. You can 
find them by yourself if you want to have control over css too.)_

### Autoptimize Extension

For easy usage of js configuration hooks we made a base class, which provide simple methods to patch
javascript combine and load order. And also we placed few more extra features: 

* Autoptimize has few bugs in MultiSite mode (wrong linking of real folders). Our extension makes 
it work with a MultiSite.
* We added automatically [DNS prefetch](https://www.chromium.org/developers/design-documents/dns-prefetching) 
link tags based on your page content. 

To start using our extension you need to create a child class and overwrite methods you want to update:

**app/Supports/Autoptimize.php**
```php
<?php
namespace Boilerplate\Theme\Supports;

/**
 * Class AutoOptimize
 * AutoOptimize plugin extension which allows to add advanced configuration of this plugin.
 * Also add patches for multi-site and "/cms" folder installation
 */
class Autoptimize extends \JustCoded\WP\Framework\Supports\Autoptimize {
	/**
	 * Add scripts to be moved BEFORE autoOptimized minified script loaded
	 *
	 * @param array $scripts  scripts list.
	 *
	 * @return array
	 */
	public function js_move_first( $scripts ) {
		$scripts = array_merge( $scripts, [
			// string parts to be searched inside scripts to place scripts at the beginning. Like jQuery.
		] );

		return $scripts;
	}

	/**
	 * Add scripts to be moved AFTER autoOptimized minified script loaded
	 *
	 * @param array $scripts   scripts list.
	 *
	 * @return array
	 */
	public function js_move_last( $scripts ) {
		// add share this.
		$scripts = array_merge( $scripts, [
			// string parts to be searched inside scripts to place scripts at the end. Like sharethis.
			'sharethis.com',
		] );

		return $scripts;
	}
}
```

_Note: You can use 2 more methods `js_dontmove()` and `js_exclude()` to patch autoptimize run as well._

And after you created it you need to register it's instance inside your Theme.php

**Theme.php**
```php
<?php
namespace Boilerplate\Theme;

use Boilerplate\Theme\Supports\Autoptimize;
// ...

/**
 * Theme main entry point
 *
 * Theme setup functions, assets, post types, taxonomies declarations
 */
class Theme extends \JustCoded\WP\Framework\Theme {
	// ...
	
	/**
	 * Loads hooks for 3d-party plugins.
	 */
	public function support_plugins() {
		if ( Autoptimize::check_requirements() ) {
			Autoptimize::instance();
		}
		// ... other plugins support activation.
	}	
}
```
