# API design

(for example)

## Posts

### `GET /posts/<id>`

Get the details for a given forum post.

### `GET /posts/<id>/comments`

Get the comments belonging to a forum post.

### `POST /posts/<id>/comments`

Post a comment to a given forum post.

### `PUT /posts/<id>/comments/<comment_id>`

Edit a given comment on a specific post.