## `HTML`
* `GET /` `StaticPagesController#root`

## `API Endpoints`
## `Users`
* `GET /api/users/:id` - returns the user's information when searched
* `POST /api/users` - sign up to create a new user
* `DELETE /api/users/` - Delete a user

## `Session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `Products`
* `GET /api/products` - returns all products
* `GET /api/products/:id` - returns a product's show page (the product listing)

## `Reviews`
* 'GET /api/products/:product_id/reviews/` - gets back all reviews for a specific product
* `GET /api/reviews/:id/` - gets a specific review for a specific product
* `POST /api/reviews/:id/` - creates a review for a specific product
* `PATCH /api/reviews/:id/` - edits a review
* `DELETE /api/reviews/:id` - deletes a review

## `Cart_Products`
* `GET /api/cart_products/:id` - returns a specific product from cart
* `GET /api/cart_products` - returns all products in cart
* `POST /api/cart_products` - adds product to cart
* `DELETE /api/cart_products/:id` - remove product from cart