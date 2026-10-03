Welcome to the Movie_Database_Manager wiki!

## Usage

Create a new page named "movies" and paste this code into the page.

```(% movie_db_grid %)```

## Calling the plugin in the template: paste this code inside.

```php<?php get_movie_db_grid(); ?>```


######### for .htaccess file ################

```php
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /z3d/

  # Route /movies/any-slug to GetSimple page handling
  RewriteRule ^movies/(.*)$ index.php?id=movies&movie=$1 [L,QSA]

  # Standard GetSimple Rewrites
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-g
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule /?([A-Za-z0-9_-]+)/?$ index.php?id=$1 [QSA,L]
</IfModule>
```