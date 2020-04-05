# Backend Routes
## HTML
* `GET` `/` `StaticPagesController#root`
## API Endpoints
### `session`
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out
### `users`
* `POST` `/api/users` - sign up new user
* `GET` `/api/users/:id` - show user's profile
* `PATCH` `/api/users/:id` - edit existing user profile
### `artists`
* `POST` `/api/artists` - create new artist profile
* `GET` `/api/artists/:id` - show artist's profile
* `PATCH` `/api/artists/:id` - edit existing artist profile
### `albums`
* `POST` `/api/artists/:artist_id/albums` - create/upload new album release
* `GET` `/api/artists/:artist_id/albums/:id` - show album release
* `PATCH` `/api/artists/:artist_id/albums/:id` - edit album release
* `DELETE` `/api/artists/:artist_id/albums/:id` - delete album release
### `tracks`
* `POST` `/api/artists/:artist_id/tracks` - create/upload new track release
* `GET` `/api/artists/:artist_id/tracks/:id` - show track release
* `PATCH` `/api/artists/:artist_id/tracks/:id` - edit track release
* `DELETE` `/api/artists/:artist_id/tracks/:id` - delete track release




