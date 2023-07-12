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
 
# `listings` 

| **column Name**    | **data type** | **details**               |
|----------------|-----------|-----------------------|
| `id`             | bigint    | not null, primary key |
| `host_id`        | bigint    | not null, foreign key |
| `street_address` | string    | not null, unique      |
| `zip_code`      | string    | not null              |
| `city`           | string    | not null              |
| `state`          | string    | not null              |
| `country`        | string    | not null              |
| `property_type`  | string    | not null              |
| `max_guests`     | integer   | not null              |
| `nightly_price`  | float   | not null              |
| `cleaning_fee`   | float   | not null              |
| `description`    | text      | not null              |
| `num_bathrooms`  | float     | not null              |
| `num_bedrooms`   | integer   | not null              |
| `num_beds`       | integer   | not null              |
| `lat`            | float     | not null              |
| `long`           | float     | not null              |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |

* `host_id` references `users`
* `belongs_to user`

# `reservations` 

| column name        | data type       | details               |
|--------------------|-----------------|-----------------------|
| `id`                 | bigint          | not null, primary key |
| `user_id`            | bigint          | not null, foreign key |
| `listing_id`         | bigint          | not null, foreign key |
| `num_guests`         | integer         | not null              |
| `check_in`           | date            | not null              |
| `check_out`          | date            | not null              |
| `total_price`        | float           | not null              |
| `created_at`         | datetime        | not null          |
| `updated_at`         | datetime        | not null          |

* `user_id` references `users`
* `listing_id` references `listings`
* `belongs_to user`
* `belongs_to listings`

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