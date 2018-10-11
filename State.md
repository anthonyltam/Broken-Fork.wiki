```
{
  entities: {

    restaurants: {
      1: {
        id: 1,
        name: 'feebo'
        location: "san francisco",
        description: "feebo food",
        userId: 12
      },
      2: {
        id: 2,
        name: 'feebee'
        location: "san francisco",
        description: "orange feebo",
        userId: 25
      },
      3: {
        id: 3,
        name: 'feeeboooooo'
        location: "new york",
        description: "green feebo",
        userId: 11
      }
    },

    users: {
      11: {
        id: 11,
        username: "feebo",
        reviews: [1, 3]
      },
      25: {
        id: 25,
        username: "blue feebo",
        reviews: [2],
      }
    },
    
    reviews: {
      1: {
         id: 1,
         username: 'avojadosAllDay',
         user_id: 1
      },
      2: {
         id: 2,
         username: 'baconlover123',
         user_id: 2
      }
    },

    favorites: {
      1: {
         user_id: 1,
         restaurant_id: '2'
      },
      2: {
         user_id: 2,
         restaurant_id: 4
      }
    }
  },

  ui: {
    loading: true/false,
    modal
  },

  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },

  session: { currentUserId: 1 }
}
```