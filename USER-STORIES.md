# Users
***
## Sign Up
* As an unregistered user I want to be able to sign up for the website via a sign-up form.
  * When prompted with a modal to sign up:
    * I would like to be able to enter my email, preferred username and password, first and last name, age, select a style, and subscribe to notifications via email.
    * I would like the website to automatically log me in upon signing up via the sign-up form.
  * When I enter invalid data on the sign-up form:
    * I would like the modal to inform me of the validation errors without the information being removed from the form.

## Log in
* As an registered user I want to be able to log into the website via a login form.
  * When prompted with a modal to log in:
    * I would like to be able to enter my username or email along with my password to gain access.
    * I would like the website to log me in and to use the websites full functionality.
  * When I enter invalid data on the log-in form:
    * I would like the modal to inform me of the validation errors with the password being removed and the rest of the information persisting.
    
## Demo User
* As an unregistered user I would like to be able to click a button labeled "Demo User" to gain access as a normal user for site testing.
  * When on the login modal:
    * I can click on the demo user button to log in.

## 1. Products
### Create Products
* As a registered authorized user I want to be able to create products.
  * When navigating to the new product page I would like to be able to add product information
    * Needed product information consist of name, description, dimensions, images, and whether it's customizable
* As an unauthorized user I don't want to be able to create a product.

### Viewing Products
* As a user, logged in or out, I want to be able to view the product's page
  * When a product is click I would like to be navigated to a product page dedicated to the product I clicked
    * On a product's page:
      * I would like to be able to view name, images, descriptions and dimensions of the product
      * I would like to be able to like the product or add it to cart.
      * I would like to be able to view the reviews of the product.

### Updating Product Info
* As a registered authorized user I want to be able to edit the information of a product.
  * I would like an edit button to be visible on the product page
    * When edit button is clicked I would like to be prompted with a modal that has the information of the product populated in it.
      * This Modal will: 
        * allow changes to the name, description, dimensions, images, and whether it's customizable.
        * close upon successful submission of the edited information
        * update the product page after the modal closes.

### Deleting a product
* As a registered authorized user I want to be able to delete a product.
  * I would like a delete button to be visible on the product page
    * When the delete button is clicked I would like to see a confirmation modal that:
      * contains a delete button that deletes the product and navigates to home page
      * contains a cancel button that closes the modal without deletion of the product
      * has text asking if I am sure that I want to delete the product with products name

## 2. Reviews
### Creating a review
* As a logged in user I want to be able to post a review.
  * When on product page I would like to see a leave review button near the review section.
  * When leave review button is clicked I should:
    * have space where I can type in my review.
    * have a submit and cancel button to accompany that additional space.
    * be able to click submit button to submit the review I wish to leave.
  * After submission of the review:
    * the space to leave a review and it's buttons should disappear
    * the review should be able to be seen inside of the review section.

### Viewing Reviews 
* As a logged in user I want to be able to see product reviews.
  * When on the product page I would like to be able to see the review section for the product
    * In the review section I would like to be able to see the name, rating and review the user left for the product.
    * I would like to be able to scroll, separately from the product page, through the reviews for the product.

### Updating Review
* As a logged in user I want to be able to edit my reviews
  * When on the product page I would like to be able to see an edit button near the reviews I've created
  * When clicking the edit button:
    * I should see the leave a review section populate with the comment and stars already populated for the review.
    * I will like to see a update and cancel button near the leave a review section.
  * When a review is updated I would like to see the review update in the list of reviews as well.

### Deleting Review
* As a logged in user I want to be able to delete my reviews
  * When on the product page I would like to be able to see a delete button near the reviews I've created
  * When the delete button is clicked I would like to see a confirmation modal that:
    * confirms whether or not I would like to delete this review
    * has a delete button that will confirm and delete the review
    * has a cancel button that will exit the modal without deleting the review

