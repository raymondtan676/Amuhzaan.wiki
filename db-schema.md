# Postgres Database Schema

## `users'
| column name       | data type | details                   |   |   |
|-------------------|-----------|---------------------------|---|---|
| `id `             | bigint    | not null, primary key     |   |   |
| `username  `      | string    | not null, indexed, unique |   |   |
| `email  `         | string    | not null, indexed, unique |   |   |
| `password_digest` | string    | not null                  |   |   |
| `session_token`   | string    | not null, indexed, unique |   |   |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many products`
+ `has_many reviews`
+ `has_one cart`

## `products`
| column name   | data type | details                        |   |   |
|---------------|-----------|--------------------------------|---|---|
| `id `         | bigint    | not null, primary key          |   |   |
| `name`        | string    | not null                       |   |   |
| `description` | text      |                                |   |   |
| `price`       | float     | not null                       |   |   |
| `seller_id`   | bigint    | not null, indexed, foreign key |   |   |

+ index on `seller_id`
+ `belongs_to seller (references users)`
+ `belongs_to cart`
+ `has_many reviews`

## `reviews`
| column name  | data type | details                        |   |   |
|--------------|-----------|--------------------------------|---|---|
| `id `        | bigint    | not null, primary key          |   |   |
| `content`    | text      | not null                       |   |   |
| `rating`     | integer   | not null                       |   |   |
| `user_id`    | bigint    | not null, indexed, foreign key |   |   |
| `product_id` | bigint    | not null, indexed, foreign key |   |   |

+ composite index on `[product_id, user_id] (unique: true)`
+ `belongs_to user`
+ `belongs_to product`

## `carts`
| column name  | data type | details                        |   |   |
|--------------|-----------|--------------------------------|---|---|
| `id `        | bigint    | not null, primary key          |   |   |
| `user_id`    | bigint    | not null, indexed, foreign key |   |   |
| `product_id` | bigint    | not null, indexed, foreign key |   |   |
| `quantity`   | integer   | not null                       |   |   |

+ composite index on `[user_id, product_id] (unique: true)`
+ `has_many product`
+ `belongs_to user`