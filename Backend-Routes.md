# Backend Routes
## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
* `GET /api/users/:userId` - returns the user information
* `POST /api/users` - sign up

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - login
* `DELETE /api/session` - log out

### `videos`
* `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
* `GET /api/videos/:videoId` - returns a video
* `POST /api/videos/new` - creates a video
* `PATCH /api/videos/:videoId` - edits a video
* `DELETE /api/videos/:videoId` - deletes a video

### `comments`
* `POST /api/comments` - creates a comment on a specific video
* `DELETE /api/comments/:commentId` - deletes a comment from a specific video
* `PATCH /api/comments/:commentId` - edits a comment from a specific video

### `likes`
* `POST /api/likes/:likeId` - likes a specific video
* `DELETE /api/likes/:likeId` - remove a like from a specific video
* `POST /api/likes/:dislikeId` - dislikes a specific video
* `DELETE /api/likes/:dislikeId` - remove a dislike from a specific video