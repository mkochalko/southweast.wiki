* `Root`

  * `App`

     * `NavBar`
     * (main component goes here)
     * `Footer`

The following routes, defined in `App`, will render components between the `NavBar` and `Footer`. 

* `/`

  * `Splash`

* `/login`

  * `SessionForm`

* `/signup`

  * `SessionForm`

* `/users/:userId`

  * `ProfileComponent`
  * `TripListComponent`
    * `TripComponent`
  * `WatchListComponent`
    * `TripComponent`
  * `PastTripComponent`
    * `TripComponent`

* `/trip/new` 

  * `TripForm`

* `/trip/:tripId`

  * `TripShow`

* `/trip/:tripId/edit`

  * `TripForm`

* `/flights/new`

  * `FlightForm`

* `/flights/show`

  * `FlightsIndex`

