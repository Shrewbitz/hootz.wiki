```

{
  entities: {
    users: {
      6: {
        id: 5,
        username: "DrSammy",
      },
      7: {
        id: 7,
        username: "fewdreview",
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: "Five Guys",
        ownerId: 6,
        hours: "10am - 6pm"
        location: "9 cherry street"
      },
      2: {
        id: 2,
        name: "Popeye's",
        ownerId: 7,
        hours: "9am - 11pm"
        location: "2305 holland drive"
      },
    },
    reviews: {
      1: {
        id: 1
        restaurantId: 2
        userId: 6
        rating: 2
        body: "the chicken is cold. :("
        date: 3/10/2020
      },
      3: {
        id: 3
        restaurantId: 1
        userId: 6
        rating: 4
        body: "These burgers are delicious but a little expensive."
        date: 3/08/2020
      },
    }
    photos: {
      15: {
        id: 15
        userId: 6
        restaurantId: 2
        reviewId: 1
        photoUrl: "www.chiken.com"
      },
      3: {
        id: 18
        userId: 7
        restaurantId: 1
        reviewId: 3
        photoUrl: "www.burgerjpg.com"
      },
    }    
    tags: {
      4: {
        id: 4
        restaurantId: 2
        tagId: "chicken"
      },
      5: {
        id: 5
        restaurantId: 2
        tagId: "fastfood"
      },
    }  
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
    RestaurantForm: ["Restaurant must have a name"]
  },
  session: { currentUserId: 25 }
}