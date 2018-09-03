```diff
- Page is under construction
- Missing links!
```

[Autoptimize](https://wordpress.org/plugins/) is a plugin,
which helps you to combine all stylesheets into one file and combine all javascript code with 
minification. This plugin is extremely helpful if you want to speed up your site and have better
score on Google Page Speed test. The most important part is that this plugin combines not only your
theme assets. It combines all assets included on your page (even from plugins), except external links.

So it's pretty cool, however you can face a problem, that after minification your scripts stop working.
At this point developers usually set a bad rate to a plugin and leave. Let's take a closer look 
to make it works!

### Making your scripts work

Autoptimize has many hooks inside to configure or patch almost everything it does.

The most useful hooks are:

- `autoptimize_filter_js_domove`  - script patterns to be ignored by combine/minification and re-order
them to be placed _before_ combined/minified script
- - jquery.js or jquery.min.js should be the first script here!
- - also we suggest to add patterns for inline scripts which define some global variables (like Contact Form 7 plugin)
- `autoptimize_filter_js_movelast` - script patterns to be ignored by combine/minification and re-order
them to be placed _after_ combined/minified script
- - add share scripts patterns here
- - add security plugins patterns here (like Wordfense plugin scripts) 
- `autoptimize_filter_js_dontmove` - script patters to leave scripts in their original places
- - Google analytics or GTM code is a good example of don't move scripts
- `autoptimize_filter_js_exclude`  - ability to patch "exclude" option, available from plugin options page

_(We never got problems with stylesheets combine, so we skipped hooks for css. You can 
find them by yourself if you want to have control over css too.)_


To enable this feature you need to create an instance of feature class:

```php
<?php
\JustCoded\WP\Framework\Supports\Just_Tinymce::instance();
```