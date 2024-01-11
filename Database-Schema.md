# Potential Database Schema
The database may end up looking something like this when it's done:
## `users` table
| **column**        | **type** | **details**                |
|-------------------|----------|----------------------------|
| `id`              | bigint   | not null, primary key      |
| `username`        | string   | not null, indexed, unique  |
| `email`           | string   | not null, indexed, unique  |
| `password_digest` | string   | not null                   |
| `session_token`   | string   | not null, indexed, unique  |
| `birthday`        | string   |                            |
| `status`          | string   |                            |
| `location`        | string   |                            |
| `bio`             | text     |                            |

- users have many posts, a One-to-Many relationship
- users have many comments, a One-to-Many relationship
- users have many friends(other users), a Many-to-Many relationship

## `posts` table
| **column**  | **type** | **details**                    |
|-------------|----------|--------------------------------|
| `id`        | bigint   | not null, primary key          |
| `author_id` | integer  | not null, indexed, foreign key |
| `body`      | bigint   | not null                       |

- posts belong to users, a Many-to-One relationship
- posts have many comments, a One-to-Many relationship

## `comments` table
| **column**  | **type** | **details**                    |
|-------------|----------|--------------------------------|
| `id`        | bigint   | not null, primary key          |
| `author_id` | bigint   | not null, indexed, foreign key |
| `post_id`   | bigint   | not null, indexed, foreign key |
| `body`      | text     | not null                       |

- comments belong to posts, a Many-to-One relationship
- comments belong to users, a Many-to-One relationship

## `friends` joins table
| **column**    | **type** | **details**                    |
|---------------|----------|--------------------------------|
| `id`          | bigint   | not null, primary key          |
| `friender_id` | bigint   | not null, indexed, foreign key |
| `friended_id` | bigint   | not null, indexed, foreign key |
