```
{
  entities: {
    Couches: {
      1: {
        id: 1,
        location: "san francisco",
        title: "blue couch",
        host: "and tony"
        hostId: 12,
      },
      2: {
        id: 2,
        location: "san francisco",
        body: "orange couch",
        host: "snorlax"
        hostId: 25,
      },
      3: {
        id: 3,
        location: "new york",
        body: "green couch",
        host: "bob"
        hostId: 11,
        likerIds: [25]
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw",
        authoredChirpIds: [1, 3],
        likedChirpIds: [1],
        
      },
      25: {
        id: 25,
        username: "blue_toucan",
        authoredChirpIds: [2],
        likedChirpIds: [1, 3],
        imgUrl: "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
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