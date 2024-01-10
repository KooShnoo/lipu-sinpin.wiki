# Potential Database Scehema
The database may end up looking something like this when it's done:
## `users` table
| **column**        | **type** | **details**                |
|-------------------|----------|----------------------------|
| `id`              | bigint   | not null, primary key      |
| `username`        | string   | not null, indexed, unique  |
| `email`           | string   | not null, indexed, unique  |
| `password_digest` | string   | not null                   |
| `session_token`   | string   | not null, indexed, unique  |
| `pfp_url`         | string   | pfp means"profile picture" |
| `birthday`        | string   |                            |
| `status`          | string   |                            |
| `location`        | string   |                            |
| `bio`             | text     |                            |

## `posts` table
| **column**  | **type** | **details**                    |
|-------------|----------|--------------------------------|
| `id`        | bigint   | not null, primary key          |
| `author_id` | integer  | not null, indexed, foreign key |
| `body`      | bigint   | not null                       |

## `comments` table
| **column**  | **type** | **details**                    |
|-------------|----------|--------------------------------|
| `id`        | bigint   | not null, primary key          |
| `author_id` | bigint   | not null, indexed, foreign key |
| `post_id`   | bigint   | not null, indexed, foreign key |
| `body`      | text     | not null                       |

## `friends` joins table
| **column**    | **type** | **details**                    |
|---------------|----------|--------------------------------|
| `id`          | bigint   | not null, primary key          |
| `friender_id` | bigint   | not null, indexed, foreign key |
| `friended_id` | bigint   | not null, indexed, foreign key |
