# Backend Routes
## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `businesses`
* `GET /api/businesses` - returns the business information of all businesses and for the Search feature 
* `GET /api/businesses/:id` - returns the business information of an specific business and for the Search Business feature
### `reviews`
* `GET /api/reviews` - returns relevant reviews (filtered by data/params) 
* `GET /api/reviews/:id` - returns a review
* `POST /api/reviews` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review
### `marks`
* `POST /api/reviews/:review_id/marks` - marks a review
* `DELETE /api/reviews/:review_id/marks` - unmarks a review

Note: marks does not include a `GET` route because we will have these routes render the `api/reviews/show.json.jbuilder` view. See Sample State.