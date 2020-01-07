## Users
| Column name           | Data type | Details                   |
| --------------------- |:---------:| -------------------------:|
| `id`                  | integer   | not null, primary key     |
| `name`                | string    | not null                  |
| `bio`                 | text      |                           |
| `email`               | string    | not null, unique          |
| `password_digest`     | string    | not null, indexed, unique |
| `session_token`       | string    | not null, unique          |
| `email`               | string    | not null, unique          |
| `theme`               | symbol?   | not null                  |
| `timezone`            | datetime  | not null                  |
| `first_weekday`       | datetime  | not null                  |
| `created_at`          | datetime  | not null                  |
| `updated_at`          | datetime  | not null                  |

* index on `id`, `unique: true`
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`


## Projects
| Column name | Data type | Details                   |
| ----------- |:---------:| -------------------------:|
| `id`        | integer   | not null, primary key     |
| `name`      | string    | not null, unique          |
| `todos`     | array     |                           |
| `messages`  | array     |                           |

## To Dos
| Column name | Data type | Details                   |
| ----------- |:---------:| -------------------------:|
| `id`        | integer   | not null, primary key     |
| `name`      | string    | not null, indexed, unique |
| `body`      | text      | not null                  |
| `owner_id`  | integer   | not null, unique          |
| `created_at`| datetime  | not null                  |
| `updated_at`| datetime  | not null                  |

* `owner_id` references `users`
* index on `owner_id`

## Messages
| Column name | Data type | Details                   |
| ----------- |:---------:| -------------------------:|
| `id`        | integer   | not null, primary key     |
| `title`     | string    | not null, indexed, unique |
| `body`      | text      | not null                  |
| `owner_id`  | integer   | not null, unique          |
| `subscribers`| array    | unique                    |
| `created_at`| datetime  | not null                  |
| `updated_at`| datetime  | not null                  |

* `owner_id` references `users`
* `subscribers` references `users`
* index on `owner_id`

## Subscribers
| Column name | Data type | Details                   |
| ----------- |:---------:| -------------------------:|
| `message_id`| integer   | not null                  |
|`subscribers`| integer   | not null                  |

## Comments
| Column name | Data type | Details                   |
| ----------- |:---------:| -------------------------:|
| `id`        | integer   | not null, primary key     |
| `body`      | text      | not null                  |
| `owner_id`  | integer   | not null, unique          |
| `message_id`| integer   | not null                  |
| `created_at`| datetime  | not null                  |
| `updated_at`| datetime  | not null                  |

* `owner_id` references `users`
* `message_id` references `messages`
* index on `message_id`

## Boosts
| Column name  | Data type | Details                   |
| ------------ |:---------:| -------------------------:|
| `id`         | integer   | not null, primary key     |
| `user_id`    | string    | not null, indexed, unique |
| `body`       | string    |                           |
| `emoji`      | utf8mb4   |                           |
| `message_id` | integer   | not null                  |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

* `user_id` references `users`
* `message_id` references `messages`