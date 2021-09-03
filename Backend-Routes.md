## `HTML`
* `GET /` `StaticPagesController#root`

## `API Endpoints`
## `Users`
* `GET /api/users` - returns the user information when searched
* `POST /api/users` - sign up

## `Session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `Products`
* `GET /api/products` - returns relevant products
* `GET /api/products/:id` - returns a product

## `Reviews`
* `GET /api/products/:id/reviews` - gets a review for a specific product
* `POST /api/products/:id/reviews` - creates a review for a specific product
* `PATCH /api/reviews/:id` - edits a review
* `DELETE /api/reviews/:id` - deletes a review

## `Cart_Products`
* `GET /api/cart_products/:id` - returns a specific product from cart
* `GET /api/cart_products` - returns all products in cart
* `POST /api/cart_products` - adds product to cart
* `DELETE /api/cart_products/:id` - remove product from cart