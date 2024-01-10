# Redux State

lipu sinpin will use redux to manage frontend state. Here's an example of what the state of the application may look like:

## Example of potential state
```js
{
  entities: {
    users: {
      byId: {
        1: {
          id: 1,
          username: "user1",
          email: "user1@example.com",
          pfp_url: "/path/to/pfp1.jpg",
          birthday: "1990-01-01",
          status: "active",
          location: "City1",
          bio: "User 1's bio"
        },
        2: {
          id: 2,
          username: "user2",
          email: "user2@example.com",
          pfp_url: "/path/to/pfp2.jpg",
          birthday: "1995-05-05",
          status: "inactive",
          location: "City2",
          bio: "User 2's bio"
        },
      },
      allIds: [1, 2],
    },
    posts: {
      byId: {
        101: {
          id: 101,
          author_id: 1,
          body: "Post body 1"
        },
        102: {
          id: 102,
          author_id: 2,
          body: "Post body 2"
        },
      },
      allIds: [101, 102],
    },
    comments: {
      byId: {
        1001: {
          id: 1001,
          author_id: 1,
          post_id: 101,
          body: "Comment on post 101"
        },
        1002: {
          id: 1002,
          author_id: 2,
          post_id: 102,
          body: "Comment on post 102"
        },
      },
      allIds: [1001, 1002],
    },
  },
    ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Invalid credentials."],
    postForm: ["Character limit exceeded."],
  },
  session: {
    currentUserId: 1
  },
}

```