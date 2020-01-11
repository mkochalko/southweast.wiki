## `users`

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `username`      | string      |   not null, unique |
| `first_name`      | string      |   not null |
| `middle_name`      | string      |   optional |
| `last_name`      | string      |   not null |
| `birthdate`      | date      |   not null |
| `address`      | string      |   not null |
| `city`      | string      |   not null |
| `state`      | string      |   not null |
| `zip_code`      | integer      |   not null |
| `phone_number`      | integer      |   not null |
| `email`      | string      |   not null, unique |
| `points`      | integer | not null |
| `password_digest` | string      |    not null |
| `session_token` | string      |    not null, indexed, unique |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |


## `flights`

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `departure_city_id` | integer      |    not null, foreign key |
| `arrival_city_id` | integer      |    not null, foreign key |
| `departure_date` | date      |    not null |
| `departure_time` | time      |    not null |
| `duration` | integer      |    not null |
| `passengers` | integer      |    not null |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

* `departure_city_id` references `cities`
* `arrival_city_id` references `cities`

## `trips`

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer | not null, foreign key |
| `trip_code`      | string      |   not null, unique |
| `departure_flight_id`      | integer      |   not null, foreign key |
| `return_flight_id` | integer      |    optional, foreign key |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

* `user_id` references `users`
* `departure_flight_id` references `flights`
* `arrival_flight_id` references `flights`

## `cities`

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `name`      | string      |   not null, unique |
| `name_abbreviation` | string      |    not null, unique |


## `watch list`

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      |   not null, indexed, foreign key |
| `flight_id` | integer      |    not null, indexed, foreign key |

* `user_id` references `users`
* `flight_id` references `flights`
* index on `[:flight_id, :user_id], unique: true`
