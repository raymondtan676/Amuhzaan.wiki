```{
  "entities": {
    "users": {
      "11": {
        "id": 11,
        "username": "evil_mike"   
      },
      "25": {
        "id": 25,
        "username": "good_cookie"
      }
    },
    "products": {
      "1": {
        "id": 1,
        "name": "Cypberpunk 2077 Jacket",
        "description": "Awesome yellow jacket from the anime adaptation of Cyberpunk 2077",
        "price": 75.99,
        "reviews": [2, 5, 8]
      },
      "2": {
        "id": 2,
        "name": "Lighting in a Bottle",
        "description": "Plain old lighting in a bottle",
        "price": 1.99,
        "reviews": [4, 10, 11]
      }
    },
    "reviews": {
      "1": {
        "id": 1,
        "content": "It's just like it was shown in the anime!",
        "rating": 5,
        "userId": 25,
        "productId": 1
      },
      "2": {
        "id": 2,
        "content": "It was in fact a fart in a bottle!",
        "rating": 4,
        "userId": 11,
        "productId": 2
      }
    }
    "carts": {
      "1": {
        "id": 1,
        "userId": 25,
        "productId": [1, 3, 7]
      },
      "2": {
        "id": 2,
        "userId": 11,
        "productId": [2, 4, 7]
      }
    }
  },
  "ui": {
    "loading": false,
    "modal": false
  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "productForm": ["Product name cannot be blank", "Price must be a valid number"],
    "reviewForm": ["Review content cannot be blank", "Rating must be between 1 and 5"]
  },
  "session": {
    "currentUserId": 25
  }
}
```