### Users

* `POST api/users` - handles signups.
* `GET /:userId/songs` - returns all of the songs uploaded by a user. Used for fetching a user's private songs.

### Songs

* `GET /` returns all songs with public privacy.
* `GET /songs/:id` returns a song with specified ID, but is not currently used by the app.
* `POST /` - uploads a song (storing the audio via AWS and storing the link in the database)
* `PATCH /:id` edits a song.  You can't edit the audio of a song, but you can update the details and add a cover photo (stored via AWS)


### Song Comments

* `GET /songs/:songId/comments` Nested route. Gets all the comments associated with a song.
* `POST /songs/:songId/comments` Nested route. Posts a new comment to a song.
* `DELETE /songs/:songId/comments/:id` Deletes a comment.


 