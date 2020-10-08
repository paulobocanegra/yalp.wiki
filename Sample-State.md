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
        name: "For Shore.",
        bio: "Best Seafood in Town.",
        rating: 4.5,
        phoneNumber: '(925)390-8766',
        location: '1550 Locus St. Walnut Creek, CA 94597',
        hours: '11am to 11pm everyday',
        marks: 3,
      },
      2: {
        id: 2,
        name: "Heaven CupCakes",
        bio: "Angel made CupCakes that will take you to heaven.",
        rating: 5,
        phoneNumber: '(410)390-6687',
        location: '1550 Van Ness Av. San Francisco, CA 94109-4696',
        hours: '8am to 9pm everyday',
        marks: 3,
      },
     },
    reviews: {
      1: {
            id: 1,
            body: "This place is great! Service is excellent and the food is to die for.",
            marks: 3,
            authorId: 11,
            businessId: 1,
         }, 
      2: {
            id: 2,
            body: "The octopus here is great but stay away from the soups!",
            marks: 2,
            authorId: 25,
            businessId: 1,
        },
      3: {
            id: 3,
            body: "My new favorite dessert spot!",
            marks: 1,
            authorId: 25,
            businessId: 2,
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