# Backend Routes

`users`
+ `GET /api/users` - Home page
+ `POST /api/users` - Sign Up

`session`
+ `GET /api/session` - Restores session
+ `POST /api/session` - Sign in
+ `DELETE /api/session` - Sign out

`products`
+ `GET /api/products` - Returns a catalog of products
+ `GET /api/products/:product_id` - Retrieve information about a specific product

`reviews`
+ `GET /api/reviews` - Returns a list of reviews on a product
+ `POST /api/reviews` - Creates a new review
+ `PATCH /api/reviews/:id` - Edits a review
+ `DELETE /api/reviews/:id` - Removes a review

`carts`
+ `GET /api/users/:user_id/carts` - Retrieve the user's shopping cart
+ `GET /api/users/:user_id/carts/:carts_id` - Create a new shopping cart for the user identified

`cart_items`
+ `POST /api/carts/:carts_id/products/:product_id` - Add product(s) to user's cart
+ `PATCH /api/carts/:carts_id/products/:product_id` - Edits product from user's cart
+ `DELETE/api/carts/:carts_id/products/:product_id` - Removes product from user's cart

`categories`
+ `GET /api/categories` - Displays all available categories
+ `GET /api/categories/:id` - Returns a single category