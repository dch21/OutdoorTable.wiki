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

* /restaurant/:id
  * RestaurantComponent
    * ReservationForm
    * RestaurantInfo
    * RestaurantInfoSidebar
    * Map
    * Menu 
    * Reviews
    * Favorite

