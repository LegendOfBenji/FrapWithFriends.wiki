## Users

* **GET** /api/users - Returns user information on their dashboard such as joined events, locations,
* **POST** /api/users- sign up
* **PATCH** /api/users - edit user information
* **DELETE** /api/users - cancel an account


## Session

* **POST** /api/session - log in
* **DELETE*** /api/session - log out

## Events (tenative)
* **GET** /api/:location_id/events - shows all locations for that event
* **POST** /api/:location_id/events/:id - join an event
* **POST** /api/:location_id/events/:owner_id host an event
* **DELETE** /api/:location_id/events/:id - Unhost an event
* **DELETE** /api/:location_id/events/:id/:user_id - Unjoin an event
 

## Locations
* **POST** /api/location/:id - Get a location for the user
* **PATCH** /api/location/:id - Change location

