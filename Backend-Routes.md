# HTML
- `GET /` StaticPagesController#root
# API Endpoints
## users
- `POST /api/users`  sign up
## session
- `/api/session`  log in
- `/api/session`  log out
## restaurants
- `GET /api/restaurants`  returns an index of restaurants
- `GET /api/restaurants/:id`  returns a restaurant
- `POST /api/restaurants`  creates a restaurant
- `PATCH /api/restaurants/:id`  edits an existing restaurant
- `DELETE /api/restaurants/:id`  deletes a restaurant
## reviews
- `POST /api/restaurant/:restaurant_id/reviews`  write a review
- `DELETE /api/restaurant/:restaurant_id/reviews/:review_id`  delete a review
- `EDIT /api/restaurant/:restaurant_id/reviews/:review_id`  edit a review
## tags
- `POST /api/restaurant/:restaurant_id/tags`  add a tag
- `DELETE /api/restaurant/:restaurant_id/tags/tag_id`  delete a tag
## photos
- `POST /api/photo`  add a photo
- `DELETE /api/photo/photo_id`  delete a photo
