[FakerPress](https://wordpress.org/plugins/fakerpress/) is a plugin,
which helps you to generate fake content. Whenever you create a new Theme you will always need to create custom data to test whether your functionality is working or not. 

This is extension that makes it possible to generate fake content for ACF and JCF custom fields (repeater, flexible content)

## Usage

### Step 1: Install and activate [FakerPress](https://wordpress.org/plugins/fakerpress/) plugin

1. Upload the fakerpress plugin folder to your /wp-content/plugins/ directory or via composer
`composer wpackagist-plugin/fakerpress`
2. Activate the plugin through the \’Plugins\’ menu in WordPress.
3. Done!

### Step 2: Create an instance FakerContent and faker method with fake data. 

Inside your `Post_Type` class create `faker` method and create an instance of `FakerContent`.

**Post_Type\Employee.php**
```php
<?php
...

public function faker() {
    $faker = \JustCoded\WP\Framework\Supports\FakerContent::instance();
}
```

After creating the method faker and create an instance FakerContent. You need to create an array with fake data for custom fields using methods for generating fake content:

**Generate text**
```php
$faker->text( $max_chars );
```
* **`$max_chars="..."`** - Max chars for generate text ( Default: 200 )

**Generate words**
```php
$faker->words( $chars );
```
* **`$chars="..."`** - Chars for generate words ( Default: 3 )

**Generate attachment image**
```php
$faker->attachment_generated( $width, $height, $type );
```
* **`$width="..."`** - Attachment width ( Default: 1100 )
* **`$height="..."`** - Attachment height ( Default: 800 )
* **`$type="..."`** - Attachment type id|url ( Default: id )

**Generate number**
```php
$faker->number();
```

**Generate date**
```php
$faker->date( $format );
```
* **`$format="..."`** - Date format ( Default: Y-m-d )

**Generate timezone**
```php
$faker->timezone();
```

**Generate person name (First name and Last name)**
```php
$faker->person();
```

**Generate company name**
```php
$faker->company();
```

**Generate email address**
```php
$faker->email();
```

**Generate domain name**
```php
$faker->domain();
```
**Generate IP address**
```php
$faker->ip();
```

**For generation fake flexible content used method `flexible_content`**
```php
$faker->flexible_content( $array );
```
* **`$array="..."`** - Array with data for flexible content

**For generation fake repeater fields used method `repeater`**
```php
$faker->repeater( $array );
```
* **`$array="..."`** - Array with data for repeater fields

**Faker array example:**

```php
<?php
...
public function faker() {
	$faker = \JustCoded\WP\Framework\Supports\FakerContent::instance();

	return [
                // Generate fake content for Post Title.
		'post_title'          => $faker->words( 2 ),
                // Generate fake content for Post Content.
		'post_content'        => $faker->text( 500 ),
                // Generate fake feature image for post.
		'post_featured_image' => $faker->attachment_generated( 1280, 920 ),
                // Generate fake content for custom field.
                'subtitle_field'      => $faker->words( 2 ),
                // Generate fake content for flexible content where field group 'field_group_name_flexible'.
		'field_group_name_flexible' => $faker->flexible_content(
		[
                        // Generate fake content for layout 'name_layout' flexible content.
			'name_layout' => [
				[
					'text_field'         => $faker->text( 500 ),
					'image_field'        => $faker->attachment_generated( 1500, 750 ),
					'words_field'        => $faker->words( 5 ),
					'number_field'       => $faker->number(),
					'date_field'         => $faker->date(),
					'timezone_field'     => $faker->timezone(),
					'person_name_field'  => $faker->person(),
					'company_name_field' => $faker->company(),
					'email_field'        => $faker->email(),
					'domain_name_field'  => $faker->domain(),
					'ip_address_field'   => $faker->ip(),
				],
				[
					'text_field'         => $faker->text( 500 ),
					'image_field'        => $faker->attachment_generated( 480, 240 ),
					'words_field'        => $faker->words( 5 ),
					'number_field'       => $faker->number(),
					'date_field'         => $faker->date(),
					'timezone_field'     => $faker->timezone(),
					'person_name_field'  => $faker->person(),
					'company_name_field' => $faker->company(),
					'email_field'        => $faker->email(),
					'domain_name_field'  => $faker->domain(),
					'ip_address_field'   => $faker->ip(),
				],
			],
		]
		),
                // Generate fake content for repeater fields where field group 'field_group_name_repeater'.
		'field_group_name_repeater' => $faker->repeater(
			[
				[
					'link'        => $faker->domain(),
					'image_field' => $faker->attachment_generated( 480, 240 ),
				],
				[
					'link'        => $faker->domain(),
					'image_field' => $faker->attachment_generated( 480, 240 ),
				],
				[
					'link'        => $faker->domain(),
					'image_field' => $faker->attachment_generated( 480, 240 ),
				],
			]
		),
	];
}
```

### Step 3: Run generation fake content:
From the FakerPress plugin menu, click the 'Posts' and configure settings. Select Post Type where you add `faker` method and press button 'Generate'.