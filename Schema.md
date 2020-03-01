## Users
| Column name           | Data type | Details                   |
| --------------------- |:---------:| -------------------------:|
| `id`                  | integer   | not null, primary key     |
| `name`                | string    | not null                  |
| `bio`                 | text      |                           |
| `email`               | string    | not null, unique          |
| `password_digest`     | string    | not null, indexed, unique |
| `email`               | string    | not null, unique          |
| `created_at`          | datetime  | not null                  |
| `updated_at`          | datetime  | not null                  |

* index on `id`, `unique: true`
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

## Projects
| Column name | Data type | Details                   |
| ----------- |:---------:| -------------------------:|
| `id`        | integer   | not null, primary key     |
| `name`      | string    | not null                  |
|`description`| string    |                           |
| `owner_id`  | integer   | not null                  |     

* index on `id`, `unique: true`
* `owner_id` references `users`

## To Dos
| Column name | Data type | Details                   |
| ----------- |:---------:| -------------------------:|
| `id`        | integer   | not null, primary key     |
| `name`      | string    | not null                  |
| `body`      | text      | not null                  |
| `project_id`| integer   | not null                  |
| `owner_id`  | integer   | not null                  |
|`subscribers`| 
| `created_at`| datetime  | not null                  |
| `updated_at`| datetime  | not null                  |

* `owner_id` references `users`
* `project_id` references `projects`
* index on `owner_id`
* index on `project_id`

## Messages
| Column name | Data type | Details                   |
| ----------- |:---------:| -------------------------:|
| `id`        | integer   | not null, primary key     |
| `title`     | string    | not null                  |
| `body`      | text      | not null                  |
| `owner_id`  | integer   | not null                  |
| `project_id`| integer   | not null, indexed         |
|`author_name`| string    | not null                  |
| `created_at`| datetime  | not null                  |
| `updated_at`| datetime  | not null                  |

* `owner_id` references `users`
* `project_id` references `projects`
* index on `project_id`

## Subscribers
| Column name     | Data type | Details                   |
| --------------- |:---------:| -------------------------:|
| `user_id`       | integer   | not null                  |
|`subscribed_id`  | integer   | not null                  |
|`subscribed_type`| string    | not null                  |

* `subscribed_id` is polymorphic association - references `messages` and `to dos`

## Comments
| Column name | Data type | Details                   |
| ----------- |:---------:| -------------------------:|
| `id`        | integer   | not null, primary key     |
| `body`      | text      | not null                  |
| `owner_id`  | integer   | not null, unique          |
| `message_id`| integer   | not null                  |
|`author_name`| string    | not null                  |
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