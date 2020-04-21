# Database Schema

## `Users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`


## `Channels`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `user_id`        | integer | not null, indexed, unique    |
| `total_views`        | integer | not null   |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `VODs`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `channel_id`      | integer | not null, indexed, unique |
| `title`           | string| not null |
| `description`      | string| not null |
| `views`           | integer | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `Stream`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `channel_id`      | integer | not null, indexed, unique |
| `title`           | string| not null |
| `category`      | string| not null |
| `watching`           | integer | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |









