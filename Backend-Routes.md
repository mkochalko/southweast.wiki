# HTML 

  * `GET / StaticPagesController#root`

# API Endpoints 

## `users`

  * `GET /api/users` - returns all the information for the user as well as the trips and watched flights associated with that user
  * `POST /api/users` - sign up

## `session`

  * `POST /api/session` - log in
  * `DELETE /api/session` - log out 

## `flights`

  * `GET /api/flights` - returns flight index
  * `GET /api/flights/:flight_id` - returns flight info


## `trips`

  * `POST /api/trips` - Book new trip
  * `GET /api/trips/:trip_id` - Returns trip info
  * `PATCH /api/trips/:trip_id` - Edits Trip info
  * `DELETE /api/trips/:trip_id` - Delete Trip

## `watch_list` 

  * `POST /api/flights/:flight_id/watch` - add flight to watchlist 
  * `DELETE /api/flights/:flight_id/watch` - remove from watchlist 