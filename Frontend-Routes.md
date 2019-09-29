* Root
  * App
   * NavBar
   * Body
   * Footer

* /
   * Splash
*  Login
   * SessionForm
* Signup
  * SessionForm

* /users/:userId
    * ProfileComponent
 
* /locations
   * /locations/all
   * LocationList
   * /locations/:locationId
   * LocationShow

* /events
   * /events/new
    EventForm
   * /events/
    EventIndex
   * /events/:eventId
    EventShow
      
     (Will think of how to properly implement locations after going through google but the naive implementation is to allow users to pick a spot based off of a city first and then be able to pick events shown on google maps)