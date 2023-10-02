# Backend Routes

`users`
+ `GET /api/users` - Home page
+ `POST /api/users` - Sign Up

`session`
+ `POST /api/session` - Sign in
+ `DELETE /api/session` - Sign out

`products`
+ `GET /api/products` - All products
+ `GET /api/products/:product_id` - One product

`reviews`
+ `GET /api/reviews` - All reviews
+ `POST /api/reviews` - Create review
+ `PATCH /api/reviews/:id` - Update review
+ `DELETE /api/reviews/:id` - Delete review

`carts`
+ `GET /api/users/:user_id/carts` - One cart
+ `GET /api/users/:user_id/carts/:carts_id` - Create cart

`cart_items`
+ `POST /api/carts/:carts_id/products/:product_id` - Add product to cart
+ `PATCH /api/carts/:carts_id/products/:product_id` - Update product from cart
+ `DELETE/api/carts/:carts_id/products/:product_id` - Delete product from cart

