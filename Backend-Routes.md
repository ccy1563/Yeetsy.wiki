## `HTML`
* `GET /` `StaticPagesController#root`

## `API endpoints`
## `users`
* `GET /api/users/:id` - returns the user's information when searched
* `POST /api/users` - sign up to create a new user
* `DELETE /api/users` - Delete a user
* `GET /api/users/search/` - search for users that match the search

## `session`
* `POST /api/session` - log in a user
* `DELETE /api/session` - log out a user

## `products`
* `GET /api/products` - returns all products
* `GET /api/products/:id` - returns a product's show page (the product listing)
* `GET /api/products/search/` - search for products that match the search

## `reviews`
* `GET /api/reviews/:id` - gets a specific review for a specific product
* `POST /api/reviews/:id` - creates a review for a specific product
* `PATCH /api/reviews/:id` - edits a specific review
* `DELETE /api/reviews/:id` - deletes a specific review

## `cart_products`
* `GET /api/cart_products` - returns all products in cart
* `POST /api/cart_products` - adds product to cart
* `DELETE /api/cart_products/:id` - remove product from cart
* `PATCH /api/cart_products/:id` - edit products in cart