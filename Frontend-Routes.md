### Frontend Routes

Components are organized in the following manner:

* Root
  * App
    * NavBar
    * (main component)
    * Footer
            
The following routes, defined in App, will render components between NavBar and Footer.

* /
  * Splash
    * SearchForm
    * ReservationForm
    * RestaurantCarousel
    * AvailableLocations

* /search
  * SearchForm
  * SearchMap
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
      * ReviewsAggregates
      * ReviewsIndex
        * ReviewsItem
    * Favorite

* /restaurants/comfirmation
  * ReservationComfirmationForm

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

* /reviews/:create
  * ReviewForm

