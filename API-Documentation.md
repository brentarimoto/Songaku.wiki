# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app.

## Music

* A logged in user may add, edit, or delete music onto/on the database.

  * `POST /api/songs/`
  * `PUT /api/songs/:id`
  * `DELETE /api/songs/:id`

## Comments

* A logged in user may add, edit, or delete a comment made on a song.
  
  * `POST /api/comment/:musicId`
  * `PUT /api/comment/:musicId`
  * `DELETE /api/comment/:musicId`

## Likes

* A logged in user may add or delete a like made on a song.
  
  * `POST /api/like/:musicId`
  * `DELETE /api/like/:musicId`

## Playlist

* A logged in user may add, edit, or delete a playlist.

  * `POST /api/playlists`
  * `POST /api/playlists/:id/:musicId`
  * `DELETE /api/playlists/:id/:musicId`
