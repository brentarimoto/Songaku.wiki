# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app.

## Restore User

* A logged in user may filter through games through specified filter options.

  * `POST/games/api`

## Music

* A logged in user may add, edit, or delete music onto/on the database.

  * `POST /api/music/`
  * `PUT /api/music/:id`
  * `DELETE /api/music/:id`

## Comments

* A logged in user may add, edit, or delete a comment made on a song.
  
  * `POST /api/comment/`
  * `PUT /api/comment/:id`
  * `DELETE /api/comment/:id`

## Creating Playlist

* A logged in user may ad, edit, or delete a playlist.

  * `POST /api/playlist`
  * `DELETE /api/playlist`

## Adding to Custom Game Collection

* A logged in user may add a game to their existing game collection, which by default includes All, Played, and Currently Playing, but with an option to create a custom game collection.

  * `POST /mygames/libraries/:libraryId/:gameId/add`
  * `PUT /mygames/:gameId/played`
  * `DELETE /mygames/libraries/:libraryId/:gameId/delete`
  * `DELETE /mygames/:gameId/delete`