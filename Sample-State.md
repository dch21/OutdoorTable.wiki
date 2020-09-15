{
  entities: {
    restaurants: {
      1: {
        id: 1,
        name: "Taco Bell",
        description: "Not real tacos, but since you're here, you must be okay with that.",
        hours: "12AM-12AM",
        address: "123 Fake St",
        phone_number: "555-555-5555",
        diningStyle: "fast food",
        payment: ["AMEX," "Discover," "MasterCard," "Visa"],
        priceRange: "Under $10",
        diningStyle: "fast food",
        cuisine: "Mexican-American",
        publicTransit: "A,C,E", 
        dressCode: "Casual"
      },
    },
    users: {
      1: {
        id: 1,
        first_name: "John",
        reviews: []
        reservations: [5, 9],
        favorites: [1, 3, 10],       
      },
      4: {
        id: 4,
        first_name: "Joyce",
        reviews: [1]
        reservations: [],
        favorites: [], 
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reservation: ["Must include time of reservation", "Must indicate party size"]
  },
  session: { currentUserId: 11 }
}

