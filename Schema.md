# Database Schema

## `users`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| :id              | integer   | not null, primary key |
| :username        | string    | not null, indexed, unique     |
| :password_digest | string    | not null              |
| :session_token   | string    | not null, indexed, unique              |
| :name            | string    | not null              |
| :location        | string    | not null              |

## `tracks`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| :id          | integer   | not null, primary key |
| :title       | string    | not null, indexed     |
| :description | body      |                       |
| :genre       | string    |                       |
| :tags        | string    |                       |
| :user_id     | string    | not null              |
| :source_url  | string    | not null, indexed     |

* index on `[:user_id, :title], unique: true`

## `comments`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| :id          | integer   | not null, primary key |
| :body        | body      |                       |

## `comments_to_tracks`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| :comment_id | integer   | not null, foreign key |
| ordinal     | integer   | not null              |
| :track_id   | integer   | not null, foreign key |

## `comments_to_user`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| :comment_id | integer   | not null, foreign key |
| ordinal     | integer   | not null              |
| :author_id   | integer    | not null, foreign key |


* `user_id` references `user`
* `track_id` references `track`
* `author_id` references `user`
