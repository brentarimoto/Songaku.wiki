# API-Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app.

## Music

* A logged in user may add, edit, or delete music onto/on the database.

  * `POST /api/songs/`
  * `PUT /api/songs/:id`
  * `DELETE /api/songs/:id`

## Comments

* A logged in user may add, edit, or delete a comment made on a song.
  
  * `POST /api/songs/:id/comments`
  * `PUT /api/songs/:id/comments/:commentId`
  * `DELETE /api/songs/:id/comments/:commentId`

## Likes

* A logged in user may add or delete a like made on a song.
  
  * `POST /api/songs/:id/likes`
  * `DELETE /api/songs/:id/likes/:id`

## Playlist

* A logged in user may add, edit, or delete a playlist.

  * `POST /api/playlists`
  * `PUT /api/playlists/:id`
  * `DELETE /api/playlists/:id`
