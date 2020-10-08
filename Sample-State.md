```js
{
  entities: {
    users: {
      11: {
        id: 11,
        userName: "Karen", 
        email: "bring_me_the_manager@awfulreviews.com"
      },
      25: {
        id: 25,
        userName: "Crystal",
        email: "gucci_flops@notips.com"
      },
    }
    businesses: {
      1: {
        id: 1,
        ownerId: 11,
        name: "For Shore.",
        bio: "Best Seafood in Town."
        marks: 3,
      },
      2: {
        id: 2,
        ownerId: 25,
        name: "Heaven CupCakes",
        bio: "Angel made CupCakes that will take you to heaven."
        marks: 3,
      },
     },
    reviews: {
      1: {
            id: 1,
            body: "This place is great! Service is excellent and the food is to die for.",
            marks: 3,
            authorId: 11,
         }, 
      2: {
             id: 2,
             body: "The octopus here is great but stay away from the soups!",
             marks: 2,
             authorId: 25,
        },
      3: {
            id: 3,
            body: "My new favorite dessert spot!",
            marks: 1,
            authorId: 25,
          }, 
        },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}