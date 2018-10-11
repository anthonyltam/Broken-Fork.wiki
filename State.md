```
{
  entities: {

    restaurants: {
      1: {
        id: 1,
        name: 'feebo'
        location: "san francisco",
        description: "feebo food",
        tables: 5,
        cuisines: italian,
        hours_of_operation: 5-6
      },
      2: {
        id: 2,
        name: 'feebee'
        location: "san francisco",
        description: "orange feebo",
        tables: 1,
        cuisines: burgers,
        hours_of_operation: 1-2

      },
      3: {
        id: 3,
        name: 'feeeboooooo'
        location: "new york",
        description: "green feebo",
        tables: 100,
        cuisines: french,
        hours_of_operation: 11-9
      }
    },

    users: {
      11: {
        id: 11,
        username: "feebo",
        reviews: [1, 3],
        location: 'sf'
      },
      25: {
        id: 25,
        username: "blue feebo",
        reviews: [2],
        location: 'sf'
      }
    },
    
    reviews: {
      1: {
         id: 1,
         user_id: 1,
         body: 'asdf'
      },
      2: {
         id: 2,
         user_id: 2,
         body: 'asdf'
      }
    },

    favorites: {
      1: {
         user_id: 1,
         restaurant_id: 2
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