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
* `has_many song_reviews`
* `has_many artist_reviews`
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
| `song_id`    | bigint    | not null, foreign key |
| `user_id`       | string    | not null, foreign key |
| `description`   | text      | not null              |
| `enjoyment`   | integer   | not null              |
| `danceability`      | integer   | not null              |
| `energy` | integer   | not null              |
| `sound_quality`      | integer   | not null              |
| `repeatability`      | integer   | not null              |         |
| `created_at`    | datetime  | not null              |
| `updated_at`    | datetime  | not null              |

* `song_id` references `songs`
* `user_id` references `users`
* `belongs_to user`
* `belongs_to album`
* `belongs_to song`

# `genres`
| column Name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| name        | string    | not null              |
| description | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

`belongs_to album`
`belongs_to song`

# `listens`
| column Name | data type | details               |
|-------------|-----------|-----------------------|
| id          | bigint    | not null, primary key |
| album_id    | bigint    | not null, foreign key |
| user_id     | bigint    | not null, foreign key, indexed |
| artist_id   | bigint    | not null, foreign key |
| song_id     | bigint    | not null, foreign key |
| duration    | string    | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `album_id` references `albums`
* `user_id` references `users`
* `artist_id` references `users`
* `song_id` references `songs`
