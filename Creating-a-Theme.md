## Object-oriented code

The theme will be build using Object-Oriented code. So if you are new to this style of coding we want to
explain that it has a lot of advantages over old procedural code style. A lot of WordPress developers
are already using these principles to build their themes and plugins. All modern PHP frameworks is build 
over object-oriented code. All high-level programming languages are also written with classes (.Net, Java, etc.)

If you are new to OOP in WordPress we recommend to read some articles about it first:
- [WPMUDEV](https://premium.wpmudev.org/blog/advanced-wordpress-development-introduction-to-oop/)
- [Envato Tuts+](https://code.tutsplus.com/series/object-oriented-programming-in-wordpress--cms-699)
- [WP Engine](https://wpengine.com/resources/ultimate-guide-object-oriented-php-wordpress-developer/)

**Object-oriented architecture** (based on [SOLID](https://en.wikipedia.org/wiki/SOLID_(object-oriented_design))):

- One PHP source file per class definition
- One class should represent one feature or component (however can include other classes if needed)
- Group class files in folder by logic meaning (Post type, Model, Taxonomy, etc.)
- Use namespaces to keep class names clean
- We follow WordPress Coding Standards for class naming, however we follow PSR-2 standard in file naming
(because it's easier to read/navigate component names as file names) 

**Classes structure principles**

- If your class registers any hooks - it should implement Singleton design pattern _(to be able to remove hook if necessary)_
- All hooks should be registered in class construct method and take public method of current object as a callback parameter
- Hooks registration is activated by creating a class instance somewhere in the code

Hooks registration object-oriented example:

```php
<?php
namespace MyVendor\MyPackage\Admin;

use JustCoded\WP\Framework\Objects\Singleton;

class Hello_World_Page {
	use Singleton;

	protected function __construct() {
		add_action( 'admin_menu', array($this,'admin_menu') );
	}

	public function admin_menu() {
		add_options_page( 'My Options', 'My Options', 'manage_options', 'my-feature', array($this, 'render_page') );
	}
	
	public function render_page() {
		echo 'Hello World!';
	}
}

// create an instance and run hooks registration.
Hello_World_Page::instance();

```

## Creating a theme from a Boilerplate

You can find theme build example here: https://github.com/justcoded/wordpress-theme-boilerplate. This theme
is fully working, has example of most features of current framework. It has full documentation explaining all
aspects of file structure and how all things works together. We strongly recommend to use it if you are new to
this framework.

As a part of [WordPress Starter](https://github.com/justcoded/wordpress-starter) we have custom composer commands, which 
generates a theme with a custom name, namespace and textdomain.

## Creating a theme from scratch

### Step 1: Creating standard WordPress files

Minimal requirement for a  theme is 3 files:

* style.css
* index.php
* functions.php

Also our code won't work without Theme Framework plugin, so we need to be sure it's loaded. Copy 
`requirements.php` file from plugin folder to your theme.

Let's create them

**style.css**
```css
/*
Theme Name: Foo Theme
Author: BarCompany
Description: My very own theme.
Version: 1.0
License: GNU General Public License v2 or later
License URI: http://www.gnu.org/licenses/gpl-2.0.html
Text Domain: mytheme
*/
```

**index.php**
```php
<?php
    echo 'Our new theme.';
``` 

**functions.php**
```php
<?php
require_once get_template_directory() . '/requirements.php';
if ( ! Just_Theme_Framework_Checker::single()->check_requirements() ) {
	// terminate if titan plugin is not activated.
	return;
}
```

also we can copy some templates from `twentyseventeen` or `underscore` theme.

### Step 2: Register Autoload

PHP has a feature to autoload files if you try to access non-registered class name. We will use it inside 
our theme. It's called [spl autoload](http://php.net/manual/en/language.oop5.autoload.php).

Of course we won't write a lot of code, because it's already exists inside the framework. We just need to
register our namespace and directory source. 

Let's agree that we will add our own classes inside the `/app/` folder inside our theme and call namespace
as `BarCompany\Theme` (accourding to PSR-2 standard: {Vendor}\{Package}).

Inside **functions.php**:
```php
<?php
require_once get_template_directory() . '/requirements.php';
if ( ! Just_Theme_Framework_Checker::single()->check_requirements() ) {
	// terminate if titan plugin is not activated.
	return;
}

new \JustCoded\WP\Framework\Autoload( 'BarCompany\Theme', get_template_directory() . '/app' );
```

Now we don't need to write `include()` statements for any classes we will create inside `/app/` folder.


### Step 3: Theme setup hooks

As we mentioned we use object-oriented code. And a framework is a collection of base classes to use inside
a theme. The very first one is a `Theme` class.

**app/Theme.php**

```php
<?php
namespace BarCompany\Theme;

/**
 * Theme main entry point
 *
 * Theme setup functions, assets, post types, taxonomies declarations
 */
class Theme extends \JustCoded\WP\Framework\Theme { // have to extends from base class.
	/**
	 * Register styles and scripts
	 *
	 * Called on 'wp_enqueue_scripts'
	 */
	public function register_assets() {
		// Stylesheets.
		$this->register_assets_css( array(
			'styles.css',
		) );

		// Scripts.
		$this->register_assets_scripts( array(
			'jquery.main.js',
		), array( 'jquery' ) );

		if ( is_singular() && comments_open() && get_option( 'thread_comments' ) ) {
			wp_enqueue_script( 'comment-reply' );
		}
	}
}
```

Now we need to create an instance of our Theme class to load it:
Inside **functions.php**:
```php
<?php
require_once get_template_directory() . '/requirements.php';
if ( ! Just_Theme_Framework_Checker::single()->check_requirements() ) {
	// terminate if titan plugin is not activated.
	return;
}

new \JustCoded\WP\Framework\Autoload( 'BarCompany\Theme', get_template_directory() . '/app' );
$theme    = \BarCompany\Theme\Theme::instance();
```

That's it! Our theme should work and Theme base class registered a lot of hooks optimizing and configuring
your WordPress. Now you can overwrite some properties or methods to re-configure it:

**app/Theme.php**

```php
<?php
namespace BarCompany\Theme;

class Theme extends \JustCoded\WP\Framework\Theme { // have to extends from base class.
	public $post_formats = array(
		'image',
		'video',
	);    
    
	/**
	 * Register theme sidebars
	 *
	 * Called on 'widgets_init'
	 */
	public function register_sidebars() {
		register_sidebar( array(
			'name'          => esc_html__( 'Sidebar', 'boilerplate' ),
			'id'            => 'sidebar-1',
			'description'   => '',
			'before_widget' => '<aside id="%1$s" class="widget %2$s">',
			'after_widget'  => '</aside>',
			'before_title'  => '<h2 class="widget-title">',
			'after_title'   => '</h2>',
		) );
	}
	
	// ...
}
```

Read full documentation for [Theme component](Component-Theme) to know what you can configure.

### Step 4: Register Post Types and Taxonomies

If you need custom Post Types or Taxonomies, you can defined them by creating a simple classes. 

* [Creating Post Types](Component-Post_Type)
* [Creating Taxonomies](Component-Taxonomy)

### Step 5: Create templates

Of course you can use standard templates to build the whole site, but by default we enable Views system.

View system consists of 2 components:

* [Advanced Template Heirarchy](Component-Template-Hierarchy)
* [Layouts, template inheritance](Component-View)
