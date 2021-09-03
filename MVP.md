# MVP List #
* Yeetsy is a clone of Etsy - an e-commerce site that allow users to sell what they make. It's like amazon except you sell what you make!

## 1. Hosting on Heroku (0.5 days) ##

## 2. Authentication (2 days) ##
* Users can sign up for new accounts, sign in to existing accounts, and log out from the current user
* Users can use a demo login with full access to the site rather than creating a new account
* Users cannot use certain features without logging in (selling, comment/review)
* Users can make searches of goods and sellers without logging in.
* Users should be able to see a selection of products from this homepage
* Products can be clicked and redirects to the product page (product listings)

## 3. Product Listings (2 days) ##
* Does not need to be logged in
* Users can have miscellaneous options for each item as additional features on the product page such as:
   * Dropdown for color
   * Textarea for name of recipient
   * Etc...
* Possible additional features:
   * Users that choose buy it now will be led to the checkout
   * Users that choose add to cart will add the item to the cart where more items can be added before check out

## 4. Shopping Cart (2 days) ##
* Products can be added to shopping cart regardless of login status
* Users will be asked to sign up or log in if not logged in during checkout
* Users can change quantity of item using the dropdown
* User can remove items using the link

## 5. Comments / Reviews (2 days) ##
* Users will be able to create, read, update comments/reviews (cannot delete comment/reviews)
* Comments/reviews will appear in the product's show page
* Users will be able to give a rating for a product they purchased as well as provide a more detailed review below the rating
* Users must be logged in

## 6. Search (2 days) ##
* Users can search for sellers by their username
* Users can search for products
* The current string and results for other users or goods display in search suggestions
* Clicking the search string or pressing enter takes you to a search landing page with sections for matching users and goods
* Does not need to be logged in

## 7. Production README (0.5 days) ##

## Bonus ##
* Categories
   * Multiple different categories are listed as columns in the header as links
   * Hovering over categories should display dropdown menu listing sub-categories
   * Clicking sub-category should redirect to the category page
* Favorites
   * Favorite button should appear as a heart icon next to the search bar in the header
   * Clicking it should redirect to the favorite page
   * Every product page should have the heart favorite icon in the upper right corner of the product image
      * the icon appears when the picture is hovered over in both index and show pages