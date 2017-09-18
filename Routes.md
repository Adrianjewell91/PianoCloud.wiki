# Routes

## Api Endpoints 

## `users`
* `GET /api/users` - returns user information for the user search feature.
* `GET /api/users/:user_id` - returns user information for the user-page feature.
* `POST /api/users` - creates a user for the sign-up feature.

## `tracks`
* `GET /api/tracks` - returns tracks for search and profile feature
* `GET /api/tracks/:track_id` - return a track for the show feature
* `POST /api/tracks` - creates a new track
* `UPDATE /api/tracks/:track_id` - update track information
* `DELETE /api/tracks/:track_id` - deletes a track

## `comments`

* `GET /api/tracks/:track_id/comments` - get comments by track ID
* `POST /api/tracks/:track_id/comments` - creates a comment
* `UPDATE /api/comments/:comment_id` - updates a comment
* `DELETE /api/comments/:comment_id` - deletes a comment

---

## Frontend Endpoints
* /
* /login
* /signup
* /:username
* /:username/:track_id
* /upload
* /search


