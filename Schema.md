## Postgres Database Schema

## Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| firstname       | string    | not null                  |
| lastname        | string    | not null                  |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique true

## Product
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| price       | integer   | not null                       |
| description | text      | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
| seller_id   | integer   | not null, indexed, primary key |
| product_id  | integer   | not null, indexed, primary key |

* index on user_id
* index product_id
* seller_id references users

## Review
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| name        | string    | not null                       |
| price       | integer   | not null                       |
| description | text      | not null                       |
| rating      | float     | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
| buyer_id   | integer   | not null, indexed, primary key |

* index on seller_id
* buyer_id references users

## Cart_product
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| quantity    | integer   | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |
| buyer_id     | integer   | not null, indexed, primary key |
| product_id  | integer   | not null, indexed, primary key |

* index on user_id
* index product_id
* buyer_id references users
* product_id references products