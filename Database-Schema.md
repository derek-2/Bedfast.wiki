# Users
| **column_name**     | **data_type** | **details**                   |
|-----------------|-----------|---------------------------|
| `id`              | int       | primary_key, not null     |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `email`           | string    | not null, unique, indexed |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, unique, indexed |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
- index on `[:first_name, :last_name]`
- index on `[:email, :session token], unique: true`
- `has_many listings`
- `has_many bookings`
- `has_many reviews`

# Bookings
| **column_name** | **data_type** | **details**               |
|-------------|-----------|-----------------------|
| `id`          | integer   | primary_key, not null |
| `guest_id`    | integer   | not null, indexed     |
| `listing_id`  | integer   | not null, indexed     |
| `check_in_date`    | datetime   | not null     |
| `check_out_date`    | datetime   | not null     |
| `num_guests`    | integer   | not null     |
| `total_price`    | integer   | not null     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
- index on `[:guest_id, :listing_id]`
- `guest_id` references `users`
- `listing_id` references `listings`
- `belongs_to user`
- `belongs_to listing`

# Listings
| **column_name**    | **data_type** | **details**                        |
|----------------|-----------|--------------------------------|
| `id`             | integer   | primary_key, not null          |
| `host_id`        | integer   | foreign_key, not null, indexed |
| `location`       | string    | not null, unique, indexed      |
| `check_in_date`  | date      | not null                       |
| `check_out_date` | date      | not null                       |
| `max_num_guests`     | integer   | not null                       |
| `num_beds`       | integer   | not null                       |
| `num_baths`      | integer   | not null                       |
| `description`    | string    | not null                       |
| `price_per_night`          | integer   | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |
- index on `host_id`
- index on `location, unique: true`
- `host_id` references `users`
- `belongs_to host`

# Reviews
| **column_name**    | **data_type** | **details**                        |
|----------------|-----------|--------------------------------|
| `id`             | integer   | primary_key, not null          |
| `listing_id`     | integer   | foreign_key, not null, indexed |
| `guest_id`       | integer   | foreign_key, not null, indexed |
| `overall_rating` | float     | not null                       |
| `body`           | text    | not null                       |
| `cleanliness`    | integer     | not null                       |
| `accuracy`       | integer     | not null                       |
| `communication`  | integer     | not null                       |
| `location`       | integer     | not null                       |
| `check_in`       | integer     | not null                       |
| `value`          | integer     | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |
- index on `[:listing_id, :guest_id], unique:true`
- `listing_id` references `listings`
- `guest_id` references `users`
- `belongs_to guest`
- `belongs_to listing`