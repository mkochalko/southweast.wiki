**users**

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `username`      | string      |   not null, unique |
| `password_digest` | string      |    not null |
| `session_token` | string      |    not null, indexed, unique |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

**flights**

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `fight_number`      | string      |   not null, unique |
| `departure_location` | string      |    not null |
| `arrival_location` | string      |    not null |
| `departure_time` | integer      |    not null |
| `date` | integer      |    not null |
| `created_at` | datetime      |    not null |
| `updated_at` | datetime      |    not null |

**Watch List**

| column name        | data type           | details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      |   not null, indexed, foreign key |
| `flight_id` | integer      |    not null, index, foreign key |

* `user_id` references `users`
* `flight_id` references `flights`
* index on `[:flight_id, :user_id], unique: true`
