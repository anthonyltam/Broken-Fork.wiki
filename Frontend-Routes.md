- `Root`
  - `App`
  - `NavBar`
     - (main component goes here)
  - `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`.

- `/`
  - `Splash`
- `/login`
  - `SessionForm`
- `/signup`
  - `SessionForm`
- `/Restaurants`
  - `RestaurantIndex`
     - `RestaurantIndexItem` 
       - (reviews can be seen on this page)
       - (rezzies can be made on this page)

- `/Reservations`
  - `ReservationsIndex`
- `/users/:userId`
  - `ProfileComponent`
    - `Favorite Restaurants`




