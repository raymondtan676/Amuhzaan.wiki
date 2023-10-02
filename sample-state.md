```{
  entities: {
    users: {
      11: {
        id: 11,
        username: "evil_mike", 
        email: "not_evil_mike@example.com",
        reviews: [1, 3, 45]
      }
    },
    products: {
      1: {
        id: 1,
        category: "Clothing and Fashion"
        name: "Cypberpunk 2077 Jacket",
        description: "Awesome yellow jacket from the anime adaptation of Cyberpunk 2077",
        price: 75.99,
        rating: 4.2,
        reviews: [2, 5, 8]
      }
    },
    reviews: {
      1: {
        id: 1,
        title: "It was money well spent!"
        content: "It's just like it was shown in the anime!",
        rating: 5,
        userId: 25,
        productId: 1
      }
    }
    carts: {
      1: {
        id: 1,
        userId: 25,
        productId: [1, 3, 7]
      }
    }
  },
  "ui": {
    "loading": false,
    "modal": false
  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "reviewForm": ["Review content cannot be blank", "Rating must be between 1 and 5"]
  },
  "session": {
    "currentUserId": 41
  }
}
```