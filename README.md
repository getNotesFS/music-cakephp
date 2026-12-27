# Music CMS

A small CMS built with CakePHP 3.9 and MySQL to manage artists, discographies, albums, songs, genres and playlists.

It is a learning project from 2024. CakePHP 3 no longer receives updates, so do not use it in production.

## Data model

![Database diagram](DIAGRAMA%20PLAYLISTS.png)

## Run it locally

You need PHP 7.4, Composer and MySQL.

1. Create a database called `miw-cms` and import [`miw-cms.sql`](miw-cms.sql).
2. Install the dependencies. This also creates `config/app_local.php`:

   ```bash
   cd cmsmiw
   composer install
   ```

3. Set your database `username`, `password` and `database` in `config/app_local.php`.
4. Start the server and open <http://localhost:8765>:

   ```bash
   bin/cake server
   ```

## Structure

- `cmsmiw/src/Controller`: one controller per entity
- `cmsmiw/src/Model`: tables, entities and validation
- `cmsmiw/src/Template`: views
