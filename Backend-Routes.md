## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - for author information of the photos in home feed and galleries
* `POST /api/users` - for new users sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `photos`
* `GET /api/photos` - returns multiple photos in home feed or galleries (filtered by `data/params`)
* `GET /api/photos/:id` - view single photo
* `POST /api/photos` - upload a photo and relevant information
* `PATCH /api/photo/:id` - edit photo metadata
* `DELETE /api/photo/:id` - remove a photo

### `likes`
* `POST /api/photos/:photo_id/likes` - like a photo
* `DELETE /api/photos/:photo_id/likes` - unlike a photo

### `follows`
* `POST /api/users/:user_id/follows` - follow a user
* `DELETE /api/users/:user_id/follows` - unfollow a user

### `tags`
* `GET /api/tags` - get a number of tags
* `POST /api/tags` - create a new tag

### `tagging`
* `POST /api/photos/:photo_id/tags/:tag_id` - tag a photo
* `DELETE /api/photos/:photo_id/tags/:tag_id` - untag a photo

### `galleries`
* `GET /api/user/:user_id/galleries` - for the galleries index view of a certain user
* `GET /api/user/:user_id/galleries/:id` - single gallery view
* `POST /api/gallery` - create a gallery
* `PATCH /api/gallery/:id` - edit gallery(just title)
* `DELETE /api/gallery/:id` - remove a gallery

### `gallery_collections`
* `POST /api/photos/:photo_id/gallery/:gallery_id` - add a photo to gallery
* `DELETE /api/photos/:photo_id/gallery/:gallery_id` - remove a photo from gallery

### `comments`
* `GET /api/photo/:photo_id/comments` - get comments of a specific photo
* `POST /api/photo/:photo_id/comments` - comment a photo
* `PATCH /api/comment/:id` - edit a comment
* `DELETE /api/comment/:id` - remove a comment