### Frontend Routes

Components are organized in the following manner:

* Root
  * App
    * NavBar
      * /login
        * LoginComponent
      * /signup
        * SignupComponent
    * (main component)
    * Footer
            
The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
    * ReservationForm
    * BookTablePanel

* /index
  * RestaurantIndex
    * RestaurantIndexItem

* /restaurants/:id
  * RestaurantComponent
    * ReservationForm
    * RestaurantOverview
    * RestaurantInfoSidebar
    * Map
    * Photos
    * Menu 
    * Reviews
    * Favorite

* /reservations/:id/new
  * ReservationForm

* /reservations/:id/edit  
  * EditReservationForm

* /users/:id
  * ProfileComponent
    * ReservationsIndex
      * ReservationIndexItem
    * FavoritesIndex
      * FavoritesIndexItem

* /users/:id/reservations
  * ReservationsIndex
    * ReservationIndexItem

* /reviews/:id/new
  * ReviewForm

* /reviews/:id/edit  
  * EditReviewForm


