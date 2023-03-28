# Backend Routes
## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
* `GET /api/users/:id` - returns the user information
* `POST /api/users` - sign up

### `session`
* `GET /api/session` - restore session
* `POST /api/session` - login
* `DELETE /api/session` - log out

### `videos`
* `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
* `GET /api/users/:id/videos` - returns videos uploaded by a user
* `GET /api/videos/:id` - returns a video
* `POST /api/videos` - creates a video
* `PATCH /api/videos/:id` - edits a video
* `DELETE /api/videos/:id` - deletes a video

### `comments`
* `GET /api/videos/:video_id/comments` - returns comments relative to the video
* `POST /api/videos/:video_id/comments` - creates a comment on a specific video
* `DELETE /api/comments/:id` - deletes a comment
* `PATCH /api/comments/:id` - edits a comment

### `likes`
* `POST /api/videos/:video_id/like` - likes a video
* `POST /api/videos/:video_id/unlike` - unlikes a video
* `POST /api/videos/:video_id/dislike` - dislikes a video
* `POST /api/videos/:video_id/undislike` - undislike a video