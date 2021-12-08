# API design

(for example)

## Posts

### `GET /posts/<id>`

Get the details for a given forum post.

### `GET /posts/comments/<postid>`

Get the comments belonging to a forum post.

### `POST /posts/comments/<postid>`

Post a comment to a given forum post.

### `PUT /posts/comments/<commentid>`

Edit a given comment on a specific post.