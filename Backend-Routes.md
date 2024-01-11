# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
+ `GET /api/users` - list of users for finding friends (filtered by `data`/`params`)
+ `GET /api/users/:id` - view user profile
+ `POST /api/users` - sign up
+ `PATCH /api/users/:id` - edit user profile

### `session`
+ `GET /api/session` - restore session
+ `POST /api/session` - sign in
+ `DELETE /api/session` - sign out

### `posts`
+ `GET /api/posts` - returns relevant posts (filtered by `data`/`params`)
+ `GET /api/posts/:id` - view a post
+ `POST /api/posts` - create a post
+ `PATCH /api/posts/:id` - edit a post
+ `DELETE /api/posts/:id` - remove a post

### `comments`
+ `GET /api/posts/:id/comments` - returns comments for a post
+ `GET /api/comments/:id` - view a comment
+ `POST /api/comments` - create a comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

### `friends`
+ `GET /api/users/:id/friends` - view a users' friends
+ `POST /api/friends` - friend a user
+ `DELETE /api/friends/:id` - unfriend a user