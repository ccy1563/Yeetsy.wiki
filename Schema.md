## Postgres Database Schema

## `users`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email`          | string    | not null, indexed, unique |
| `password_digest`| string    | not null                  |
| `session_token`  | string    | not null, indexed, unique |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique true

## `product`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `name`       | string    | not null                       |
| `price`      | float     | not null                       |
| `description`| text      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `user_id`
* index on `product_id`
* index on `price`

## `review`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null                       |
| `description`| text      | not null                       |
| `rating`     | integer   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
| `product_id` | integer   | not null, indexed, foreign key |

* index on `product_id`
* `product_id` references `products`

## `cart_product`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `quantity`  | integer   | not null                       |
| `created_at`| datetime  | not null                       |
| `updated_at`| datetime  | not null                       |
| `product_id`| integer   | not null, indexed, foreign key |

* index on `user_id`
* index on `product_id`
* index on `quantity`
* `product_id` references `products`