# HTML
- `GET /` StaticPagesController#root
# API Endpoints
## users
 - `GET /api/users` - returns the user information of displayed chirps and for the User Search - ## feature
- `POST /api/users` - sign up
## session
- `/api/session` - log in
- `/api/session` - log out
## restaurants
- `GET /api/restaurants` - returns relevant chirps (filtered by data/params)
- `GET /api/restaurants/:id` - returns chirp
- `POST /api/restaurants` - creates a chirp
- `PATCH /api/restaurants/:id` - edit a chirp
- `DELETE /api/estaurants/:id` - remove a chirp
## reviews
- `POST /api/restaurant/:restaurant_id/review` - write a review
- `DELETE /api/restaurant/:restaurant_id/review` - delete a review
- `EDIT /api/restaurant/:restaurant_id/review` - edit a review
## restaurant-tags
- `POST /api/restaurant/:restaurant_id/tags` - add a tag
- `DELETE /api/restaurant/:restaurant_id/tags` - delete a tag
- `EDIT /api/restaurant/:restaurant_id/tags` - edit a tag

