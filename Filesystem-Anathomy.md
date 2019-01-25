## Filesystem Anathomy

Spock make easier the filesystem structure. You won't need to edit the usual files on the root folder. For example, if you need to change the layout for the `404.php` you'll edit `resources/views/errors/404.php`.

```txt
📂 bootstrap             --> DON'T EDIT
📂 config                --> configuration files
 ├ editor.php
 ├ menus.php
 ├ options.php
 ├ scripts.php
 ├ sidebars.php
 ├ styles.php
 ├ theme.php
 ├ wordpress.php
📂 languages             --> your .POT files
📂 public
 ├📂 assets              --> you may use this folder to publish your assets
   ├📂 js
📂 resources
 ├📂 assets
 | ├📂 images            --> put your images here
 | ├📂 js                --> here you'll find some system js already
 | ├📂 less              --> less watcher
 ├📂 views
 | ├📂 errors
 | | ├ 404.php
 | ├📂 footer
 | | ├ entry-footer.php
 | | ├ footer.php
 | | ├ index.php
 | ├📂 header
 | | ├ entry-header.php
 | | ├ header.php
 | | ├ index.php
 | ├📂 main
 |   ├ 📂 content
 |   ├ 📂 post
 |   ├ archive.php
 |   ├ comments.php
 |   ├ index.php
 |   ├ page.php
 |   ├ search.php
 |   ├ sidebar.php
 |   ├ single.php
 ├ wp_footer.php
 ├ wp_head.php
📂 templates             --> you can use this folder for WordPress templates
📂 theme
vendor
404.php              --> DON'T EDIT
archive.php          --> DON'T EDIT
comments.php         --> DON'T EDIT
footer.php           --> DON'T EDIT
functions.php        --> DON'T EDIT, WP Spock boot
header.php           --> DON'T EDIT
index.php            --> DON'T EDIT
page.php             --> DON'T EDIT
search.php           --> DON'T EDIT
sidebar.php          --> DON'T EDIT
single.php           --> DON'T EDIT
```





## Edit the template

You'll find the template files in `/resources/views`

## Resources

In the `resources` folder you'll find some system files

* **assets**
  * **less**
* **views**
* wp_footer.php
* wp_head.php

## Theme

In the `theme` folder you may create your controller, service provider and so on.



## Helpers

### Strings

`studly_case`

### Provides

`providers($key)`

Return the instance of provider with `$key`. Same used in config `theme.php`

### WordPress

`the_slug`

Display the slug of post/page.



