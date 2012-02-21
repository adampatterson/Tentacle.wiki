### 404.php
This is the standard 404 error page, No data is passed to this page by default.

### functions.php
Any custom functions are located in this file, The file is only loaded on the frontend of the site.

### screenshot.png
A thumbnail of the theme, used in the admin settings.

### bundles
If you want to take advantage of simple asset management it is possible to load asset files through the `load_part()` function.

**eg.**

Call `load_part( 'header',array( ... 'assets'=>'default') );` from a page template or post type. Include more than one file like so `default,extra,file` each name should reflect a file in the bundles folder without the .php extension.

At a minimum the default.php file should be included with every theme.

The part must include the following code in order to render the assets `assets::render( $assets );`


```
/*
Name: Default Tentacle Theme
URI: http://tcms.me/
Description: This is the Tentacle default theme.
Author: Tentacle
Version: 1.0
Require: 1.0
License: GNU General Public License
License URI: license.txt
*/
```

* style.css


```
/*
Name: Default
*/
```

* index.php

* part-footer.php
* part-header.php
* part-sidebar.php


```
/*
Name: Page
*/
```

* template-blog.php
* template-contact.php
* template-page.php
* template-profile.php


```
/*
Type: Post
*/
```

* type-gallery.php
* type-link.php
* type-music.php
* type-note.php
* type-photo.php
* type-post.php
* type-quote.php
* type-video.php
