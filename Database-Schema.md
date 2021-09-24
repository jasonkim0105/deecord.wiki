# Schema

##   `users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, unique, indexed |
| username        | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, unique, indexed |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* `session_token` is unique and indexed
* `email` is unique and indexed

## `servers`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| owner_id    | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `owner_id` references users
* `owner_id` is unique and indexed
* server `belongs_to` a user (`owner_id`)
* server `has_many` users


## `channels`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| owner_id    | integer   | not null, foreign key, indexed |
| server_id   | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `owner_id` references users
* `owner_id` is unique and indexed
* `server_id` references servers
* `server_id` is unique and indexed
* channels `belongs_to` a server (`server_id`)
* channels `belongs_to` an owner (`owner_id`)

## `messages`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| body        | text      | not null                       |
| user_id     | integer   | not null, foreign key, indexed |
| channel_id  | integer   | not null, foreign key, indexed |
| server_id   | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` is unique and indexed
* `channel_id` is unique and indexed
* `server_id` is unique and indexed
* messages `belongs_to` a user (`user_id`)
* messages `belogns_to` a channel (`channel_id`)
* messages `belogns_to` a server (`server_id`)

## `user_server`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign key, indexed |
| server_id   | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` is unique and indexed
* `server_id` is unique and indexed
* user_server `belongs_to` an user (`user_id`)
* user_server `belongs_to` a server (`server_id`)

## `user_channel`

| Column Name | Data Type | Details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| user_id     | integer   | not null, foreign key, indexed |
| channel_id  | integer   | not null, foreign key, indexed |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

* `user_id` is unique and indexed
* `channel_id` is unique and indexed
* user_channel `belongs_to` a user
* user_channel `belongs_to` a channel
