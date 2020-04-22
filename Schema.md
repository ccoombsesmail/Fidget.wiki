# Database Schema

## `users`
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


## `channels`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `owner_id`        | integer | not null, indexed, foreign key|
| `total_views`        | integer | not null   |
| `total_followers`        | integer | not null   |
| `channel_logo`        | string | not null   |
| `live`        | boolean| not null   |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `owner_id` references `users`
+ index on `owner_id, unique: true`
+ `status, inclusion: {in: [true, false]}`


## `vods`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `channel_id`      | integer | not null, indexed, foreign key|
| `title`           | string| not null |
| `game`      | string| not null |
| `iconUrl`      | string| not null |
| `views`           | integer | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `channel_id` references `channels`
+ index on `channel_id, unique: true`


## `follows`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `channel_id`      | integer | not null, indexed, unique |
| `user_id`      | integer | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `channel_id` references `channels`
+ `user_id` references `users`
+ index on [:channel_id, user_id], unique: true



## `streams`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `channel_id`      | integer | not null, indexed, foreign key|
| `title`           | string| not null |
| `category`      | string| not null |
| `game`      | string| not null |
| `watching`           | integer | not null |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `channel_id` references `channels`
+ index on `channel_id, unique: true`




## `chat_rooms`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `channel_id`      | integer | not null, indexed, foreign key|
| `chatable_id`      | integer | not null, indexed, unique |
| `chatable_type`      | integer | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `chatrooms` will reference `vods` and `streams` via `chatable_id` and `chatable_type`
+ `channel_id` references `channels`
+ index on [:channel_id, :chatable_id, :chatable_type], unique: true

## `messages`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `chatroom_id`      | integer | not null, indexed, foreign key|
| `user_id`      | integer | not null, indexed, foreign key|
| `contents`      | text| not null|
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ `chatroom_id` references `chatrooms` 
+ `user_id` references `users`


