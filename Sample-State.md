```js
{
entities: {
   users: {
     23: {
        id: 23,
        username: "black_canary",
        location_id: 3,
        hosted_events: [1, 11],
        joined_events: [3]
     }
     34: {
        id: 34,
        username: "totoro",
        location_id, 5,
        hosted_events: [],
        joined_events: [2, 4, 6]
     },
  },
   locations: {
      4: {
       name: "New York",
       coordinates: coordinates
     },
      6: {
       name: "San Francisco",
       coordinates: coordinates
     }
  },
   events: {
      12: {
        location_id: 5,
        attendees: [4, 6],        
        title: "Gathering for the rich and famous",
        body: "Don't come if your name is Gatsby"
       },
      7: {
        location_id: 2,
        attendees: [1, 2, 4]
        title: "Welcome one and all",
        body: "Looking for frappe enthusiasts to join us and our way of life"
       }
   },
   ui: {
      loading: true/false,
    },
   errors: {
      event: ["Sorry but that event is full"], ["Must have a title and body"]
      login: ["Incorrect username or password"]
      
   },
   session: { currentUserId: 10 }
}

```