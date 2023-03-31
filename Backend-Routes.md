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
* `GET /api/users/:videoId/videos` - returns videos uploaded by a user
* `GET /api/videos/:videoId` - returns a video
* `POST /api/videos` - creates a video
* `PATCH /api/videos/:videoId` - edits a video
* `DELETE /api/videos/:videoId` - deletes a video

### `comments`
* `GET /api/comments` - returns comments relative to the video
* `POST /api/comments` - creates a comment on a specific video
* `DELETE /api/comments/:commentId` - deletes a comment from a specific video
* `PATCH /api/comments/:commentId` - edits a comment from a specific video

### `likes`
* `POST /api/likes/:likeId` - likes a specific video
* `DELETE /api/unlikes/:likeId` - remove a like from a specific video
* `POST /api/dislikes/:dislikeId` - dislikes a specific video
* `DELETE /api/undislikes/:dislikeId` - remove a dislike from a specific video