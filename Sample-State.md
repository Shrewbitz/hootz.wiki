```

{
  entities: {
   
    restaurants: {
      1: {
        id: 1,
        name: "Five Guys",
        ownerId: 6,
        hours: "10am - 6pm",
        location: "9 cherry street",
        website: "5guys.com",
        rating: 4.1,
        reviewCount: 44,
        pictureCount: 17
        reviews: [32,1,54,33,57...]
        photos: [2,5,6,4,21...]
        tags: [32,5]
      },
      2: {
        id: 2,
        name: "Popeye's",
        ownerId: 7,
        hours: "9am - 11pm"
        location: "2305 holland drive"
        website: "popeyes.com"
        rating: 3.7,
        reviewCount: 187
        pictureCount: 122
        reviews: [22,14,42...]
        photos: [15,92,48...]
        tags: [32,7]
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
        photos: [12..]
      },
      3: {
        id: 3
        restaurantId: 1
        userId: 6
        rating: 4
        body: "These burgers are delicious but a little expensive."
        date: 3/08/2020
        photos: [68...]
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