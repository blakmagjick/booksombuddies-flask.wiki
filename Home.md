# API design

(for example)

## Posts

### `GET /posts/<id>`

Get the details for a given forum post.

## Comments

### `GET /posts/comments/`

Get all the comments. Only used for frontend initial fetch.

### `GET /posts/comments/<postid>`

Get the comments belonging to a forum post.

### `POST /posts/comments/<postid>`

Post a comment to a given forum post.

### `GET /posts/comments/<commentid>`

Show a given comment.

### `PUT /posts/comments/<commentid>`

Edit a given comment.

### `DELETE /posts/comments/<commentid>`

Delete a given comment.