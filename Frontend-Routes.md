## Frontend Routes
the initial plan for frontend routes looked like this:

+ `/`
  + `SplashPage`
+ `/signin`
  + `SessionForm`
+ `/signup`
  + `SessionForm`
+ `/feed`
  + `PostIndex`
    + `PostIndexItem`
+ `/users/`
    + `UserIndex`
+ `/users/:userId`
  + `ProfileComponent`
  + `PostIndex`
    + `PostIndexItem`
  + `FriendsIndex`
    + `FriendsIndexItem`
+ `/posts/new`
  + `PostForm`
+ `/posts/:postId`
  + `PostShow`
    + `CommentIndex`
      + `CommentIndexItem`
+ `/posts/:postId/edit`
  + `PostForm`
+ `/comments/new`
  + `CommentForm`
+ `/comments/:commentId`
  + `CommentShow`
+ `/comments/:commentId/edit`
  + `CommentForm`
