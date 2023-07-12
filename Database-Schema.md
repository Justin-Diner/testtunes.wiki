# **Postgres Database Schema**

# `users`

| column Name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null, primary key     |
| first_name      | string    | not null                  |
| last_name       | string    |                           |
| email           | string    | not null, unique, indexed |
| username        | string    | not null, unique, indexed |
| producer        | boolean   |                           |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |


* index on `email, unique: true` 
* index on `session_token, unique true`
* index on `username, unique true`
* `has_many tracks` 
* `has_many reviews`
* `has_many listens`
 
# `songs` 

| column Name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| artist_id   | bigint    | not null, foreign key |
| album_id    | bigint    | foreign key           |
| title       | string    | not null, indexed     |
| year        | string    | not null              |
| duration    | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |
| lyrics      | string    |                       |

* `artist_id` references `users`
* `album_id` references `albums`
* `belongs_to artist`
* `has_many listens`
* `has_many listeners`
* `has_many reviews`

# `albums` 

| column Name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| title       | string    | not null, indexed     |
| artist_id   | bigint    | foreign key           |
| year        | string    |                       |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `artist_id` references `users`
* `belongs_to user`
* `has_many listens`
* `has_many listeners`

# `reviews`
| column Name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`            | bigint    | not null, primary key |
| `listing_id`    | bigint    | not null, foreign key |
| `user_id`       | string    | not null, foreign key |
| `description`   | text      | not null              |
| `cleanliness`   | integer   | not null              |
| `accuracy`      | integer   | not null              |
| `communication` | integer   | not null              |
| `location`      | integer   | not null              |
| `check_in`      | integer   | not null              |
| `value`         | integer   | not null              |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

* `listing_id` references `listings`
* `user_id` references `users`
* `belongs_to user`
* `belongs to listing`