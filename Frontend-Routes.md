# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/account`

### User Profile Page

This page will be the hub for the register user to do all of the CRUD work. They will have a menu with access to all their products for ease of creating, editing, deleting.
> This will be the main hub for any creating, updating, and deleting on the site.

## `/account_products`

### User's products page

This page will show a list of all the products the user owns and allow for creating new products along with edit and deleting of current items.

* `GET /products/my-products`
* `POST /products/my-products`
* `DELETE /products/my-products`

## `/account_products/new-product`

### New Product Form Page

This page displays a form with which a logged in user can create a new product to be sold

* `GET /products/new-product`
* `POST /products/new-product`

## `/account_products/:product_id`

### product's detail page

This page will allow the user to edit the item's information

* `GET /products/:product_id`
* `PUT /products/:product_id`
* `DELETE /products/:product_id`

## `/account_categories`

### User's Categories page

This page will show a list of all categories on the website and allow for creating new products along with edit and deleting of current categories.

* `GET /categories`
* `POST /categories`

## `/account_categories/:category_id`

### category detail page

This page will allow the user to edit the category's information

* `PUT /categories/:id`
* `DELETE /categories/:id`

## `/account_reviews`

### A page that displays all of the reviews a user has posted

This will show a list of reviews with the ability to edit or delete them

* `GET /reviews`
* `PUT /reviews`
* `DELETE /reviews`

## `/`

### Home Page

This page will display an 'About Me' section that will display a picture of the owner along with a quick summary of his business. Underneath that it will display a quick list of top products with a shop now button that directs the user to the products page.

* `GET /`

## `/products`

### View All Products page

This page will display all the products and have the categories to the left of it for specific shopping options

* `GET /products`
* `GET /categories`

## `/products/:product_id`

### Product Detail Page

This page displays the specific details of a product, including it's images, list date, pricing, category, and all of the products review data. The user is able to view the product details, add a product to their favorites, and add a product to their cart. If the user has purchased the product already, the user will have the information to leave a review for the product or edit/delete an existing review if the user has not done so.

* `GET /products/:product_id`

## `/special-order`

### submit a contact form to request a special order

This page will allow visitors to request a specific order by submitting a contact form 

## `/products/category/category_id`

### Individual Category page
> This page will only display products from this category

* `GET /categories/:category_id`

## `/products/:product_id/review-form`

### Review Form Page

This page displays a form with which a user can leave a review on a specified product _if the user has not already left a review on this product. If a user has reviewed the specified product already, they can update their review on this page.

* `GET /products/:product_id/review-form`
* `POST /products/:product_id/review-form`

## `/shopping-cart`

### Shopping Cart Page

This page displays all of the products currently in the user's shopping cart. The user has the option to delete any products from their cart, adjust quantities, and "complete" their purchase.

* `GET /shopping-cart`
* `PUT /shopping-cart`
* `DELETE /shopping-cart`

## `/favorites`

## Favorites Page

This page displays all of the logged in users Favorited products. The user can view all favorites, and will have the option to remove products from their favorites or add products to their cart from this page.

* `GET /favorites`
* `DELETE /favorites`
