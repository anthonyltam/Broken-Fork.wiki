```
{
  entities: {
    couches: {
      1: {
        id: 1,
        location: "san francisco",
        description: "blue couch",
        host: "and tony"
        hostId: 12,
      },
      2: {
        id: 2,
        location: "san francisco",
        description: "orange couch",
        host: "snorlax"
        hostId: 25,
      },
      3: {
        id: 3,
        location: "new york",
        description: "green couch",
        host: "bob"
        hostId: 11,
        likerIds: [25]
      }
    },
    users: {
      11: {
        id: 11,
        username: "feebo",
        couchIds: [1, 3]
        
      },
      25: {
        id: 25,
        username: "blue feebo",
        couchIds: [2],
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 1 }
}
```