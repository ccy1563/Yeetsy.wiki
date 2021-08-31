## `Organization for Frontend Components:`
* `Root`
   * `App`
      * `NavSidebar`
         * `NavLinks`
      `[ Main Component ]`

## `If not logged in:`
* `/login`
   * `SessionForm`
* `/signup`
   * `SessionForm`

## `Either`
* `/`
   * `Splash`
* `/products/:productId`
   * `ProductShow`
   * `ProductIndex`
      * `ProductIndexItem`
   * `ProductForm`
* `/reviews/:reviewId`
   * `ReviewShow`
   * `ReviewIndex`
      * `ReviewIndexItem`

## `if logged in:`
* `/ (exact)`
   * `Splash`
* `/home`
   * `Splash`
* `/reviews/:reviewId`
   * `ReviewForm`
* `/cart/:cartId`
   * `CartIndex`
      * `CartIndexItem`
   * `CartForm`