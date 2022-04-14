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

# Reservations
| **column_name** | **data_type** | **details**               |
|-------------|-----------|-----------------------|
| `id`          | integer   | primary_key, not null |
| `guest_id`    | integer   | not null, indexed     |
| `listing_id`  | integer   | not null, indexed     |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

# Listings
| **column_name**    | **data_type** | **details**                        |
|----------------|-----------|--------------------------------|
| `id`             | integer   | primary_key, not null          |
| `host_id`        | integer   | foreign_key, not null, indexed |
| `location`       | string    | not null, unique               |
| `check_in_date`  | date      | not null                       |
| `check_out_date` | date      | not null                       |
| `num_guests`     | integer   | not null                       |
| `num_beds`       | integer   | not null                       |
| `num_baths`      | integer   | not null                       |
| `description`    | string    | not null                       |
| `price`          | integer   | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |

# Reviews
| **column_name**    | **data_type** | **details**                        |
|----------------|-----------|--------------------------------|
| `id`             | integer   | primary_key, not null          |
| `listing_id`     | integer   | foreign_key, not null, indexed |
| `guest_id`       | integer   | foreign_key, not null, indexed |
| `overall_rating` | float     | not null                       |
| `body`           | string    | not null                       |
| `cleanliness`    | float     | not null                       |
| `accuracy`       | float     | not null                       |
| `communication`  | float     | not null                       |
| `location`       | float     | not null                       |
| `check-in`       | float     | not null                       |
| `value`          | float     | not null                       |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |