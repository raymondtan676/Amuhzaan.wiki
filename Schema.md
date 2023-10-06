# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id `             | bigint    | not null, primary key     |
| `username  `      | string    | not null, indexed, unique |
| `email  `         | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many cart_items`
+ `has_many reviews`

## `products`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id `         | bigint    | not null, primary key          |
| `name`        | string    | not null                       |
| `description` | text      |                                |
| `price`       | float     | not null                       |
| `seller_id`   | bigint    | not null, indexed, foreign key |

+ `has_many reviews`
+ `has_many cart_items`

## `reviews`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id `        | bigint    | not null, primary key          |
| `content`    | text      | not null                       |
| `rating`     | integer   | not null                       |
| `user_id`    | bigint    | not null, indexed, foreign key |
| `product_id` | bigint    | not null, indexed, foreign key |

+ composite index on `[product_id, user_id] (unique: true)`
+ `validates :rating, numericality: { in: 1..5 }`
+ `belongs_to user`
+ `belongs_to product`

## `cart_items`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id `        | bigint    | not null, primary key          |
| `purchased ` | boolean   | not null, default: false       |
| `quantity `  | integer   | not null                       |
| `user_id`    | bigint    | not null, indexed, foreign key |
| `product_id` | bigint    | not null, indexed, foreign key |
| `quantity`   | integer   | not null                       |

+ composite index on `[user_id, product_id] (unique: true)`
+ `validates :purchased, inclusion: { in: [true, false] }`
+ `validates :quantity , numericality: { in: 1..9 }`
+ `belongs_to product`
+ `belongs_to user`