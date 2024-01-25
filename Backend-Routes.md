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

## not implemented

### `comments`
+ `GET /api/comments/:id` - view a comment
+ `POST /api/comments` - create a comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - remove a comment

### `friends`
+ `POST /api/friends` - friend a user
+ `DELETE /api/friends/:id` - unfriend a user

as reported by rails: 
```
                         Prefix Verb   URI Pattern                                                                                       Controller#Action
                           root GET    /                                                                                                 static_pages#frontend_index
             rails_health_check GET    /up(.:format)                                                                                     rails/health#show
                  api_analytics GET    /api/analytics(.:format)                                                                          api/analytics#show {:format=>:json}
                      api_users GET    /api/users(.:format)                                                                              api/users#index {:format=>:json}
                                POST   /api/users(.:format)                                                                              api/users#create {:format=>:json}
                       api_user GET    /api/users/:id(.:format)                                                                          api/users#show {:format=>:json}
                                PATCH  /api/users/:id(.:format)                                                                          api/users#update {:format=>:json}
                                PUT    /api/users/:id(.:format)                                                                          api/users#update {:format=>:json}
                    api_session GET    /api/session(.:format)                                                                            api/sessions#show {:format=>:json}
                                DELETE /api/session(.:format)                                                                            api/sessions#destroy {:format=>:json}
                                POST   /api/session(.:format)                                                                            api/sessions#create {:format=>:json}
                      api_posts GET    /api/posts(.:format)                                                                              api/posts#index {:format=>:json}
                                POST   /api/posts(.:format)                                                                              api/posts#create {:format=>:json}
                       api_post GET    /api/posts/:id(.:format)                                                                          api/posts#show {:format=>:json}
                                PATCH  /api/posts/:id(.:format)                                                                          api/posts#update {:format=>:json}
                                PUT    /api/posts/:id(.:format)                                                                          api/posts#update {:format=>:json}
                                DELETE /api/posts/:id(.:format)                                                                          api/posts#destroy {:format=>:json}
                   api_comments POST   /api/comments(.:format)                                                                           api/comments#create {:format=>:json}
                    api_comment GET    /api/comments/:id(.:format)                                                                       api/comments#show {:format=>:json}
                                PATCH  /api/comments/:id(.:format)                                                                       api/comments#update {:format=>:json}
                                PUT    /api/comments/:id(.:format)                                                                       api/comments#update {:format=>:json}
                                DELETE /api/comments/:id(.:format)                                                                       api/comments#destroy {:format=>:json}
                    api_friends POST   /api/friends(.:format)                                                                            api/friends#create {:format=>:json}
                     api_friend DELETE /api/friends/:id(.:format)                                                                        api/friends#destroy {:format=>:json}
                      api_likes POST   /api/likes(.:format)                                                                              api/likes#create {:format=>:json}
                            api DELETE /api/posts/:postId/likes(.:format)                                                                api/likes#destroy {:format=>:json}
                                GET    /*path(.:format)                                                                                  static_pages#frontend_other
```