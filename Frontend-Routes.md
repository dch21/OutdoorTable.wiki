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
    * SearchForm
    * ReservationForm
    * RestaurantCarousel

* /index/search
  * SearchForm
  * ReservationForm
  * RestaurantIndex
    * RestaurantIndexItem

* /restaurants/:id
  * RestaurantComponent
    * RestaurantHeader
    * ReservationForm
    * RestaurantOverview
    * RestaurantInfoSidebar
    * Map
    * Photos
    * Menu 
    * Reviews
      * ReviewsHeader
      * ReviewsIndex
        * ReviewsItem
    * Favorite

* /restaurants/:id/reservation
  * ReservationForm

* /reservations/:id/edit  
  * EditReservationForm

* /reservations/:id/  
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


