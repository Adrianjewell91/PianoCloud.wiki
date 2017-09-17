# Database Schema

## `users`
| column name      | data type | details               |
|------------------|-----------|-----------------------|
| :id              | integer   | not null, primary key |
| :username        | string    | not null, indexed     |
| :password_digest | string    | not null              |
| :session_token   | string    | not null              |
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


## `comments`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| :id          | integer   | not null, primary key |
| :title       | string    | not null              |
| :description | body      |                       |
| :track_id    | integer   | not_null              |
| :author_id     | integer   | not_null              |

* `user_id` references `user`
* `track_id` references `track`
* `author_id` references `user`
