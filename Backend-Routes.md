# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints

## user
* `GET` `/api/users` - returns the user information of displayed posts and for the User Search feature
* `POST` `/api/users` - sign up

## session
* `POST` `/api/session` - log in
* `DELETE` `/api/session` - log out

## posts
* `GET` `/api/posts` - returns all posts from logged in user
* `GET` `/api/posts/:id` - returns post per id
* `POST` `/api/posts` - creates a post
* `PATCH` `/api/chirps/:id` - edit a post per id
* `DELETE` `/api/chirps/:id` - delete a post per id

## likes
* `POST` `/api/likes` - like a post
* `DELETE` `/api/likes/:id` - unlike a post
