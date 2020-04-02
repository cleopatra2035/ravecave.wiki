# Database Schema
## users
| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
## artists
| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| name | string | not null, indexed |
| username | string | not null, indexed, unique |
| email | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* index on `name`
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
## albums
| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| name | string | not null, indexed |
| artist_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `artist_id` references `artists`
* index on `name`
* index on `artist_id`
## tracks
| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| name | string | not null, indexed |
| ord | integer | not null, indexed |
| artist_id | integer | not null, indexed, foreign key |
| album_id | integer | not null, indexed, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `artist_id` references `artists`
* `album_id` references `albums`
* index on `name`
* index on `ord`
* index on `artist_id`
* index on `album_id`
## comments
| column name | data type | details |
| ----------- | ----------- | ----------- |
| id | integer | not null, primary key |
| album_id | integer | not null, indexed, foreign key |
| author_id | integer | not null, indexed, foreign key |
| content | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |
* `album_id` references `albums`
* `author_id` references `users`
* index on `album_id`
* index on `author_id`