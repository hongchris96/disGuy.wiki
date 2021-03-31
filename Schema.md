# `users`

| **column name**       | **datatype** | **details**                  |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `username`        | string   | not null, indexed, unique |
| `email`           | string   | not null, indexed, unique |
| `password_digest` | string   | not null                  |
| `session_token`   | string   | not null, indexed, unique |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

# `servers`

| column name   | datatype | details                   |
|---------------|----------|---------------------------|
| `id`          | integer  | not null, primary key     |
| `server_name` | string   | not null, indexed, unique |
| `host_id`     | integer  | not null, indexed         |
| `cohost_id`   | integer  | indexed                   |
| `created_at`  | datetime | not null                  |
| `updated_at`  | datetime | not null                  |

* `host_id` and `cohost_id` references `users`
* index on `[:server_name, :host_id], unique: true`
* index on `cohost_id`

# `text_channels`

| column name         | datatype | details                   |
|---------------------|----------|---------------------------|
| `id`                | integer  | not null, primary key     |
| `text_channel_name` | string   | not null, indexed         |
| `server_id`         | integer  | not null, indexed         |
| `created_at`        | datetime | not null                  |
| `updated_at`        | datetime | not null                  |

* `server_id` references `servers`
* index on `[:text_channel_name, server_id], unique: true`

# `text_channel_messages`

| column name    | datatype | details                   |
|----------------|----------|---------------------------|
| `id`           | integer  | not null, primary key     |
| `author_id`    | integer  | not null, indexed         |
| `channel_id`   | integer  | not null, indexed         |
| `chat-content` | text     | not null, indexed         |
| `created_at`   | datetime | not null                  |
| `updated_at`   | datetime | not null                  |

* `author_id` references `users`
* `channel_id` references `text_channels`
* index on `author_id`
* index on `channel_id`
* index on `chat-content`

# `direct_message_channels`

| column name  | datatype | details                   |
|--------------|----------|---------------------------|
| `id`         | integer  | not null, primary key     |
| `user1_id`   | integer  | not null, indexed         |
| `user2_id`   | integer  | not null, indexed         |
| `created_at` | datetime | not null                  |
| `updated_at` | datetime | not null                  |

* `user1_id` references `users`
* `user2_id` references `users`
* index on `[:user1_id, :user2_id], unique: true`

# `direct_messages`

| column name    | datatype | details                   |
|----------------|----------|---------------------------|
| `id`           | integer  | not null, primary key     |
| `author_id`    | integer  | not null, indexed         |
| `channel_id`   | integer  | not null, indexed         |
| `chat-content` | text     | not null, indexed         |
| `private`      | boolean  | not null                  |
| `created_at`   | datetime | not null                  |
| `updated_at`   | datetime | not null                  |

* `author_id` references `users`
* `channel_id` references `direct_message_channels`
* index on `author_id`
* index on `channel_id`
* index on `chat-content`

# `server_members`

| column name  | datatype | details               |
|--------------|----------|-----------------------|
| `id`         | integer  | not null, primary key |
| `server_id`  | integer  | not null, indexed     |
| `member_id`  | integer  | not null, indexed     |
| `created_at` | datetime | not null              |
| `updated_at` | datetime | not null              |

* `server_id` references `servers`
* `member_id` references `users`
* index on `[:server_id, :member_id], unique: true`

# `text_channel_users`

| column name       | datatype | details               |
|-------------------|----------|-----------------------|
| `id`              | integer  | not null, primary key |
| `text_channel_id` | integer  | not null, indexed     |
| `user_id`         | integer  | not null, indexed     |
| `created_at`      | datetime | not null              |
| `updated_at`      | datetime | not null              |

* `text_channel_id` references `text_channels`
* `user_id` references `users`
* index on `[:text_channel_id, :user_id], unique: true`



