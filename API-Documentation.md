# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app.

## Music

* A logged in user may add, edit, or delete music onto/on the database.

  * `POST /api/music/`
  * `PUT /api/music/:id`
  * `DELETE /api/music/:id`

## Comments

* A logged in user may add, edit, or delete a comment made on a song.
  
  * `POST /api/comment/:musicId`
  * `PUT /api/comment/:musicId`
  * `DELETE /api/comment/:musicId`

## Playlist

* A logged in user may add, edit, or delete a playlist.

  * `POST /api/playlist`
  * `POST /api/playlist/:id/:musicId`
  * `DELETE /api/playlist/:id/:musicId`
