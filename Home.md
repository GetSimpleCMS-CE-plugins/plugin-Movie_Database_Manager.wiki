# GetSimple CE Movie Database Manager

**Version:** 1.2

A lightweight Movie Database Manager for GetSimple CE to manage, display, and search movie catalogues.

## Features

- **Add Movies:** Add movie details, including title, release year, genre, poster URL, trailer link, and IMDb link.
- **Manage Catalogue:** Search movie titles, edit existing records, and delete entries.
- **Export Catalogue:** Export your entire movie collection as a downloadable CSV file.
- **Frontend Movie Grid:** Display your movie catalogue on any GetSimple CE page.
- **Frontend Movie Search:** Allow visitors to search your movie collection.
- **SEO-Friendly Movie URLs:** Support movie URLs using the `/movies/any-slug` format.

## Usage Instructions

### 1. Adding Movies

In the Movie Database Manager interface, click **"+ Add New Movie"** to add a movie.

Populate the available fields, including:

- Movie title
- Release year
- Genre
- Poster URL
- Trailer link
- IMDb link

Save the record to add the movie to your catalogue.

### 2. Managing the Catalogue

Use the management interface to:

- Search for movie titles using the header search box.
- Edit existing movie records.
- Delete movies from the catalogue.

### 3. Exporting Data

Click **"Export Catalogue"** to generate and download a CSV file containing your movie collection.

## Displaying the Movie Grid on the Frontend

You can display your movie database grid on your website using a shortcode or a PHP template function.

### Option 1: Using a Shortcode

1. Create a new GetSimple CE page named **Movies**.
2. Add the following shortcode to the page content:

   ```text
   (% movie_db_grid %)
   ```

3. Save and publish the page.

The movie grid will be displayed on the Movies page.

### Option 2: Using a Theme Template

To display the movie grid directly within a theme template, insert the following PHP function where you want the grid to appear:

```php
<?php get_movie_db_grid(); ?>
```

## Enabling Frontend Movie Search

You can add a movie search feature to your website using a shortcode or a PHP template function.

### Option 1: Using a Shortcode

Add the following shortcode to the content of the page where you want the search feature to appear:

```text
(% movie_db_search %)
```

Save and publish the page to make the search feature available on the frontend.

### Option 2: Using a Theme Template

To display the search feature directly within a theme template, insert:

```php
<?php get_movie_db_search(); ?>
```

## Configuring URL Rewriting in `.htaccess`

To support movie URLs in the format `/movies/any-slug`, add the following rewrite rule to your root `.htaccess` file:

```apache
RewriteRule ^movies/(.*)$ index.php?id=movies&movie=$1 [L,QSA]
```

### Purpose

This rule routes requests under `/movies/` to the GetSimple CE page with the ID `movies`, passing the movie slug through the `movie` query parameter.

For example:

```text
/movies/inception
```

is internally routed to:

```text
index.php?id=movies&movie=inception
```

### Important Configuration Notes

- Ensure that Apache's `mod_rewrite` module is enabled.
- Place the rule within the appropriate rewrite configuration, typically after `RewriteEngine On`.
- Check your existing `.htaccess` file for conflicting rewrite rules.
- Ensure that the `movies` page exists and that the application correctly handles the `movie` query parameter.
- Back up your existing `.htaccess` file before making changes.

